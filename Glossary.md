# 📚 Glossary

### 🎯 Zweck  
Diese Seite definiert wichtige Begriffe und Abkürzungen, die im Projekt *scope-your-project-gruppe-7*  
(*Thema: Release & Change Management*) verwendet werden.  
Sie dient als Nachschlagewerk für alle Teammitglieder und erleichtert das Verständnis der Projektprozesse.

---

## 🧩 Begriffe

### 🔄 Release  
**Definition:** Ein Release ist eine veröffentlichte, stabile Version der Software.  
**Beispiel:** Version `v1.2.0` nach erfolgreichem Deployment im Produktionssystem.

---

### 🧮 Versioning  
**Definition:** Strukturierte Verwaltung von Software-Versionen mittels Semantic Versioning (SemVer).  
**Beispiel:**  
`MAJOR.MINOR.PATCH` → z. B. `2.3.1`  
- **MAJOR:** Breaking Changes  
- **MINOR:** Neue Features (abwärtskompatibel)  
- **PATCH:** Fehlerbehebungen  

---

### 🪣 Changelog  
**Definition:** Eine Datei (`CHANGELOG.md`), die dokumentiert, welche Änderungen, Fehlerbehebungen oder Features zwischen Versionen gemacht wurden.  
**Beispiel:**  
Eintrag im `CHANGELOG.md`:  
```
### Added
- Automatische Release Notes für v1.3.0
```

---

### ⚙️ CI/CD  
**Definition:** Continuous Integration (CI) und Continuous Deployment (CD) — automatisierte Prozesse zur Integration, Testung und Veröffentlichung neuer Softwareversionen.  
**Beispiel:** GitHub Actions Pipeline für automatisierte Tests und Deployments.  

---

### 🧰 Repository (Repo)  
**Definition:** Zentrale Ablage für Quellcode, Dokumentation und Automationsskripte.  
**Beispiel:**  
https://github.com/HSLU-Exercise/scope-your-project-gruppe-7  

---

### 🔑 Token  
**Definition:** Sicherheitsschlüssel für den Zugriff auf APIs oder Automatisierungen (z. B. GitHub Actions).  
**Beispiel:**  
`GITHUB_TOKEN`, `RELEASE_TOKEN`

---

### 🌍 Endpoint  
**Definition:** Eine konkrete URL einer API, über die bestimmte Release- oder Deployment-Funktionen angesteuert werden.  
**Beispiel:**  
`/api/v1/releases/latest`

---

### 🧱 Environment Variables (ENV)  
**Definition:** Konfigurationswerte, die im Code nicht direkt gespeichert, sondern über Umgebungsvariablen definiert werden.  
**Beispiel:**  
`DB_URL`, `API_KEY`, `SECRET_KEY`

---

### 🧩 Rollback  
**Definition:** Rückkehr zu einer vorherigen stabilen Version, wenn ein Release fehlschlägt.  
**Beispiel:**  
Rollback auf Version `v1.1.5` nach fehlgeschlagenem Deployment von `v1.2.0`.

---

## 🧠 Zusätzliche Begriffe

### 🧑‍💻 Backend / Frontend  
**Definition:**  
- **Frontend:** Benutzeroberfläche zur Anzeige und Steuerung der Releases.  
- **Backend:** Serverlogik, die Versionen, Changelogs und Deployments verwaltet.  

---

### 🧾 API  
**Definition:** Schnittstelle zur Kommunikation zwischen Frontend, Backend und externen Services (z. B. GitHub API).  
**Beispiel:**  
Abruf aktueller Release-Daten per REST-API.

---

### 📤 Deployment  
**Definition:** Der Prozess der Veröffentlichung eines neuen Software-Releases in einer Zielumgebung (z. B. Test oder Produktion).  
**Beispiel:**  
Automatisches Deployment über GitHub Actions nach erfolgreichem Testlauf.

---

### 🧪 Automation  
**Definition:** Einsatz von Skripten und Tools, um wiederkehrende Aufgaben (z. B. Testing, Release Notes, Deployments) automatisch auszuführen.  
**Beispiel:**  
Automatische Erstellung und Aktualisierung des `CHANGELOG.md` sowie Generierung neuer Releases über **release-please** (GitHub Action).