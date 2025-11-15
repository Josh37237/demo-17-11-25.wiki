# 🚀 Getting Started

### 🎯 Zweck  
Onboarding in das Projekt **scope-your-project-gruppe-7**  
Thema: *Release & Change Management*

Dieses Dokument erklärt, wie du das Projekt lokal einrichtest, welche Voraussetzungen nötig sind  
und wie du die Umgebung für Entwicklung, Test und Deployment vorbereitest.

---

## ⚙️ Voraussetzungen

- **Git** & Zugriff auf das Repository  
- **Lokale Runtime:** Python oder Node.js (je nach Projekttyp)  
- **Zugriff auf Secrets / ENV:** (siehe [🧱 Architecture → Konfiguration](../wiki/Architecture))  
- **Zugriff auf das HSLU GitHub-Classroom Repository**

---

## 🧬 Klonen & Setup

Führe die folgenden Befehle im Terminal aus, um das Projekt lokal einzurichten:

```bash
# Repository klonen
git clone https://github.com/HSLU-Exercise/scope-your-project-gruppe_7.git
cd scope-your-project-gruppe_7

# Installation (je nach Projekttyp)
make setup             # falls ein Makefile vorhanden ist
# oder
pip install -r requirements.txt   # für Python-Projekte
npm install                      # für Node.js-Projekte
