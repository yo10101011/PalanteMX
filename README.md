# PalanteMX

**A mobile marketplace that connects skilled trade workers (masons, electricians, plumbers, painters…) with the people who hire them in Mexico.** Built with React Native (Expo), Firebase and a Cloudflare Worker backend, running entirely on free tiers.

Hiring informal labor in Mexico usually happens by word of mouth, with no identity checks, no written agreement and no record of the work done. PalanteMX adds identity verification, two-sided digital contracts, a daily work log with GPS, payment receipts, and a machine-learning trust score, so both sides can hire and work with less risk.

> The app's interface is in Spanish, since it targets users in Mexico.

## Screenshots

| Login (password or fingerprint) | Accepting the deal inside the chat | Trust level from the ML model |
|:---:|:---:|:---:|
| <img src="docs/screenshots/login.png" width="230" alt="Login screen"> | <img src="docs/screenshots/chat.png" width="260" alt="Chat with the contract banner"> | <img src="docs/screenshots/confianza.png" width="300" alt="Worker profiles with trust level"> |

**Employer: browse workers, see them on a map and open a profile**

<img src="docs/screenshots/explorar-mapa.png" width="700" alt="Explore workers, map and worker profile">

**Worker: job board with filters, map and vacancy details**

<img src="docs/screenshots/vacantes.png" width="700" alt="Job board">

| Posting a vacancy | Worker profile and editing |
|:---:|:---:|
| <img src="docs/screenshots/publicar-vacante.png" width="380" alt="Post a vacancy form"> | <img src="docs/screenshots/perfil-trabajador.png" width="420" alt="Worker profile settings and edit form"> |

| Daily work log with GPS check | Payments with receipts |
|:---:|:---:|
| <img src="docs/screenshots/bitacora.png" width="420" alt="Daily work log calendar and GPS location"> | <img src="docs/screenshots/pagos.png" width="200" alt="Payment schedule and receipts"> |

| Admin: reports with both versions | Admin: analytics and income statement | Admin: cloud analytics (zones) |
|:---:|:---:|:---:|
| <img src="docs/screenshots/admin-reportes.png" width="280" alt="Admin reports"> | <img src="docs/screenshots/admin-datos.png" width="280" alt="Admin analytics and financial report"> | <img src="docs/screenshots/analisis-nube.png" width="230" alt="Cloud analytics and zones that need workers"> |

### Use cases

<img src="docs/screenshots/casos-de-uso.png" width="650" alt="Use case diagram: worker, employer, administrator and daily system tasks">

## Features

**For workers**
- Sign-up with **identity verification (KYC)**: photos of the Mexican voter ID (INE) are read by OCR and the selfie is compared with the ID photo (face matching).
- Public profile with trade, rate, service description, portfolio of finished jobs, reviews and a **trust level** (High / Medium / Low / New).
- Job board with search that tolerates typos and missing accents, filters by state, pay and distance, and a map view.
- A **daily work log** with photos and a GPS check against the job site location.

**For employers**
- Post job openings with location on a map, number of positions, schedule, pay and the conditions offered (materials, tools, meals…).
- Browse workers sorted by trust, see them on a map (approximate locations only, for privacy) and invite them to a job.
- Register payments with a receipt photo; the worker confirms that the money arrived.

**Contracts**
- Proposals are discussed and **accepted inside the chat**: the job starts only when **both parties** press "Accept deal".
- States: pending → in progress → waiting for confirmation → finished, plus cancellation with a 48-hour notice rule, suspension and re-publishing.
- Either party can report a problem. The reported side gives their own version, and an admin decides (with payment adjustments and account blocking if needed).
- Contracts close automatically after the last day when there were no absences or open reports. Otherwise they go to admin review.
- Notifications for every contract step and payment reminders based on the agreed pay schedule (per day, per week or per job).

**Admin panel**
- Principal admin and support staff roles, with permissions enforced on the server.
- Reports queue (assign, resolve, add notes), full case file for each contract, global search and paged lists.
- Analytics dashboard and a monthly **income statement** report.

## Data analysis and machine learning

The project statement promised three things: recommend trustworthy profiles, find the zones that most need each trade, and reduce fraud risk. They are covered by two models trained with scikit-learn on the project's simulated test data (199 contracts):

- **Decision tree (trust score).** Predicts whether a contract will finish without problems using the worker's history *before* that job (completion rate, rating, number of previous jobs) and the distance to the site. It uses monotonic constraints so the result is easy to explain, and it is cross-validated (balanced accuracy 0.59 ± 0.02; 77.5 % of the jobs it marks as "trustworthy" finish without problems, against a 72 % baseline). The trained tree is exported to TypeScript and evaluated **in the cloud every day** by the Cloudflare Worker (cron job), which stores each worker's trust level in Firestore.
- **Ward hierarchical clustering (zones).** Groups municipalities by the "pressure" of each trade group (job openings per available worker), so the admin can see where each trade is most needed.

