---
name: borraccia
description: Crea o aggiorna una "borraccia" (runbook operativo) per umani e agenti. Usa quando una procedura viene ripetuta, quando l'utente chiede un runbook, o quando una soluzione va resa riutilizzabile. Include sempre verifica, rollback e limiti.
---

# Skill — Borraccia

Una borraccia è una procedura già riempita: qualcuno ha risolto il problema, l'ha verificato e l'ha scritto. Serve a non reinventare l'acqua.

## Quando creare una borraccia

- La stessa procedura è stata eseguita **almeno 2-3 volte**.
- È **stabile**: i passi non cambiano a ogni esecuzione.
- Ha una **verifica** chiara: sai dire se ha funzionato.
- L'utente chiede un runbook, una checklist o una procedura riutilizzabile.

## Come crearla

1. Leggi `TEMPLATE.md`.
2. Compila tutte le sezioni. Se una sezione non si applica, scrivi “nessuno” o “n/a”.
3. **Niente segreti** nel testo: token, password, chat ID, IP reali, nomi, email, telefoni, percorsi con username. Usa placeholder (`<HOST>`, `<TOKEN>`) o rimanda a un file escluso da git.
4. Generalizza: la borraccia deve funzionare in un contesto simile, non solo sulla tua macchina.
5. Testala **una volta** prima di considerarla finita.
6. Aggiungi la data in `Cronologia`.
7. Se colleghi uno script, scrivi cosa fa e dove vive.

## Definition of done

Una borraccia è finita quando:

- [ ] ha **Quando**, **Passi**, **Verifica**, **Rollback**, **Limiti**;
- [ ] è stata eseguita almeno una volta;
- [ ] non contiene segreti né dati personali;
- [ ] la verifica è un comando o un controllo con esito atteso;
- [ ] il rollback è realistico (non “rifai tutto”);
- [ ] la cronologia è aggiornata.

## Anti-pattern

- “Basta lanciare questo comando” senza verifica.
- Passi non testati o copiati da una guida.
- Segreti o IP reali nel testo.
- Una borraccia per ogni micro-azione: meglio poche, chiare.
- Duplicare una borraccia esistente invece di aggiornarla.
- Nascondere i limiti: sono la parte più utile.

## Manutenzione

- Se una procedura cambia, aggiorna la borraccia e aggiungi una riga in `Cronologia`.
- Se non serve più, archiviala: non lasciare borracce morte che confondono.
- Una borraccia alla volta.
