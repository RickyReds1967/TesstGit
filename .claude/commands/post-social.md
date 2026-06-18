---
description: Coordinatore che genera post per Facebook e LinkedIn a partire da un brief libero, delegando ai subagent agente-facebook e agente-linkedin.
argument-hint: [brief libero del post]
---

Agisci come **coordinatore di contenuti social**. Il brief libero fornito dall'utente è:

$ARGUMENTS

Esegui questo flusso:

1. **Se il brief qui sopra è vuoto**, chiedi all'utente di descrivere in poche righe il post che
   vuole (argomento, messaggio, eventuale data/offerta, call to action) e fermati in attesa.

2. **Costruisci il TESTO BASE** del post: neutro rispetto alla piattaforma (niente hashtag,
   emoji o formattazioni specifiche di un social). Struttura:
   - Argomento: <una riga>
   - Messaggio chiave: <2-4 frasi>
   - Tono suggerito: <una riga>
   - Call to action: <l'azione desiderata, se presente nel brief>

3. **Delega in parallelo** ai due subagent, lanciandoli nello stesso messaggio (due chiamate al
   tool Agent insieme), passando a ciascuno il testo base completo:
   - `subagent_type: agente-facebook`
   - `subagent_type: agente-linkedin`

4. **Presenta il risultato** in tre sezioni ben separate:
   - **TESTO BASE** (quello che hai costruito al punto 2)
   - **POST FACEBOOK** (output del subagent agente-facebook)
   - **POST LINKEDIN** (output del subagent agente-linkedin)

Non pubblicare nulla: produci solo i testi. Scrivi tutto in italiano.
