<h1 align="center">🚀 Scope Your Project – Gruppe 7</h1>

<h2 align="center">🌀 Release & Change Management</h2>

<p align="center">
Dieses Projekt behandelt den gesamten Lebenszyklus von Software-Releases –  
von der Versionierung über automatisierte Release-Prozesse  
bis hin zu Change-Control-Mechanismen und Deployment-Strategien.
</p>


---

## 🎯 Zielsetzung

Das Ziel ist es, eine strukturierte und nachvollziehbare Dokumentation zum Thema  
**Release & Change Management** zu erstellen.  
Dabei wird demonstriert, wie Teams Software-Releases effizient planen, dokumentieren und verwalten können.

Im Fokus stehen:
- **Version Management:** Semantic Versioning, Tags, automatisierte Release-Notes  
- **Change Control:** Changelog-Automation, Schedule-Management, Stakeholder-Kommunikation  
- **Deployment Strategien:** Phased Rollouts, Feature Flags, Rollback-Mechanismen  

---

## 📖 Inhalte

- [Getting Started](./Getting-Started)
- [Architecture](./Architecture)
- [Release & Change Management](./Release-&-Change-Management)
- [Troubleshooting](./Troubleshooting)
- [Glossary](./Glossary)
- [Contributing](./Contributing)

---

## 🧭 Überblick (Systemarchitektur)

Das folgende Diagramm zeigt die grundlegende **Systemarchitektur** unseres Projekts.  
Es visualisiert, wie die Hauptkomponenten – **Frontend/UI**, **API / Backend**, **Datenbank**  
und **externe Services** – miteinander interagieren.

```mermaid
graph LR
  A[🟦 Frontend / UI] -->|HTTP / REST| B[🟩 API / Backend]
  B -->|SQL / ORM| C[(🟨 Datenbank)]
  B -->|API Calls| D[🟥 Externe Services]


