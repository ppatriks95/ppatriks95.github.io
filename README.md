# Patrik Gellert · Portfolio

🌐 **Live: [ppatriks95.github.io](https://ppatriks95.github.io)**

Persönliche Entwickler-Website von Patrik Gellert (Software Developer, C# / .NET). Modernes Dark-Design mit animiertem Partikelnetz, Aurora-Hintergrund und Scroll-Effekten.

## Features

- **Live-Projekte:** Lädt öffentliche Repositories automatisch über die GitHub-API (neueste zuerst, 10 Min. Cache, „NEU“-Label für Repos der letzten 14 Tage). Neue Repos erscheinen ohne Änderung an der Seite.
- **Zweisprachig:** Deutsch und Englisch per Umschalter, Auswahl wird gespeichert, Standard ist die Browsersprache.
- **Featured Project:** Eigene Projektseite für das Klipper-Repo.
- **Barrierearm:** respektiert `prefers-reduced-motion`, responsive bis Smartphone.
- **Ohne Build-Schritt:** eine `index.html`, kein Framework, keine Abhängigkeiten.

## Aufbau

| Datei | Zweck |
| --- | --- |
| `index.html` | Seite inkl. CSS, JavaScript und Übersetzungen |
| `avatar.jpg` | Profilbild |
| `_config.yml` | GitHub-Pages-/Jekyll-Konfiguration |

## Lokal ansehen

```powershell
python -m http.server 8000
```

Dann `http://localhost:8000` öffnen.

## Anpassen

- GitHub-Benutzer für den Repo-Loader: Konstante `USER` im Skript am Ende der `index.html`.
- Texte beider Sprachen: Objekt `T` (`de` / `en`) in der `index.html`.

## Links

- 🌐 Website: <https://ppatriks95.github.io>
- 🛒 Live-Demo Voltio Shop: <https://ppatriks95.github.io/voltio-shop/>
- 💻 GitHub: <https://github.com/ppatriks95>
- 📸 Instagram: <https://instagram.com/pppatriks>
