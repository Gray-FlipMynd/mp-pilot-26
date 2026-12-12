# Matholia — Session-Handover (Stand: v2.0.0 „Cozy Atelier & Erlebniswelt“)

> **Nutzung im neuen Chat:** Lade `Matholia-v2.0.0-Quellcode.zip` hoch (oder verbinde dein GitHub-Repo) und füge diese Datei ein. Der Agent ist damit sofort wieder auf 100 % Stand.

---

## 1. Projekt-Steckbrief
- **App-Name:** **Matholia** (ursprünglich *Mathepfad*)
- **Zielgruppe:** Angehende Erzieherinnen & Erzieher (Klasse 10, Mittlerer Bildungsabschluss / MBA, Deutschland)
- **Live-Pilot-PWA:** `https://gray-flipmynd.github.io/mp-pilot-26/` (QR-Code-Installation für Schüler-iPhones & Android)
- **Tech-Stack:** Vite 6 + TypeScript + Capacitor 7 (PWA + iOS + Android), 100 % Offline-Betrieb, AES-256-verschlüsselter Vault (`public/content/vault.json`), DSGVO-konform (null externe Server/Tracker).
- **Lehrkraft-Auswertung:** Spielstand-Export (`.json`, Format `v2`) muss kompatibel zu `Mathepfad_Lehrkraft_Auswertung.html` bleiben.
- **Aktuelle Version:** **`v2.0.0`** (`package.json`, `ProfileView.ts`, SW-Cache `matholia-v22`, Git-Tag `v2.0.0-pilot`).

---

## 2. Aktueller Entwicklungs- & Wettbewerbsstand
Es läuft ein direktes Entwicklungs-Duell (**Funktionalität & Ästhetik**) zwischen diesem Strang (**Antigravity**) und **GPT 6.3 Astra** (Branch `codex/project-bloom` im Repo `Gray-FlipMynd/Matholia_Pilot`):
- **Aktueller Stand:** **2:2** — Runde 5 wurde soeben mit **Matholia v2.0.0** eingereicht; wir warten auf Astras Antwort und das Urteil des Users.
- **Aktuelles Lieferformat:** **Nur PWA** (`Matholia-PWA-Webpaket.zip` + 1-Datei-Offline-Vorschau `Matholia_App_Vorschau.html`). **Kein APK-Build nötig**, bis der User final zufrieden ist!

---

## 3. Was in v2.0.0 bereits fertig & verifiziert ist
### A. Cozy Atelier Design & Erlebniswelt (v1.6.0 → v2.0.0)
- **4 Atelier-Themes:** `Salbei`, `Terrakotta`, `Honig`, `Abendlicht` (warmer Dark Mode mit Topbar-Schnellschalter `🌙`/`☀️`).
- **Startbildschirm (`src/views/GateView.ts`):** Illustrierter Kita-Hof-Banner (`story_hof.jpg`), Klassen-Zugangscode-Feld (Code darf **nie** als Klartext auf dem Startbildschirm stehen!) plus **Schnupper-Modus ohne Code** für *Kita-Sommerfest* & *Sternenpfad* (gesammelte Sterne bleiben nach dem Entsperren erhalten).
- **🎨 Kita-Sommerfest (`src/views/SommerfestView.ts`):** 4 Kapitel (*Leseecke*, *Kräuterbeet*, *Saftbar*, *Sommerfest*), 12 Aufgaben (36 ★), 3 rotierende Maßpläne, eigenes Aquarell-Hofbild (`public/assets/story_hof.jpg`), taktile Mathe-Werkbänke (`5×4`-m²-Flächenraster mit Rechteck-Prüfung, Live-SVG-Kräuterabstand, Live-`1:3`-Apfelsaft-Karaffe, Wimpelkette, `ggT`-Bruchprüfung), Projektheft & druckbares **A4-Portfolio** (`@media print`).
- **🐾 Haustier-Sternenpfad (`src/views/StarPathView.ts`):** 16 Kopfrechen- & Prozent-Wolkeninseln (48 ★) in 4 Welten über eigenem Abendhimmel (`public/assets/story_sky.jpg`), mit dem **eigenen Garten-Haustier** (Milo/Kibo/Hoppel/Fips aus `pets_hd.png`), 5 kosmischen Auren (*Funke → Sternenpfote*), **BFS-Optimal-Tipp** (`solveStarLevel`, alle 16/16 Inseln mathematisch verifiziert ohne 1-Zug-Abkürzungen) & 48-Sterne-Atlas.
- **🏡 Kita-Garten & Kita-Haus (`src/garden/GardenEngine.ts`, `src/views/GardenView.ts`):** Bleibt als **Tab 2** in der unteren Navigation (`Pfad`, `Garten`, `Praxis`, `Lexikon`, `Profil`), inkl. Indoor-/Outdoor-Positionspersistenz, wachsender Kita-Gruppe & Rezepten, Haustieren, Wildtieren, Avatar-Anpassung, Deko-Umbau, Medaillen-Vitrine und Batch-Ernte (`Alle ernten`).

