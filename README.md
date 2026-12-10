# Genesys Cloud Datatable Manager

Applicazione web single-page (OAuth PKCE) per gestire, validare ed esportare/importare le Datatable di Genesys Cloud.

## Funzionalità principali
- **Autenticazione OAuth 2.0 PKCE** lato client con configurazione dinamica di **Region** e **Client ID**.
- **Editor righe** con validazione live basata su regole personalizzate (lunghezza, regexp, enum statici, enum da API Genesys con cache locale, date e datetime ISO-8601).
- **Import / Export CSV** con anteprima errori di validazione e gestione rate-limit.
- **Gestione Cache API** (`/routing/queues`, `/users`, `/architect/schedules`, `/architect/schedulegroups`, `/architect/flows` ed endpoint personalizzati).

## Configurazione su Genesys Cloud
1. Crea un **OAuth Client** di tipo **Token Implicit Grant / Code Authorization with PKCE** (senza client secret).
2. Aggiungi il Redirect URI della tua pagina GitHub Pages:
   `https://sergiopicchioni.github.io/genesys-datatable-manager/GenesysDatatableManager.html`
3. Inserisci Region e Client ID nel pannello **Configurazione OAuth** della schermata di login.