| Decision tree | Hierarchical clustering |
|:---:|:---:|
| <img src="scripts/analisis/figuras/g3_arbol.png" width="400" alt="Decision tree"> | <img src="scripts/analisis/figuras/g7_dendrograma.png" width="400" alt="Dendrogram of municipalities"> |

The training code lives in [`scripts/analisis`](scripts/analisis) and can also run in Google Colab (`PalanteMX_analisis.ipynb`).

## Tech stack

| Area | Technologies |
|---|---|
| Mobile app | React Native 0.86, Expo SDK 57, Expo Router, TypeScript |
| Backend | Cloudflare Workers (TypeScript), scheduled cron jobs |
| Database and auth | Firebase Authentication, Cloud Firestore with security rules |
| Media | Cloudinary (signed uploads; ID photos stored as private assets) |
| Identity verification | OCR.space (ID text), Face++ (face comparison) |
| Maps | Leaflet with OpenStreetMap and Esri tiles in a WebView, Expo Location |
| Device features | Expo Camera, fingerprint login (Expo Local Authentication) |
| Data science | Python, scikit-learn, SciPy, pandas, matplotlib, Google Colab |

## Architecture

```
React Native app (Expo)
  ├── Firebase Auth ............ sign-in, sessions
  ├── Cloud Firestore .......... profiles, jobs, chats (reads limited by security rules)
  └── Cloudflare Worker ........ all sensitive logic
        ├── /verificar-identidad   KYC: OCR + face match, creates the verified profile
        ├── /iniciar-sesion        login by username or phone (custom token)
        ├── /contratos             every contract state change
        ├── /resenas, /reportes    reviews and admin decisions
        ├── /firma-subida          signed Cloudinary uploads
        └── daily cron             auto-close jobs, payment reminders, ML trust scores
```

The free Firebase plan has no Cloud Functions, so all server-side logic runs in the Worker. It verifies Firebase ID tokens against Google's public keys and writes to Firestore with a service account. Clients cannot write contracts, ratings or verification data directly: the security rules in [`firestore.rules`](firestore.rules) only allow that through the Worker.

## Getting started

### Requirements
- Node.js 20+ and npm
- An Android phone with [Expo Go](https://expo.dev/go) for SDK 57, or an emulator
- A Firebase project, a Cloudflare account and a Cloudinary account (all free tiers)

### Run the app

```bash
git clone https://github.com/yo10101011/PalanteMX.git
cd PalanteMX
npm install
```

Create a `.env` file in the project root with the URL of your deployed Worker:

```
EXPO_PUBLIC_KYC_API_URL=https://<your-worker>.workers.dev
```

Put your own Firebase web configuration in `firebaseConfig.js`, then start the app:

```bash
npx expo start
```

Scan the QR code with Expo Go. The camera, fingerprint and sensor features need a real device.

### Run the backend (Cloudflare Worker)

```bash
cd backend/kyc-worker
npm install
cp .dev.vars.example .dev.vars   # fill in OCR_KEY, FACE_KEY, FACE_SECRET
npm run dev                      # local development
npm run deploy                   # deploy to Cloudflare
```

Production secrets are set with `npx wrangler secret put <NAME>`: `OCR_KEY`, `FACE_KEY`, `FACE_SECRET`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` and `FIREBASE_SERVICE_ACCOUNT`.

Publish the Firestore security rules by pasting [`firestore.rules`](firestore.rules) into Firebase console → Firestore → Rules.

### Train the model (optional)

```bash
cd scripts/analisis
pip install scikit-learn scipy pandas matplotlib
python analisis.py
```

## Project structure

```
src/app/              screens (login, sign-up, dashboards, job board, chat, admin)
src/components/       shared UI: contract card, maps, pickers, modals, reports
src/lib/              business logic: contracts, payments, search, location, trust model
backend/kyc-worker/   Cloudflare Worker (API + daily cron jobs)
scripts/analisis/     machine-learning training (decision tree, clustering)
scripts/semilla/      deterministic test-data generator
firestore.rules       Firestore security rules
```

## Team

PalanteMX was designed and built by a two-person team of Computer Engineering students at Universidad de Ixtlahuaca CUI:

- **Yoselin Sandoval**: [GitHub](https://github.com/yo10101011) · [LinkedIn](https://www.linkedin.com/in/yoselin-sandoval-8890b5451)
- **Rodrigo Garduño**: [GitHub](https://github.com/rodrigo10101010)

## Status

School project, working prototype. All data shown in the app and in the analysis is simulated test data.
