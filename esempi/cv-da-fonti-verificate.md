# Borraccia — Un CV fatto solo di dati verificati

## Quando usarla
- Va creato o aggiornato un CV.
- Va adattato a una specifica offerta di lavoro.
- Serve una lettera di presentazione o una preparazione al colloquio.

## Prerequisiti
- Fonti verificabili: CV vecchio, transcript, certificati, offerta di lavoro.
- Un template o uno script di build (non si scrive il PDF a mano).
- Dati personali trattati con riservatezza.

## Dati chiave (senza segreti)
| Nome | Valore | Dove vive |
|---|---|---|
| `<CARTELLA>` | `<percorso>` | progetto |
| `<SCRIPT>` | `<build_cv_...>` | progetto |

## Passi
1. Raccogli le fonti e segna ciò che è **verificato** e ciò che è dubbio.
2. Aggiorna il contenuto nello script o nel file sorgente.
3. Genera PDF e DOCX.
4. Controlla il numero di pagine e il layout (anteprima immagine).
5. Verifica le parole chiave dell'offerta e la coerenza delle date.
6. Controlla che non ci siano affermazioni non vere (titoli, esperienze, lingue).
7. Invia solo al destinatario richiesto, con il file giusto.

## Verifica
```sh
pdfinfo <file>.pdf | grep Pages
pdftotext -layout <file>.pdf - | head -40
```
Esito atteso: 1-2 pagine, date coerenti, nessun dato inventato, keywords presenti.

## Rollback
- Conserva la versione precedente e il backup del database/sorgente.
- Se la variante non convince, si torna al master senza toccare i dati.

## Limiti e insidie
- Il titolo deve essere **credibile**: non dichiarare esperienze che non ci sono.
- Non usare affiliazioni o titoli non veri.
- Privacy: il CV contiene dati personali; non pubblicarlo in chiaro.
- Un CV “bello” ma falso si smonta in colloquio.

## Script collegati
- `build_cv_*.py` — generazione PDF/DOCX.
- `pdftoppm` — anteprima per il controllo visivo.

## Cronologia
- 2026-12-14 — creazione.
