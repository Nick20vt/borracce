# Borraccia — Mandare un file a una chat con un bot

## Quando usarla
- Va inviato un documento, un PDF o un'immagine a una chat Telegram.
- Va inviato un messaggio di testo a una persona specifica.
- Serve la conferma che il file sia arrivato.

## Prerequisiti
- Bot con token in un file di ambiente (mai nel testo o nei log).
- Chat ID del destinatario, verificato.
- Il bot giusto: un bot può scrivere solo alle chat che lo hanno avviato.

## Dati chiave (senza segreti)
| Nome | Valore | Dove vive |
|---|---|---|
| `<BOT>` | `<nome bot>` | inventario |
| `<CHAT_ID>` | `<id>` | config |
| `<TOKEN>` | `***` | file env, escluso da git |

## Passi
1. Leggi il token dall'ambiente:
   ```sh
   TOKEN=$(grep -E '^TELEGRAM_BOT_TOKEN=' <env> | cut -d= -f2- | tr -d '"' | xargs)
   ```
2. Verifica la chat:
   ```sh
   curl -s "https://api.telegram.org/bot$TOKEN/getChat?chat_id=<CHAT_ID>"
   ```
3. Invia il file:
   ```sh
   curl -s -F chat_id=<CHAT_ID> \
     -F document=@"<file>" \
     -F caption="<descrizione>" \
     "https://api.telegram.org/bot$TOKEN/sendDocument"
   ```
4. Controlla la risposta: `ok: true` e `message_id`.

## Verifica
- La risposta JSON contiene `"ok": true`.
- `message_id` è presente.
- Per i file: dimensione sotto il limite (50 MB con la Bot API).

## Rollback
- Un messaggio inviato non si “annulla”: se il file è sbagliato, invia la correzione e spiega.
- Se il bot è sbagliato, non insistere: usa il bot corretto.

## Limiti e insidie
- Un bot non può scrivere a chi non ha mai avviato la chat: verifica con `getChat`.
- Il token non va mai stampato, loggato o committato.
- Non riavviare il bot mentre è in uso senza motivo.
- File grandi: 50 MB è il limite della Bot API.

## Script collegati
- `telegram_send` (esempio) — wrapper con token da env e verifica della risposta.

## Cronologia
- 2026-12-14 — creazione.
