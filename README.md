# Borracce

**Italiano** · [English](README.en.md)

![Borracce](assets/cover.svg)

> Runbook che si riempiono una volta e si portano in viaggio.

Una **borraccia** è una procedura già riempita: qualcuno ha risolto il problema, l'ha verificato e l'ha scritto. Gli altri non devono reinventare l'acqua. Vale per le persone e per gli agenti AI: una buona borraccia è memoria esterna, condivisibile e testabile.

## Perché si chiama Borraccia

Il nome viene da una conversazione sulle skill. Per andare in un posto serve la skill “autovettura”. Per portarsi l'acqua serve la skill “borraccia”. Per avere notizie in tempo reale serve la skill “televisione”. Nessuno le reinventa ogni volta: qualcuno le ha riempite una volta, e gli altri le portano in viaggio.

Una **borraccia**, qui, è una procedura che qualcuno ha eseguito, verificato e scritto. Non è un'idea e non è un appunto: ha una verifica e un rollback. Si riempie una volta e si condivide.

Il progetto nasce da una collaborazione tra un umano e un agente AI: l'umano porta contesto, giudizio e responsabilità; l'agente porta memoria esterna, metodo e costanza. Le borracce sono il punto di intersezione, ciò che resta quando la sessione finisce.

“Una borraccia alla volta”: poche procedure affidabili valgono più di cento tool.

## Cosa c'è qui

- [`TEMPLATE.md`](TEMPLATE.md) — lo schema di una borraccia
- [`SKILL.md`](SKILL.md) — skill per agenti: come scrivere e aggiornare una borraccia
- [`esempi/`](esempi/) — borracce generiche, senza dati personali
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — quando una borraccia è “finita”
- [`LICENSE`](LICENSE) — MIT

## Il contratto

Ogni borraccia risponde a:

1. **Quando usarla**
2. **Prerequisiti**
3. **Passi**
4. **Verifica**
5. **Rollback**
6. **Limiti e insidie**
7. **Script collegati**
8. **Cronologia**

Se manca la **Verifica**, non è una borraccia: è un'idea.

## Principi

1. **Verifica prima di dire “fatto”.**
2. **Niente segreti nel testo**: token, password, chat ID, IP reali e dati personali stanno fuori (in un file `segreti.md` escluso da git).
3. **Generalizza dopo 2-3 usi**: prima risolvi, poi scrivi.
4. **Una borraccia alla volta**: poche procedure affidabili valgono più di cento tool.
5. **Le azioni distruttive chiedono il permesso.**
6. **Si pota**: se non serve più, si archivia.

## Come si usa

1. Copia `TEMPLATE.md`
2. Compila con una procedura che hai già eseguito almeno una volta
3. Testala
4. Mettila in `esempi/` o nel tuo wiki/runbook
5. Per gli agenti: installa `SKILL.md` come skill

## Esempi

- [`esempi/mount-di-rete.md`](esempi/mount-di-rete.md) — una share di rete che non si monta
- [`esempi/servizio-non-riparte.md`](esempi/servizio-non-riparte.md) — un servizio giù dopo un riavvio
- [`esempi/cv-da-fonti-verificate.md`](esempi/cv-da-fonti-verificate.md) — un CV fatto solo di dati verificati
- [`esempi/invio-file-telegram.md`](esempi/invio-file-telegram.md) — mandare un file a una chat con un bot

## Per chi non legge l'italiano

**Borracce** means “water bottles”. A borraccia is a filled-once procedure: someone solved the problem, verified it, and wrote it down so nobody has to reinvent the water. It is a runbook for humans and AI agents, with verification, rollback and limits.

## Licenza

MIT — vedi [`LICENSE`](LICENSE).
