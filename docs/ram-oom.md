# RAM, OOM und Prioritäten

## Wie der Linux-OOM-Killer entscheidet

Bei RAM-Mangel (ohne Swap bzw. wenn Swap voll ist) beendet der Kernel die Prozesse mit dem
höchsten **oom_score** (0–1000). Der Score wächst mit dem Speicherverbrauch des Prozesses;
`oom_score_adj` (−1000 … 1000) verschiebt ihn:

| Wert | Wirkung |
|---|---|
| `−1000` | wird fast nie gekillt |
| `−600` | stark geschützt |
| `0` | Standard |
| `+800 … +1000` | wird zuerst gekillt |

Eine VM ist aus Host-Sicht ein einzelner **QEMU-Prozess** (`kvm`). Den Score setzt man
also am Prozess, nicht in der VM:

```bash
echo -600 > /proc/$(cat /run/qemu-server/102.pid)/oom_score_adj
```

Das ist flüchtig (bis zum VM-/Host-Neustart). Dauerhaft geht es über ein **PVE-Hookscript**
(`qm set <vmid> --hookscript local:snippets/oom.sh`), das beim `post-start` die Datei
schreibt. Der `local`-Storage braucht dafür `snippets` in `content`
(`/etc/pve/storage.cfg` bzw. UI → Datacenter → Storage → local → Edit).

## Was eingerichtet ist

**Auf `pve2`** (`/var/lib/vz/snippets/oom.sh`, Hookscript an 200, 201, 202):

| VM | Rolle | oom_score_adj |
|---|---|---|
| 201 `haos` (Home Assistant) | schützen | **−600** |
| 200 `docker01` | mittel | −100 |
| 202 `sorter` | zuerst opfern | **+800** |

**Auf dem äußeren Host** (`pve`, 192.168.180.10) muss dasselbe Script noch abgelegt werden —
er ist nur per API/Web-UI erreichbar (kein SSH-Key). Stand dort nicht gesetzt. Soll:

| VM | Rolle | oom_score_adj |
|---|---|---|
| 102 `hl01` (= pve2, Lab + HA) | schützen | −600 |
| 100 `haos18-1` | schützen | −200 |
| 200 `hl-pve` (altes pve) | zuerst opfern | **+1000** |

Snippet (identisch, nur mit den VMIDs 100/102/200) und anwenden:

```bash
mkdir -p /var/lib/vz/snippets
cat > /var/lib/vz/snippets/oom.sh <<'SH'
#!/bin/bash
VMID="$1"; PHASE="$2"
[ "$PHASE" = "post-start" ] || exit 0
PID=$(cat /run/qemu-server/${VMID}.pid 2>/dev/null) || exit 0
case "$VMID" in
  200) SCORE=1000 ;;
  100) SCORE=-200 ;;
  102) SCORE=-600 ;;
  *)   SCORE=0 ;;
esac
echo "$SCORE" > /proc/$PID/oom_score_adj 2>/dev/null || true
exit 0
SH
chmod 755 /var/lib/vz/snippets/oom.sh
grep -q snippets /etc/pve/storage.cfg || sed -i 's/^\(\s*content iso,vztmpl,backup,import\)$/\1,snippets/' /etc/pve/storage.cfg
for id in 100 102 200; do qm set $id --hookscript local:snippets/oom.sh; done
# sofort fuer die laufenden VMs:
for pair in "100 -200" "102 -600"; do set -- $pair; echo $2 > /proc/$(cat /run/qemu-server/$1.pid)/oom_score_adj; done
```

Prüfen:

```bash
for id in 100 102; do echo "$id score=$(cat /proc/$(cat /run/qemu-server/$id.pid)/oom_score) adj=$(cat /proc/$(cat /run/qemu-server/$id.pid)/oom_score_adj)"; done
```

## Die eigentliche Ursache: Overcommit

Der äußere Host hat 15,7 GB RAM, konfiguriert sind aber **37,9 GB** auf die Gäste:

| Gast | konfiguriert |
|---|---|
| 102 `hl01` (pve2) | 12 288 MB (balloon 10 240) |
| 100 `haos18-1` | 3 072 MB |
| 200 `hl-pve` | 4 096 MB |
| LXC 103 `rws8` | 8 192 MB |
| LXC 133 `hermesagent` | 4 096 MB |
| LXC 101 `nginxproxymanager` | 2 048 MB |

Sobald die VMs ihren Speicher anfordern, ist der Host voll und der OOM-Killer schlägt zu.
Ein OOM-Score entscheidet nur, **wen** es trifft — nicht, ob. Sauberer ist, das
Overcommit zu begrenzen:

- **Ballooning** überall: `qm set <id> --balloon <min>` (dann darf der Host freien Gast-RAM
  zurückholen). `haos18-1` und `hl-pve` haben keins (balloon None/0).
- `memory` realistisch setzen statt der Summe aller Wunschwerte.
- Wichtige VMs (`102`, HA) schützen, unwichtige (`200`) klein und ballonfähig halten.
- Swap ist vorhanden (8 GB), wird aber bei so viel Overcommit unweigerlich voll.

## Wie es bei VPS-Anbietern läuft

- **KVM-basierte VPS**: Jeder VPS ist ein QEMU-Prozess mit RAM-**Limit** (= gebuchte Größe).
  Der Arbeitsspeicher ist **nicht** physisch reserviert; der Anbieter kann überbuchen
  (Ballooning, KSM, Swap). Im Normalfall bekommst du die gebuchte Menge, bei Überbuchung
  merkst du es als Swap-I/O, Steal-Time oder im Extremfall wird dein VPS vom Host-OOM-Killer
  beendet — wie hier.
- **OpenVZ/LXC-VPS**: Speicher ist geteilt; „RAM" ist oft ein Burst-Limit (z. B. 1 GB
  garantiert, 3 GB Burst). Der Host entscheidet, wer bei Knappheit dran ist.
- **„Dedicated RAM"** ist Marketing für ein hartes Limit mit garantierter Leistung; auch
  dann gilt: Das Limit gilt für die VM, der Host muss die Summe physisch nicht vorhalten.
- Fazit: Auch bei einem VPS gilt Overcommit. Willst du Sicherheit, musst du selbst dafür
  sorgen, dass die Summe der Gast-RAM ≤ physischer RAM ist (oder Ballooning + Swap +
  Prioritäten setzen).
