# 🩺 DME Web — Electronic Medical Record Platform

> A web platform for the **electronic medical record** (DME, *dossier médical électronique*) shared by everyone involved in a patient's care: **doctors, nurses, laboratories, patients and administrators**, each with their own space. Angular 16 front-end, Node.js / Express + MongoDB REST API with JWT and role checks, and a **business-intelligence** layer: a SQL Server data warehouse loaded by **SSIS** ETL packages.

🇫🇷 [Version française](#-version-française) · 📱 Mobile companion: [DME_Mobile_flutter](https://github.com/MohamedTrikii/DME_Mobile_flutter)

![Angular](https://img.shields.io/badge/Angular-16-DD0031?logo=angular&logoColor=white)
![Angular Material](https://img.shields.io/badge/Material-+%20Bootstrap%205-757575?logo=materialdesign&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT%20·%20bcrypt-000000?logo=jsonwebtokens&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-SSIS%20ETL-CC2927?logo=microsoftsqlserver&logoColor=white)

## ✨ Features by role

| Role | What they can do |
|---|---|
| 👨‍⚕️ **Doctor** | Patient list, create / edit a patient, search and open a DME, add consultations and diagnoses, write prescriptions, request lab analyses, message patients |
| 👩‍⚕️ **Nurse** | Open a patient's record, add care observations, view the care history |
| 🧪 **Laboratory** | Receive analysis requests, manage appointments, upload results back to the record |
| 🧑 **Patient** | Dashboard, own medical record, consultations, prescriptions, analysis results, messages, and **access management**: choose which professionals may read the record |
| 🛡️ **Admin** | User management, access logs and audit trail, archive, statistics dashboard |

Shared across the app: login / register / password reset, route guards per role, notification centre, light / dark theme, breadcrumbs, pagination and empty states.

## 🧠 Architecture

```mermaid
flowchart LR
    UI[Angular 16<br/>Material · Bootstrap<br/>:4200] -- /api proxy --> API[Express 5 API :3000<br/>JWT · role middleware]
    API --> MDB[(MongoDB)]
    subgraph BI [Business intelligence]
      SRC[(DME_SourceDB<br/>OLTP · 22 tables)] --> STG[(DME_Staging)] --> DW[(DME_DataWarehouse<br/>star schema · 9 dims + 4 facts)]
      DW --> PBI[Power BI / SSAS]
    end
```

| Folder | Content |
|---|---|
| `src/app` | Angular modules per role: `admin`, `medecin`, `infirmier`, `laboratoire`, `patient`, plus `auth`, `core` (services, guards) and `shared` (layout, components) |
| `backend` | Express API: `routes`, `controllers`, Mongoose `models`, `auth` / `role` / `admin` middleware, `seed.js` with demo accounts |
| `database` | SQL Server OLTP source schema (`DME_SourceDB`) |
| `SSIS` | ETL packages (staging extract, SCD type 1 and 2 dimensions, fact loading, audit), SQL support scripts and config — see [SSIS/README_SSIS.md](SSIS/README_SSIS.md) |

## 🚀 Getting started

**Requirements:** Node.js 18+, MongoDB on `localhost:27017`.

```bash
# API
cd backend
npm install
node seed.js        # demo data and accounts
npm start           # http://localhost:3000

# front-end (from the repository root, other terminal)
npm install
npm start           # http://localhost:4200
```

Or start both with `run-all-backend-frontend.bat` (Windows) / `run-all-backend-frontend.sh`.

The API reads `PORT` and `MONGODB_URI` from the environment (or a `.env` file in `backend/`).

**Demo accounts** (created by `seed.js`):

| Role | Email | Password |
|---|---|---|
| Admin | `admin@dme.tn` | `admin123` |
| Doctor | `sami.trabelsi@dme.tn` | `medecin123` |
| Nurse | `nidhal.jaziri@dme.tn` | `infirmier123` |
| Laboratory | `labcentral@dme.tn` | `labo123` |
| Patient | `aymen.gharbi@dme.tn` | `patient123` |

**BI pipeline:** run `database/01_DME_SourceDB_Schema.sql` then the scripts in `SSIS/SQL` on SQL Server 2019, and execute `SSIS/Packages/00_Master_ETL.dtsx`, which orchestrates the other packages.

---

## 🇫🇷 Version française

Plateforme web de **dossier médical électronique** partagée entre **médecins, infirmiers, laboratoires, patients et administrateurs**, chacun avec son espace :

- **Médecin** : patients, consultations, diagnostics, ordonnances, demandes d'analyses, messagerie.
- **Infirmier** : dossier du patient, observations de soins, historique.
- **Laboratoire** : demandes d'analyses, rendez-vous, dépôt des résultats.
- **Patient** : son dossier, ses ordonnances et résultats, messagerie, et **gestion des accès** à son dossier.
- **Admin** : utilisateurs, journaux d'accès et d'audit, archives, statistiques.

**Stack** : Angular 16 (Material + Bootstrap), API Node.js / Express 5 + MongoDB (JWT, bcrypt, middleware par rôle), et une partie **décisionnelle** : base OLTP SQL Server, staging et entrepôt de données en étoile alimentés par des packages **SSIS** (SCD type 1 et 2, audit ETL), pour Power BI.

**Lancer** : `node seed.js` puis `npm start` dans `backend`, et `npm start` à la racine. Comptes de démonstration dans le tableau ci-dessus.
