# 🧱 Architecture

### 🎯 Zweck  
Übersicht über die Architektur und Konfiguration des Projekts **scope-your-project-gruppe-7**  
Thema: *Release & Change Management*

Diese Seite beschreibt die Systemkomponenten, deren Zusammenspiel und wie die Umgebung eingerichtet wird.  
Der Fokus liegt auf **Automatisierung**, **Transparenz** und **Reproduzierbarkeit** von Release-Prozessen.

---

## 🌐 Systemarchitektur

- **Backend / API:**  
  Serverlogik für Versionierung, Changelog-Automation und Release-Verwaltung  
  (Python / Node.js – je nach Projektstruktur)

- **Frontend / UI:**  
  Weboberfläche zur Darstellung und Steuerung von Release-Informationen

- **Datenbank:**  
  Speicherung von Release-Metadaten, Versionen und Deployments (z. B. PostgreSQL, SQLite)

- **CI/CD:**  
  Automatisierte Tests, Builds und Deployments über *GitHub Actions*  
  → ermöglicht kontinuierliche Integration & Delivery neuer Releases

---

## ⚙️ Konfiguration

Nachfolgend sind alle relevanten **Umgebungsvariablen (ENV)** aufgeführt,  
die für das lokale oder automatisierte Setup benötigt werden:

| Variable        | Beschreibung                                      |
|-----------------|----------------------------------------------------|
| `DB_URL`        | Datenbankverbindung                                |
| `API_KEY`       | Zugriff auf externe Services                       |
| `SECRET_KEY`    | Sicherheitsschlüssel                               |
| `RELEASE_TOKEN` | Authentifizierung für automatisierte Release-Workflows |

> 🚩 **Hinweis:**  
> Hinterlege diese Variablen lokal in einer `.env`-Datei  
> oder im GitHub-Repository unter **Settings → Secrets → Actions**.

---

## 🏗️ Architekturdiagramm

Das folgende Diagramm zeigt die zentralen Komponenten und deren Interaktionen im System:

```mermaid
flowchart TB
  A[🟦 Frontend / UI] -->|HTTP / REST| B[🟩 API / Backend]
  B -->|SQL / ORM| C[(🟨 Datenbank)]
  B -->|API Calls| D[🟥 Externe Services]
