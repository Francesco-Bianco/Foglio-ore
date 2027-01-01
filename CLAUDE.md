# Foglio ore – indicazioni per Claude

- L’utente lavora spesso dal telefono: le cose che puoi fare tu (repository, caricamento del codice,
  pubblicazione, verifica online) falle direttamente, senza chiedergli passaggi manuali.
- Mai chiedere chiavi o password in chat: usa la scheda protetta.

## Quando l’utente parla di una nuova app

Se in una chat chiede un'app nuova (non una modifica a una esistente), senza aspettare che lo ripeta:

1. Crea un repository dedicato e privato con il nome dell'app:
   `gh api user/repos -f name=<nome> -F private=true`, poi collegalo alla sessione con `add_repo` (accesso push).
   Se il nome esiste già, non toccare quel repository: chiedi.
2. Crea un ambiente cloud personale dedicato, con il nome dell'app, e sposta lì la sessione
   (`create_environment` con `switch_session: network_only`). Solo i siti che servono a quell'app;
   non aggiungerli agli ambienti delle altre app.
3. Se l'app va pubblicata su Cloudflare, chiedi il token con la scheda protetta (`request_credential` per
   `api.cloudflare.com`): ogni ambiente ha il suo. Da lì pubblica con
   `CLOUDFLARE_API_TOKEN=proxy-injected npx wrangler deploy`. Gli "assets" di Cloudflare non si caricano
   dalla sessione cloud: metti le pagine dentro il Worker, come fa il repository `benzinai`.
4. Il codice della nuova app va solo nel suo repository. Copia questa sezione nel suo `CLAUDE.md`.
5. Carica, pubblica e verifica online, poi dai il link.
