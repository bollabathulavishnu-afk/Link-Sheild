# LinkShield — Intelligent Phishing URL Detection & Website Security System

> *"Think before you click. Check before you trust."*

LinkShield checks a URL before you trust it. Paste a link, and the backend validates it, extracts suspicious URL/domain signals, runs SSL, WHOIS domain-age, and optional threat-intelligence lookups concurrently, combines everything into a **0–100 risk score**, classifies it as **Safe**, **Suspicious**, or **Dangerous**, and explains *why* in plain language.

---

## Features
- **URL Validation & Normalisation:** Allows only `http`/`https`, max length 2048, rejects control characters and invalid ports/hosts, normalises scheme/host, strips fragments.
- **Phishing & Suspicious Domain Detection:** Length & path/subdomain depth, `@` symbol, many hyphens, `%`-encoding/punycode (`xn--`), raw IPv4/IPv6 host, brand look-alike (homoglyph substitution + Levenshtein edit distance), suspicious TLDs, urgency keywords.
- **SSL/TLS Certificate Check:** Checks validity, expiry, hostname mismatch, and very new certificates (`< 7` days).
- **WHOIS Domain Age Check:** Flags domains registered less than 30 days ago.
- **Threat Intelligence (Optional):** Integrates with **URLhaus (abuse.ch)** and **VirusTotal v3** using environment variables, with graceful fallback and short TTL caching.
- **SSRF Protection:** Resolves hostnames and blocks loopback, private, link-local, multicast, reserved, and unspecified IPv4/IPv6 addresses before any outbound check. Redirects are never followed blindly.
- **Explainable Risk Engine:** All weights and score bands live in `backend/app/core/scoring_config.py`.
- **Scan History & Dashboard:** SQLite via SQLAlchemy (switch to PostgreSQL via `DATABASE_URL`), search/filter by verdict, delete records, and summary counters.
- **Clean React + Vite Frontend:** Responsive white/light-grey theme with teal (`#0E7C86`) accents and status badges only for Safe / Suspicious / Dangerous. Scanned URLs are always rendered as escaped plain text, never as clickable links.

---

## Architecture
```text
React Frontend (Vite)
  -> POST /api/scan
FastAPI Backend
  -> URL Validation & Normalisation
  -> Concurrent Analysis (asyncio.gather, strict timeouts):
       (a) Offline Lexical & Domain Feature Extraction
       (b) External Checks (SSL, WHOIS, URLhaus, VirusTotal)
  -> Risk Engine (0-100 capped score, verdict, plain-language reasons)
  -> Database (SQLite / PostgreSQL via SQLAlchemy)
  -> JSON Report -> Security Result Dashboard
```

---

## Setup & Run (Local Development)

### 1. Environment variables (optional)
Copy `.env.example` to `.env` if you want to add API keys:
```bash
cp .env.example .env
```
Both `VIRUSTOTAL_API_KEY` and `URLHAUS_AUTH_KEY` are optional. The app works without them and clearly marks unavailable/unconfigured checks.

### 2. Backend (FastAPI)
```bash
cd backend
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload
```
- API root: `http://localhost:8000`
- Interactive Swagger docs: `http://localhost:8000/docs`
- Health check: `http://localhost:8000/api/health`

### 3. Frontend (React + Vite)
In a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173`. Set `VITE_API_BASE_URL` in `.env` if the backend runs on another host/port.

### 4. Run Tests
```bash
cd backend
pytest -v
```

### 5. Run with Docker Compose
```bash
docker compose up --build
```
- Frontend: `http://localhost:3000`
- Backend API & docs: `http://localhost:8000/docs`

---

## API Endpoints
| Method | Path | Description |
|---|---|---|
| `GET` | `/api/health` | Liveness check |
| `POST` | `/api/scan` | Validate, analyse, score, store, and return a report |
| `GET` | `/api/scans?limit=50&verdict=&search=` | List scan history with optional filters |
| `GET` | `/api/scans/{id}` | Get one scan report |
| `DELETE` | `/api/scans/{id}` | Delete a scan report |
| `GET` | `/api/stats` | Counts of Safe / Suspicious / Dangerous scans |

---

## Score Bands (Rule-Based Starting Values)
- **0–30:** `Safe` — *No significant warning signs*
- **31–70:** `Suspicious` — *Proceed with caution*
- **71–100:** `Dangerous` — *Do not open*

All weights are tunable in `backend/app/core/scoring_config.py`.

---

## Honesty Statement & Limitations
- LinkShield is a **rule-based scoring system** and does **not** claim any accuracy percentage. Score bands are starting values meant to be tuned through testing.
- **HTTPS alone is NOT proof of safety**; phishing websites frequently use valid HTTPS certificates.
- If an external check (SSL, WHOIS, URLhaus, VirusTotal) fails, times out, or is blocked by SSRF protection, it is explicitly marked **`not completed`** in the report — LinkShield never treats a link as safe just because a check failed.
- LinkShield **supports, and does not replace**, other protections such as browser safe browsing, antivirus software, MFA, and cautious user judgement.

## Assumptions
- If a user pastes a bare hostname without a scheme (e.g. `secure-login.example.net`), LinkShield normalises it with `http://` rather than assuming HTTPS is present. Any explicit scheme other than `http` or `https` is rejected.
- `tldextract` runs in offline mode using its bundled Public Suffix List snapshot so feature extraction never stalls on network access.
- Rate limiting and lookup caching are stored in memory (suitable for a single-process student project; replace with Redis in multi-instance production).
- Sample test URLs use safe documentation addresses only (`example.com`, `example.net`, `192.0.2.10`, `paypa1-verify.example`).

## Future Enhancements (Not Implemented Yet)
- Machine learning classifier trained on labelled URL datasets.
- Browser extension for automatic link warnings.
- Real-time monitoring of watched URLs.
- Mobile app companion.
- Additional threat-intelligence feeds (e.g. PhishTank, OpenPhish, Google Safe Browsing).
