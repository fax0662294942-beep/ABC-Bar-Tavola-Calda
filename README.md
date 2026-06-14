# App Bar / Tavola Calda - Starter v0.1

Base tecnica Sprint 1.

## Cosa contiene

- Backend ASP.NET Core 8 Minimal API
- PostgreSQL tramite Docker Compose
- Modello dati iniziale
- Seed Bar ABC
- Utenti test: 1 Owner + 3 Operatori
- Login operatore con email/password
- Dashboard locale minimale
- Frontend React/Vite minimale

## Avvio PostgreSQL

```bash
docker compose up -d
```

## Avvio backend

Richiede .NET SDK 8.

```bash
cd backend/AppBar.Api
dotnet restore
dotnet run --urls http://localhost:5000
```

Swagger:

```text
http://localhost:5000/swagger
```

## Avvio frontend

```bash
cd frontend
npm install
npm run dev
```

Aprire:

```text
http://localhost:5173
```

## Utenti test

Password per tutti:

```text
Password123!
```

- owner@barabc.local
- anna@barabc.local
- luca@barabc.local
- giulia@barabc.local

## Nota

Questa è una base tecnica, non ancora il prodotto completo.
Serve per iniziare lo sviluppo reale dello Sprint 1.
