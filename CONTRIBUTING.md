# Contributing

Grazie per voler aggiungere una borraccia. Prima di aprire una PR, assicurati che rispetti il contratto.

## Definition of done

Una borraccia è pronta quando:

- [ ] ha **Quando**, **Passi**, **Verifica**, **Rollback**, **Limiti**;
- [ ] è stata eseguita almeno una volta nella forma scritta;
- [ ] non contiene segreti né dati personali (token, password, IP reali, nomi, email, telefoni, chat ID);
- [ ] la verifica è un comando o un controllo con esito atteso;
- [ ] il rollback è realistico;
- [ ] la cronologia è aggiornata.

## Stile

- Frasi brevi, imperative, concrete.
- Niente marketing, niente “rivoluzionario”, niente frasi fatte.
- I comandi in blocchi `sh` copiabili.
- I placeholder tra `<...>`.
- I limiti sono la parte più utile: non nasconderli.

## Privacy

- Niente dati reali: usa `<HOST>`, `<TOKEN>`, `<CHAT_ID>`.
- I segreti stanno in un file locale escluso da git (`segreti.md`, `.env`).
- Se un esempio è tratto da un caso reale, generalizzalo.

## Pull request

1. Aggiungi il file in `esempi/` o proponi una modifica a una borraccia esistente.
2. Descrivi il contesto e cosa hai verificato.
3. Se puoi, allega l'output della verifica (senza dati sensibili).

## Licenza

Con la PR accetti che il contributo sia distribuito con la licenza MIT del repository.
