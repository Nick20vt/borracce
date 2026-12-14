# Borraccia — Una share di rete che non si monta

## Quando usarla
- Una share di rete (NAS, server, PC) non è più montata.
- Dopo un riavvio il mount risulta `failed`.
- Il dispositivo risponde ma il percorso non è raggiungibile.

## Prerequisiti
- Accesso al client che monta la share.
- Accesso al dispositivo di rete (ping/porte).
- Credenziali in un file escluso da git (es. `segreti.md`).

## Dati chiave (senza segreti)
| Nome | Valore | Dove vive |
|---|---|---|
| `<HOST>` | `<IP o hostname>` | inventario |
| `<SHARE>` | `<nome share>` | inventario |
| `<MOUNT>` | `<punto di mount>` | fstab |
| `<MAC>` | `<MAC del dispositivo>` | prenotazione DHCP |

## Passi
1. Verifica la raggiungibilità:
   ```sh
   ping -c 3 <HOST>
   ```
2. Verifica le porte del servizio (es. 445/139 per SMB, 2049 per NFS).
3. Controlla se l'IP è cambiato: ARP, lease DHCP, prenotazioni.
4. Confronta il mount attuale con `fstab`:
   ```sh
   mount | grep <MOUNT>
   grep <MOUNT> /etc/fstab
   ```
5. Se l'IP è cambiato, aggiorna `fstab` (con backup) e ricarica:
   ```sh
   sudo cp -a /etc/fstab /etc/fstab.bak-$(date +%F)
   sudo sed -i 's#//<VECCHIO_IP>/<SHARE>#//<NUOVO_IP>/<SHARE>#' /etc/fstab
   sudo systemctl daemon-reload
   sudo mount <MOUNT>
   ```
6. Aggiungi o correggi la prenotazione DHCP sul router per `<MAC>` → `<IP>`.

## Verifica
```sh
mount | grep <MOUNT>
ls <MOUNT>
df -h <MOUNT>
```
Esito atteso: mount presente, contenuto leggibile, spazio disponibile.

## Rollback
```sh
sudo umount <MOUNT>
sudo cp -a /etc/fstab.bak-<DATA> /etc/fstab
sudo systemctl daemon-reload
```

## Limiti e insidie
- Un IP che cambia è la causa più comune: senza prenotazione DHCP si ripete.
- Alcuni NAS vecchi usano SMB1: va dichiarato nel mount (`vers=1.0`).
- Non smontare la share se un backup o un servizio la sta usando: verifica prima.
- Se il dispositivo è spento, il mount non torna: serve un intervento fisico.

## Script collegati
- `nas_status.sh` — ping, porte, mount, spazio (adattare host e percorso).

## Cronologia
- 2026-12-14 — creazione.
