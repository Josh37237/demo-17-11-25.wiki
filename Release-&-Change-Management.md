# 🌀 Release & Change Management

### 🎯 Zweck
Diese Seite beschreibt die Prozesse, Methoden und Strategien rund um das **Release & Change Management** im Projekt **scope-your-project-gruppe-7**.  
Ziel ist es, konsistente, nachvollziehbare und **vollautomatisierte Release-Prozesse** sicherzustellen, die Transparenz und Stabilität im Entwicklungszyklus gewährleisten.

---

## 🚀 Zielsetzung
Das Release & Change Management regelt, **wie Änderungen geplant, getestet, freigegeben und dokumentiert** werden.  
Dadurch wird gewährleistet, dass jedes Release stabil, rückverfolgbar und technisch einwandfrei veröffentlicht werden kann.

Im Fokus stehen:
- 🔁 **Kontrollierte Änderungen:** Minimierung von Risiken bei neuen Deployments  
- 🤖 **Automatisierte Prozesse:** Reduktion manueller Fehlerquellen durch CI/CD-Workflows  
- 📈 **Nachvollziehbarkeit:** Jede Änderung ist dokumentiert, versioniert und getestet

---

## 🧭 Version Management

### 🧮 Semantic Versioning
Das Projekt folgt dem Prinzip des **Semantic Versioning (SemVer)** mit dem Schema `MAJOR.MINOR.PATCH`:
- **MAJOR:** inkompatible Änderungen (`BREAKING CHANGE` oder `feat!:` / `fix!:`)
- **MINOR:** neue Features (`feat:`)
- **PATCH:** Fehlerbehebungen (`fix:`)
- Andere Typen (`docs:`, `chore:`, `ci:` etc.) führen zu **keinem** Versionssprung

> Beispiel: `v1.4.2` → Major-Version 1, Minor-Version 4, Patch 2

### 🏷️ Tags & Releases
Jede stabile Version erhält automatisch ein **GitHub-Tag**, das direkt mit einem **Release** verknüpft ist. So lassen sich Änderungen und Artefakte eindeutig zurückverfolgen.

**Automatisierung:**
- 🤖 Der **release-please** Bot erstellt automatisch einen Release-Pull-Request (`chore(main): release x.y.z`)
- 🚀 Nach dem Merge erzeugt GitHub automatisch **Tag, Release & CHANGELOG-Update**
- 🧾 Die Versionsnummer wird direkt aus dem Repository-Manifest übernommen

---

## ⚙️ Change Control

### 🧾 Changelog Automation
Der **CHANGELOG.md** wird **vollautomatisch** aus den Commit-Nachrichten generiert.  
Die Struktur basiert auf [Keep a Changelog](https://keepachangelog.com/de/1.1.0/) und folgt **Semantic Versioning**.

> ⚠️ **Hinweis:** Das `CHANGELOG.md` darf **nicht manuell bearbeitet** werden. Es wird bei jedem Release automatisch aktualisiert.

**Beispielhafte Commit-Formate (Conventional Commits):**
- `feat(ui): add dark mode toggle`
- `fix(auth): handle expired token properly`
- `docs(readme): update setup instructions`
- `chore: clean up CI pipeline`

---

### 🗓️ Release Scheduling
- 🔁 Integrationstests laufen automatisch auf dem Main-Branch
- 🧱 Regelmässige stabile Releases werden automatisch erstellt
- 🛠️ Hotfix-Releases können bei Bedarf manuell ausgelöst werden

---

### 📣 Kommunikation
Stakeholder werden automatisch über **GitHub-Releases** und **Repository-Notifications** informiert.  
Release-Dokumentationen werden zentral im Wiki gepflegt.  
*(Troubleshooting ist auf der separaten Wiki-Seite dokumentiert.)*

---

## 🧠 Deployment Strategies

### 🪜 Phased Deployment
Neue Versionen werden schrittweise ausgerollt, um Risiken zu minimieren.  
Beispiel:
1. Test-Environment  
2. Staging  
3. Production

*Hinweis: In diesem Projekt simulativ umgesetzt – kein echtes Multi-Environment-Deployment.*

---

### 🎚️ Feature Flags
Feature Flags ermöglichen es, neue Funktionen **selektiv zu aktivieren oder deaktivieren**, ohne neue Deployments auszulösen.  
*(Konzeptuell beschrieben, nicht im Projekt implementiert.)*

---

### 🔁 Rollback-Mechanismen
Im Fehlerfall kann über GitHub Actions oder per Tag-Revert automatisch ein **Rollback auf die letzte stabile Version** erfolgen.  
Damit bleiben Deployments sicher und kontrollierbar.

---

## 📊 Prozessübersicht (Diagramm)

```mermaid
flowchart LR
  A[💡 Commit / Merge] --> B[⚙️ semantic-pr Check]
  B --> C[🧾 Automated Tests]
  C --> D[🤖 release-please PR]
  D --> E[🚀 Merge → Tag + Release + CHANGELOG]
  E --> F[📄 Automatisierte Versionierung]
  E --> G[🔙 Rollback Option]
