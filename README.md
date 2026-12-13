<p align="right">

[![Português](https://img.shields.io/badge/Português-009C3B?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/English-012169?style=for-the-badge)](README.en.md)

</p>

# Marlon Santos

**Desenvolvedor Back-end** · Python · FastAPI · PostgreSQL\
Bahia, Brasil · Aberto a vagas remotas (Brasil e exterior) e presenciais no Brasil

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/msantt)
[![Currículo](https://img.shields.io/badge/Currículo-111827?style=flat-square&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/12JhxRbQdsLOwP6qZf1aDNbgeZvMbwJ2G/view?usp=sharing)

Desenvolvo sistemas back-end para operações reais: APIs com regras de negócio claras, controle de acesso, trilha de auditoria e atualização em tempo real. Estudo Engenharia de Software, e meu projeto principal é um sistema de controle de expedição por palete, feito para a rotina real de uma indústria.

## Projetos em destaque

### [ControleEntrega](https://github.com/msantt/ControleEntrega): controle de expedição por palete

Sistema de logística que acompanha cada pedido, do faturamento à entrega, um palete de cada vez:\
`Pedido → Nota fiscal → Palete (QR code) → Despacho ao vivo`.

- **Máquina de estados dos paletes.** Cada bipagem move o palete por `AGUARDANDO → SEPARADO → CARREGADO → EM TRÂNSITO → ENTREGUE`, com caminhos de recusa e devolução. O status do pedido é calculado a partir dos paletes, nunca digitado à mão.
- **Quadro e mapa de despacho em tempo real** via WebSocket: os cards mudam de coluna conforme os coletores bipam os paletes.
- **Acesso por responsabilidade:** setor, cargo e nível (24 permissões), com exceções por pessoa, contas só por convite, bcrypt e JWT, e limite de tentativas de login por email e por IP.
- **Trilha de auditoria completa.** Toda bipagem, cancelamento e mudança de acesso fica registrada com quem fez e em qual aparelho.
- **Arquitetura em camadas.** Cada módulo de domínio é dividido em router → service → repository → models. Migrations versionadas com Alembic e testes com pytest.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

### [SUITS](https://github.com/msantt/SUITS): acompanhamento de processos jurídicos

Centraliza processos jurídicos em um só lugar: status, movimentações e o histórico de cada ação.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

## Stack

**Principal:** Python, FastAPI, SQLAlchemy, PostgreSQL, Alembic, pytest, React, Docker, Git

**Também já trabalhei com:** Java, Node.js, Flutter/Dart, MySQL/MariaDB, MongoDB

**Interesses:** segurança de aplicações e ferramentas de pentest (laboratório com Kali Linux)

## Idiomas

Português (nativo) · Inglês (básico, estudando)
