<p align="right">

[![Português](https://img.shields.io/badge/Português-009C3B?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/English-012169?style=for-the-badge)](README.en.md)

</p>

# Marlon Santos

**Back-end Developer** · Python · FastAPI · PostgreSQL\
Bahia, Brazil (UTC−3) · Open to remote roles worldwide and on-site roles in Brazil

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/msantt)
[![Resume](https://img.shields.io/badge/Resume-111827?style=flat-square&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/12JhxRbQdsLOwP6qZf1aDNbgeZvMbwJ2G/view?usp=sharing)

I build back-end systems for real operations: APIs with clear domain rules, access control, audit trails and real-time updates. I'm a Software Engineering student, and my main project is a pallet-level shipping control system, built around the real workflow of a factory.

## Featured projects

### [ControleEntrega](https://github.com/msantt/ControleEntrega): pallet-level shipping control

A logistics system that tracks every order from invoice to delivery, one pallet at a time:\
`Order → Invoice → Pallet (QR code) → Live dispatch`.

- **State machine for pallets.** Each scan moves a pallet through `WAITING → PICKED → LOADED → IN TRANSIT → DELIVERED`, with refusal and return paths. Order status is derived from its pallets, never typed by hand.
- **Real-time dispatch board and map** over WebSocket: cards change columns as handheld scanners read pallets.
- **Role-based access** by department, role and level (24 permissions), with per-person overrides, invite-only accounts, bcrypt and JWT, and login rate limiting by email and by IP.
- **Full audit trail.** Every scan, cancellation and access change is recorded with who did it and on which device.
- **Layered architecture.** Each domain module is split into router → service → repository → models. Versioned migrations with Alembic, tested with pytest.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

### [SUITS](https://github.com/msantt/SUITS): legal case tracking

Tracks legal cases in one place: status, filings and the history of every action.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

## Stack

**Main:** Python, FastAPI, SQLAlchemy, PostgreSQL, Alembic, pytest, React, Docker, Git

**Also worked with:** Java, Node.js, Flutter/Dart, MySQL/MariaDB, MongoDB

**Interests:** application security and pentest tooling (Kali Linux lab)

## Languages

Portuguese (native) · English (basic, studying)
