![n8n](https://img.shields.io/badge/n8n-workflow-orange) ![Status](https://img.shields.io/badge/status-active-green) ![API](https://img.shields.io/badge/API-CoinGecko-blue) ![Database](https://img.shields.io/badge/database-Supabase-green) ![License](https://img.shields.io/badge/license-MIT-green)

# 📊 Pipeline ETL Multi-Sorgente → Database

> Workflow n8n che ogni 30 minuti recupera i prezzi di Bitcoin ed Ethereum tramite l'API CoinGecko (gratuita, nessuna registrazione richiesta), trasforma i dati in formato strutturato e li salva su un database PostgreSQL su Supabase. Dimostra un pattern ETL completo: Extract, Transform, Load.

---

## 📸 Screenshot

![Workflow Screenshot](screenshots/workflow_etl->database.png)
*Il workflow su n8n: Schedule Trigger → HTTP Request (CoinGecko) → Code in JavaScript → HTTP Request1 (Supabase REST API)*

![Database Result](screenshots/Result_Database.png)
*I dati salvati nella tabella Prezzi_Crypto su Supabase*

---

## ⚡ Come funziona

1. **Schedule Trigger** — Si avvia ogni 30 minuti automaticamente (`*/30 * * * *`)
2. **HTTP Request** — Chiama l'API pubblica di CoinGecko per ottenere i prezzi in EUR di Bitcoin ed Ethereum, senza API key
3. **Code in JavaScript** — Trasforma la risposta JSON in due oggetti separati, uno per Bitcoin e uno per Ethereum, aggiungendo il timestamp corrente
4. **HTTP Request1** — Inserisce ogni riga nella tabella `Prezzi_Crypto` su Supabase tramite la REST API integrata

**Dati salvati ad ogni esecuzione:**
```
timestamp                  | asset    | prezzo_eur
2026-06-10T10:46:56.158Z   | bitcoin  | 53035
2026-06-10T10:46:56.158Z   | ethereum | 2891
```

**Codice di trasformazione (nodo Code in JavaScript):**
```javascript
return [
  { json: { timestamp: new Date().toISOString(), asset: 'bitcoin',  prezzo_eur: $input.first().json.bitcoin.eur  }},
  { json: { timestamp: new Date().toISOString(), asset: 'ethereum', prezzo_eur: $input.first().json.ethereum.eur }}
];
```

---

## 🛠️ Stack e Integrazioni

| Tool | Uso |
|------|-----|
| n8n | Orchestrazione del workflow |
| [CoinGecko](https://coingecko.com) | API prezzi crypto gratuita, nessuna registrazione |
| [Supabase](https://supabase.com) | Database PostgreSQL gratuito nel cloud |

---

## ⚠️ Nota tecnica: nodo Postgres vs HTTP Request

Durante lo sviluppo ho provato a usare il **nodo Postgres nativo di n8n** per connettermi direttamente a Supabase, ma ho riscontrato un problema di connessione DNS tipico di n8n su Docker.

**Il problema:**
n8n in esecuzione su Docker non riusciva a risolvere il hostname di Supabase. L'errore restituito era:
```
getaddrinfo ENOTFOUND db.[ref].supabase.co
```
Ho provato sia la porta `5432` (direct connection) che la porta `6543` (connection pooler), ma il container Docker continuava a non raggiungere il database tramite connessione TCP diretta.

**La soluzione: Supabase REST API tramite HTTP Request**
Supabase espone una REST API integrata su ogni progetto. Al posto del nodo Postgres ho usato il nodo **HTTP Request1** con una chiamata POST all'endpoint REST:

```
POST https://YOUR_PROJECT_REF.supabase.co/rest/v1/Prezzi_Crypto
```

Con questi header:
```
apikey:        YOUR_SUPABASE_PUBLISHABLE_KEY
Authorization: Bearer YOUR_SUPABASE_PUBLISHABLE_KEY
Content-Type:  application/json
```

Questo approccio funziona perfettamente da Docker perche usa HTTPS standard invece di una connessione TCP diretta, aggira completamente i problemi DNS del container e non richiede configurazioni extra.

**Quando usare il nodo Postgres:**
Il nodo Postgres nativo funziona senza problemi su n8n Cloud (dove non ci sono restrizioni DNS). Se usi n8n Cloud invece di Docker, puoi collegarlo direttamente con la connection string di Supabase.

---

## 🚀 Come importare questo workflow

1. Scarica `PIPELINE ETL → DATABASE.json` da questo repo
2. Apri n8n (cloud su [n8n.cloud](https://n8n.cloud) oppure self-hosted con Docker)
3. Vai su **Workflows → Import from file**
4. Carica il file JSON
5. Sostituisci i placeholder con le tue credenziali (vedi sezione sotto)
6. Clicca **Save** poi **Publish** in alto a destra

---

## 🔧 Configurazione

### 1. Crea il progetto e la tabella su Supabase

Vai su [supabase.com](https://supabase.com), crea un account gratuito e un nuovo progetto.

Poi crea la tabella `Prezzi_Crypto` dall'SQL Editor:

```sql
CREATE TABLE "Prezzi_Crypto" (
  id bigint generated always as identity primary key,
  timestamp text,
  asset text,
  prezzo_eur numeric
);
```

Disabilita Row Level Security (RLS) sulla tabella, altrimenti le scritture verranno bloccate.

### 2. Trova le credenziali Supabase

Vai su **Settings → API** nel tuo progetto Supabase e copia:
- **Project URL**: `https://[ref].supabase.co`
- **Publishable key** (o anon key): `sb_publishable_...`

### 3. Aggiorna il nodo HTTP Request1

Apri il nodo **HTTP Request1** nel workflow e sostituisci:

| Placeholder | Sostituisci con |
|-------------|-----------------|
| `[IL_TUO_PROJECT_REF]` | il ref del tuo progetto Supabase (parte dell'URL) |
| `[LA_TUA_SUPABASE_KEY]` | la tua publishable key da Settings → API |

---

## 🔑 Credenziali necessarie

| Servizio | Come ottenerla |
|----------|----------------|
| Supabase Project URL | Settings → API → Project URL |
| Supabase Publishable Key | Settings → API → anon / public key |

> CoinGecko non richiede account ne API key. L'URL funziona direttamente senza configurazione.

---

## 📁 Struttura repo

```
.
├── README.md
├── PIPELINE ETL → DATABASE.json    # Workflow esportato da n8n (credenziali rimosse)
└── screenshots/
    ├── workflow_etl->database.png      # Screenshot del canvas n8n
    └── Result_Database.png             # Screenshot dei dati salvati su Supabase
```

---

## 📄 Licenza

MIT License - libero di usarlo, modificarlo e condividerlo.

---

# 📊 ETL Pipeline Multi-Source → Database

> n8n workflow that every 30 minutes fetches Bitcoin and Ethereum prices via the CoinGecko API (free, no registration required), transforms the data into structured format and saves it to a PostgreSQL database on Supabase. Demonstrates a complete ETL pattern: Extract, Transform, Load.

---

## 📸 Screenshot

![Workflow Screenshot](screenshots/workflow_etl->database.png)
*The n8n workflow: Schedule Trigger → HTTP Request (CoinGecko) → Code in JavaScript → HTTP Request1 (Supabase REST API)*

![Database Result](screenshots/Result_Database.png)
*Data saved in the Prezzi_Crypto table on Supabase*

---

## ⚡ How it works

1. **Schedule Trigger** - Runs automatically every 30 minutes (`*/30 * * * *`)
2. **HTTP Request** - Calls the public CoinGecko API to get Bitcoin and Ethereum prices in EUR, no API key needed
3. **Code in JavaScript** - Transforms the JSON response into two separate objects, one for Bitcoin and one for Ethereum, adding the current timestamp
4. **HTTP Request1** - Inserts each row into the `Prezzi_Crypto` table on Supabase via the built-in REST API

---

## ⚠️ Technical note: Postgres node vs HTTP Request

During development I tried using n8n's native **Postgres node** to connect directly to Supabase, but ran into a DNS issue typical of n8n running on Docker.

**The problem:**
The Docker container could not resolve the Supabase hostname:
```
getaddrinfo ENOTFOUND db.[ref].supabase.co
```

**The solution: Supabase REST API via HTTP Request**
Instead of the Postgres node I used the **HTTP Request1** node with a POST call to the Supabase REST endpoint. This works perfectly from Docker because it uses standard HTTPS instead of a direct TCP connection to the database.

**When to use the Postgres node:**
The native Postgres node works fine on n8n Cloud (no DNS restrictions). If you use n8n Cloud instead of Docker, you can connect it directly with the Supabase connection string.

---

## 🔧 Setup

After importing the workflow, open the **HTTP Request1** node and replace:

| Placeholder | Replace with |
|-------------|--------------|
| `[IL_TUO_PROJECT_REF]` | your Supabase project ref (from the project URL) |
| `[LA_TUA_SUPABASE_KEY]` | your publishable key from Settings → API |

---

## 📄 License

MIT License - free to use, modify and share.