### B. Gehärtete Didaktik-, Mathematik- & PWA-Engine (v1.7.0 → v1.7.2)
- **Strenge Antwortprüfung (`src/core/mathEval.ts`):** Exakte Ganzzahlen, aufgabenspezifische Rundungsgenauigkeit (`33,34` wird bei `33,33` abgelehnt), `ggT`-Kürzungs-Hinweis bei Brüchen (ohne Bestrafung), Ablehnung kopierter Dezimalzahlen bei Bruchaufgaben.
- **Echte Stufe-3-Transferaufgaben (`src/core/tier3Transfer.ts`):** **98/98** dynamische Unterthemen mit eigenständigen Prüfungs-Transfer-Aufgaben (29.400 Aufgaben automatisiert geprüft, 0 Fehler).
- **FSRS-Spaced-Repetition & Prüfungsreife (`src/core/srs.ts`):** Getrennte Anzeige von **MBA-Lernfortschritt** und **🎯 Prüfungsreife**, Anti-Gaming-Wiederholungslogik (`advanceRetryEntry`), keine Punkte nach Anzeige des Lösungswegs.
- **Offline-PWA & Auto-Update (`public/sw.js`, `vite.config.ts`, `src/main.ts`):** Vite-`closeBundle`-Plugin injiziert automatisch alle gehashten JS/CSS-Bundles in `dist/sw.js` (`matholia-v22`); `updateViaCache: 'none'`, Foreground-`reg.update()` und automatischer `controllerchange`-Reload sorgen für sofortige iPhone-Updates.
- **Sicherheit:** `android/keystore.properties` und `*.jks` sind aus `.gitignore` ausgeschlossen und vollständig aus der Git-Historie entfernt.

---

## 4. Harte Regeln & User-Präferenzen (UNBEDINGT EINHALTEN!)
1. **Kein „Alle gießen“-Button!** Der User hat ihn ausdrücklich entfernen lassen — manuelles Gießen, `copper_can` und `Alle ernten` bleiben erhalten.
2. **Kein Klartext-Passwort** auf dem Startbildschirm (`GateView`).
3. **Keine Keystores / Passwörter** ins Repository oder in ein ZIP packen.
4. **Untere Navigation behält 5 Tabs** inkl. `🏡 Garten` an Position 2.
5. **Keine Punkte nach „Lösungsweg zeigen“** in Aufgaben.
6. **PWA zuerst:** Immer `Matholia-PWA-Webpaket.zip` + `Matholia_App_Vorschau.html` (via `python3 tools/build_preview_html.py`) bauen und per TypeScript + Build + Live-Mobile-QA (`390×844`) selbst prüfen. APK erst auf explizite Anfrage bauen.
7. **Sprache:** Deutsch, direkt, praxisnah, prägnant.

---

## 5. Nützliche Befehle im Projektverzeichnis
```bash
npm install
npm run build                                        # TypeScript + Vite-Build + SW-Precache-Injektion
python3 tools/build_preview_html.py                  # Erzeugt 100% eigenständige Matholia_App_Vorschau.html
```
