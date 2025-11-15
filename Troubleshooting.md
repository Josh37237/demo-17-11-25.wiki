# 🛠 Troubleshooting

### 🎯 Zweck  
Diese Seite hilft bei der Behebung häufiger Probleme im Projekt *scope-your-project-gruppe-7*.  
Sie enthält bekannte Fehler, deren Ursachen und mögliche Lösungen — insbesondere beim **Setup**, **Deployment** und bei der **Automatisierung von Releases** (*Release & Change Management*).

---

## ⚙️ Häufige Probleme

### ⚠️ Fehler 1: *"Command not found"*
- **Ursache:** Abhängigkeiten (Python/Node) sind nicht installiert.  
- **Lösung:**
```bash
pip install -r requirements.txt
# oder
npm install
```

---

### 🔒 Fehler 2: *"Permission denied"*
- **Ursache:** Fehlende Berechtigungen auf Dateien/Verzeichnisse.  
- **Lösung:**
```bash
# Setup-Skript ausführbar machen
chmod +x setup.sh
# Alternativ mit Administratorrechten starten
sudo ./setup.sh
```

---

### 🔑 Fehler 3: *"Invalid API key"*
- **Ursache:** Die `.env`-Datei ist nicht korrekt konfiguriert oder der API-Key fehlt.  
- **Lösung:**
```env
# Beispiel für eine gültige .env-Datei
API_KEY=abcdef123456789
SECRET_KEY=my_secret_token
DB_URL=postgres://user:pass@localhost:5432/dbname
RELEASE_TOKEN=token_for_ci_cd
```

> 💡 **Tipp:** Prüfe bei CI/CD-Problemen die Repository-Secrets unter **Settings → Secrets → Actions**.

---

### 🌐 Fehler 4: *"Connection refused"*
- **Ursache:** Der Server läuft nicht oder lauscht am falschen Port.  
- **Lösung:**
```bash
# Server starten (Python)
make start
# Server starten (Node.js)
npm run start
# Server-Logs prüfen
tail -f logs/server.log
```

---

### 🧠 Fehler 5: *"Changelog update failed"*
- **Ursache:** CI/CD-Workflow konnte das `CHANGELOG.md` nicht aktualisieren (fehlende Rechte/Token).  
- **Lösung:**
```bash
git pull
git add CHANGELOG.md
git commit -m "fix: changelog update permission"
git push
```
> ⚙️ **Hinweis:**  
> Das `CHANGELOG.md` wird automatisch durch **GitHub Actions** aktualisiert.  
> Manuelle Änderungen an dieser Datei sind **nicht nötig** und können zu Konflikten führen.  
> Wenn das Problem weiterhin besteht, überprüfe:  
> 
> •  **die Berechtigungen des Repository-Tokens (`RELEASE_TOKEN`)**  
> •  **ob der Workflow auf dem richtigen Branch (z. B. `main`) läuft**  
> •  **und ob der `release-please`-Workflow erfolgreich abgeschlossen wurde**

---

## 💬 Tipp zum Debugging
1. 📜 Logdateien prüfen (`logs/` oder CI-Console Output).  
2. ⚙️ `.env`-Datei vorhanden und korrekt?  
3. 🔑 Sind `API_KEY` und `RELEASE_TOKEN` gültig?  
4. 🔁 Notfalls frisch klonen & Setup erneut ausführen.

---