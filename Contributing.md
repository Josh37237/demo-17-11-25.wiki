# 🤝 Contributing

### 🎯 Zweck  
Diese Seite beschreibt, wie Teammitglieder zum Projekt *scope-your-project-gruppe-7* beitragen können.  
Sie definiert gemeinsame Standards für **Branches**, **Commits**, **Pull Requests** und **Code-Reviews**  
— angepasst an unser Projektthema *Release & Change Management*.

---

## 🌿 Branch-Strategie

Eine klare Branch-Struktur sorgt für Stabilität und Übersicht im Entwicklungsprozess:

| Branch | Zweck |
|--------|--------|
| `main` | Geschützter Hauptbranch mit stabilen, getesteten Releases |
| `develop` | Entwicklungsbranch für neue Features und Änderungen |
| `feature/*` | Branches für neue Funktionen oder Module |
| `fix/*` | Bugfixes oder kleinere Korrekturen |
| `docs/*` | Dokumentations- und Wiki-Anpassungen |
| `release/*` | Vorbereitung und Tests für neue Versionen |

> 💡 **Tipp:**  
> Branch-Namen sollten **kurz, beschreibend** und **einheitlich** sein (z. B. `feature/auto-changelog` oder `fix/api-endpoint`).

---

## 📝 Commit-Nachrichten

Wir verwenden das **Conventional Commit Format**, damit Änderungen automatisch ins `CHANGELOG.md` übernommen werden können.

**Format:**
```
<type>: <kurze Beschreibung>
```

**Gültige Types:**
- `feat` → Neue Features  
- `fix` → Fehlerbehebungen  
- `docs` → Änderungen in Dokumentation oder Wiki  
- `refactor` → Code-Verbesserungen  
- `chore` → Wartungsarbeiten (CI/CD, Dependencies, Cleanup)

**Beispiel:**
```bash
git commit -m "feat: add automated release workflow"
```

---

## 🚀 Pull Requests

Regeln für Pull Requests (PRs):

- Jeder PR benötigt mindestens **einen Reviewer** 👀  
- Beschreibe im PR-Template **klar den Zweck** und **betroffene Dateien**  
- **Tests und Linter** müssen erfolgreich laufen, bevor gemergt wird  
- Kleine PRs sind besser als riesige, unübersichtliche Commits  
- Nach dem Merge werden die Änderungen automatisch in den **Release-Prozess integriert**

> 🔧 **Automatisierung:**  
> GitHub Actions erstellt nach Merge automatisch ein neues Release-Tag  
> und aktualisiert `CHANGELOG.md`.

---

## 🔍 Code Reviews

Ein guter Review sichert die Qualität des Projekts:

- Sei **konstruktiv, respektvoll und präzise**  
- Gib **konkrete Vorschläge** statt allgemeiner Kritik  
- Stelle sicher, dass alle Tests erfolgreich sind  
- Nutze Kommentare zur **Verbesserung des Workflows**  
- Fokus auf: **Lesbarkeit, Sicherheit, Konsistenz**

> 💬 Reviews sind Teil des *Change Control Prozesses* —  
> jede Änderung wird dokumentiert, getestet und nachvollziehbar freigegeben.

---

## 📘 Dokumentation

Änderungen im Projekt müssen **zeitnah dokumentiert** werden:

- Ergänze oder aktualisiere das Wiki bei Feature- oder Prozessänderungen  
- Screenshots, Diagramme und Beispiele sind erwünscht  
- Jede relevante Änderung sollte im **Changelog** oder unter **Release Notes** erscheinen

> 🧠 **Ziel:**  
> Das Projekt bleibt langfristig **wartbar**, **nachvollziehbar** und **einheitlich dokumentiert**.

---