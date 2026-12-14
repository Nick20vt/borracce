# Borraccia — Un servizio che non riparte dopo un riavvio

## Quando usarla
- Dopo un reboot un servizio o un container non è attivo.
- Il servizio risponde a metà (API su, funzioni giù).
- Un'automazione non parte perché una dipendenza non è pronta.

## Prerequisiti
- Accesso al server e al gestore dei servizi (systemd, Docker).
- Conoscenza di quali servizi sono **essenziali** e non vanno fermati.
- Autorizzazione prima di riavviare qualcosa che l'utente sta usando.

## Dati chiave (senza segreti)
| Nome | Valore | Dove vive |
|---|---|---|
| `<SERVIZIO>` | `<nome>` | inventario |
| `<ENDPOINT>` | `<URL/porta>` | config |

## Passi
1. Stato del servizio:
   ```sh
   systemctl status <SERVIZIO>
   docker ps -a --filter name=<SERVIZIO>
   ```
2. Log recenti:
   ```sh
   journalctl -u <SERVIZIO> --since "30 min ago"
   docker logs --since 30m <SERVIZIO>
   ```
3. Risorse: disco, RAM, swap, load. Un servizio lento spesso è un disco lento.
4. Dipendenze: rete, DNS, mount, database. Verifica che siano su.
5. Se il servizio è bloccato e l'utente è d'accordo, riavvialo:
   ```sh
   systemctl restart <SERVIZIO>
   # oppure
   docker restart <SERVIZIO>
   ```
6. Attendi il tempo di avvio reale (non 5 secondi: leggi i log).

## Verifica
```sh
systemctl is-active <SERVIZIO>
curl -s -o /dev/null -w '%{http_code}\n' <ENDPOINT>
```
Esito atteso: servizio `active`, endpoint 200/302, log senza errori nuovi.

## Rollback
- Se il restart peggiora: ripristina la configurazione precedente (backup) e riavvia.
- Se il servizio è essenziale e non torna: avvisa l'utente, non insistere con riavvii a raffica.

## Limiti e insidie
- Non fermare mai un servizio che l'utente sta usando senza chiedere.
- Un riavvio può cancellare stato in memoria: verifica se ci sono job in corso.
- Alcuni servizi hanno dipendenze lente (DB, mount): un restart prematuro li rompe.
- “API 200” non significa “tutto ok”: controlla anche le funzioni.

## Script collegati
- `ha_health.sh` — esempio di controllo read-only (container, API, integrazioni, risorse).

## Cronologia
- 2026-12-14 — creazione.
