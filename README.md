# cloud-app - Ihor Oliinyk, 96709

Imie Nazwisko: Ihor Oliinyk
Numer studenta: 96709

## Stos technologiczny

Front-end: React 19  
Back-end: Node.js 24 (REST API - Express)  
Baza danych: Azure SQL

## Mapa na uslugi Azure

| Element | Usluga w Azure |
| --- | --- |
| Front-end | Azure Static Web Apps (lub Azure App Service - Static Web) |
| Back-end API | Azure App Service (Linux) |
| Baza danych | Azure SQL Database |

# cloud-app

## Status Projektu
* [x] **Artefakt 1:** Architektura i struktura folderów.
* [x] **Artefakt 2:** Środowisko wielokontenerowe uruchomione lokalnie (Docker Compose).

## Wymagania
- Docker / Docker Compose

## GitHub Remote
`https://github.com/Pok1s/cloud-app`

## Uruchomienie lokalne (Docker Compose)
```bash
docker compose up -d --build
```

```bash
docker ps
```

Frontend:
- http://localhost

Backend health:
- http://localhost:3001/api/health

## Wdrożenie (Azure)
Instrukcje przygotujesz na kolejnym etapie zgodnie z wymaganiami prowadzącego.

