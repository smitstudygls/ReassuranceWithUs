# Reassurance with Us — Mental Wellbeing Support System

Reassurance with Us is a phone app that brings self-help tools and verified therapists into one place. Users record their mood, write a journal, join meditation sessions and book video consultations, while admins verify therapists before they can be booked. Users also get an AI support chat, and therapists get AI-drafted session summaries to check and approve.

This repository is a **capstone submission** (MSc IT, Semester 1, Capstone Project 1) in the design stage. The system is not yet implemented; development starts next semester. The app does not replace a doctor or emergency help.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend (phone app) | Flutter, Dart |
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Payments | Payment gateway (test mode) |
| AI | External AI service |
| Video | External video service |

See [`docs/04-TOOLS-AND-TECHNOLOGY.md`](docs/04-TOOLS-AND-TECHNOLOGY.md) for the full stack justification.

## Repository Structure

```
reassurance-with-us/
├── README.md
├── docs/
│   ├── 01-INTRODUCTION.md
│   ├── 02-PROJECT-DEFINITION.md
│   ├── 03-PROJECT-PROFILE.md
│   ├── 04-TOOLS-AND-TECHNOLOGY.md
│   ├── 05-FEASIBILITY-STUDY.md
│   ├── 06-MODULES-OF-THE-SYSTEM.md
│   ├── 07-FEATURES-OF-THE-SYSTEM.md
│   ├── 08-USERS-OF-THE-SYSTEM.md
│   ├── 09-ARCHITECTURE-DIAGRAM.md
│   ├── 10-UML-DIAGRAMS.md
│   ├── 11-DATABASE-DESIGN.md
│   ├── 12-GUI-DESIGN.md
│   ├── 13-MIS-REPORTS-DESIGN.md
│   ├── 14-CONCLUSION-AND-FUTURE-SCOPE.md
│   ├── openapi.yaml
│   ├── diagrams/
│   │   └── (diagram images)
│   ├── screens/
│   │   └── (wireframe images)
│   └── Certificate.pdf (provided by the guide after approval)
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── models/
│   │   └── middleware/
│   ├── .env.example
│   └── package.json
├── frontend/
│   └── mobile/
│       ├── lib/
│       │   ├── screens/
│       │   ├── widgets/
│       │   └── api/
│       └── pubspec.yaml
└── ppt/
```

This project is a phone app, so there is no `frontend/web/` folder. It does not train its own machine-learning model, so there is no `ml/` folder.

The documents in `docs/` are numbered 01 to 14, in the order they appear in the final project report. The title page, college certificate, acknowledgement and index are provided by the project guide. Once the guide approves the project, the signed certificate is committed as `docs/Certificate.pdf`.

## Getting Started

The code is not written yet. Once development begins, the app will run with these steps:

```bash
# Backend
cd backend
npm install
cp .env.example .env   # fill in the values listed in .env.example
npm run dev

# Phone app
cd frontend/mobile
flutter pub get
flutter run
```

## Documentation Index

| Section | Document | Covers |
|---|---|---|
| 1 | [Introduction](docs/01-INTRODUCTION.md) | Background, purpose, overview |
| 2 | [Project Definition](docs/02-PROJECT-DEFINITION.md) | Problem statement, objectives, scope |
| 3 | [Project Profile](docs/03-PROJECT-PROFILE.md) | Key project facts |
| 4 | [Tools and Technology](docs/04-TOOLS-AND-TECHNOLOGY.md) | Stack, tools, deployment |
| 5 | [Feasibility Study](docs/05-FEASIBILITY-STUDY.md) | Technical, economic, operational, schedule, legal |
| 6 | [Modules of the System](docs/06-MODULES-OF-THE-SYSTEM.md) | Modules and API endpoints |
| 7 | [Features of the System](docs/07-FEATURES-OF-THE-SYSTEM.md) | Features by role, security |
| 8 | [Users of the System](docs/08-USERS-OF-THE-SYSTEM.md) | Roles and permissions |
| 9 | [Architecture Diagram](docs/09-ARCHITECTURE-DIAGRAM.md) | System architecture |
| 10 | [UML Diagrams](docs/10-UML-DIAGRAMS.md) | Class, use case, sequence, activity |
| 11 | [Database Design](docs/11-DATABASE-DESIGN.md) | ER diagram and data dictionary |
| 12 | [GUI Design](docs/12-GUI-DESIGN.md) | Wireframes |
| 13 | [MIS Reports Design](docs/13-MIS-REPORTS-DESIGN.md) | Management reports |
| 14 | [Conclusion and Future Scope](docs/14-CONCLUSION-AND-FUTURE-SCOPE.md) | Summary, testing, limitations, future scope |

The API specification is in [`docs/openapi.yaml`](docs/openapi.yaml).
