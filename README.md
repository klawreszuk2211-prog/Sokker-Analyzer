# Sokker-Analyzer
# Sokker Talent & Career Lab — Release 1.0

A Streamlit analytics tool for managing squad rosters, training history, and player data from **Sokker.org**, paired with the browser extension (**Sokker Squad Exporter**) and a database prepared for a clean start.

> **Release version:** `1.0`
> **Documentation:** `ENG_Readme 1.0.txt` / `PL_Readme 1.0.txt`
> **Supported extension browsers:** Microsoft Edge, Google Chrome, Opera *(Firefox is not supported)*
> **Languages:** English and Polish documentation, separate extension variants (`EN` and `PL`), and a `PL` / `EN` switcher in the current UI (with planned support for additional languages such as French, Italian, Spanish, Ukrainian, Portuguese, and Arabic).
> **Feature status:** not all features mentioned in the documentation or UI are enabled in this release — in particular, the network XML importer is currently disabled and may be removed in a future version since importing `.json` skills via the browser extension works and does not load the server.
> **Disclaimer:** unofficial analytical tool, not affiliated with the creators of Sokker.org. Data is stored locally.

---

## 1. App Installation and Import Button

### Step 1: Running the App on a Clean Database
1. Run `SokkerAnalyzer_Setup.exe` and choose a destination folder on your drive (in a `.rar` archive, the installer may sit alongside the extension folder).
2. The runtime environment and application files are set up by the installer — if you run directly from Python sources instead, install the required dependencies from `requirements.txt` (including `streamlit`, `pandas`, and packages required by the database, import, and OCR modules).
3. Start the app on a **fresh, empty database** (or use the database reset/cleanup option in the sidebar) to avoid leftovers from earlier tests or manual entries.

### Step 2: Installing the “Sokker Squad Exporter” Extension
1. Pick the extension folder for your language (in a `.rar` archive as a separate folder or in the installation directory — English files/folder use the `ENG_` prefix to avoid conflicts with the Polish version).
2. In Microsoft Edge, open **`edge://extensions`** (or the corresponding extensions page in Chrome / Opera), or run the `.bat` helper in the extension folder if provided.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the folder containing the relevant `manifest.json` (along with its `popup.html` / `popup.js` or `ENG_popup.html` / `ENG_popup.js` files).
5. Pin the extension icon to the browser toolbar for quick access.

### Step 3: Fetching Data and Using the Import Button in the App
1. Sign in to your account on **`sokker.org`**.
2. Click the **Sokker Squad Exporter** extension icon and choose the squad export option (e.g., `Download squad (27)` in the English version or `Pobierz skład (27)` in the Polish version), saving the JSON file to disk.
3. In the app sidebar (**Settings & Import**), expand **📥 Import from file (JSON / CSV)**.
4. Select your `.json` or `.csv` file (or download a sample template first) and click **“Import to database”**.
  - New players and training entries are added to the database.
  - Subsequent imports of newer data should not duplicate entries already saved for the same player and training date.

---

## 2. Import Modes

The app supports several ways to feed data depending on your source and workflow stage:

- **JSON file import (including browser extension export):** loading a structured JSON file (for example exported via the extension from Sokker training reports) and saving records to the database — the recommended approach that avoids server load.
- **CSV file import:** loading tabular data in CSV format matching the template layout.
- **Initial import onto a clean database:** first population of an empty database with a full squad and training history export.
- **Incremental / weekly import:** loading fresh data after new Sokker training weeks to append new entries without duplicating past history.
- **XML importer (login / password) — currently disabled:** this feature is turned off in this version and may eventually be removed because importing `.json` skills via the browser extension works without loading the server.
- **Screenshot import (OCR):** recognizing training data from an uploaded image (`png`, `jpg`, `jpeg`, `webp`) in the **Trainings & OCR** view, with manual table editing before saving.
- **Manual entry and editing:** adding new players, manually logging individual trainings, and updating base skills in the UI.

---

## 3. What the App Can Do

- **Language switcher (`PL` / `EN`):** quick UI language toggle at the top of the sidebar.
- **Squad overview and sorting:** viewing the player list with sorting by last name, first name, ID, age, rating metrics, training count, and quick navigation to a player card.
- **Player card, physical stats, and quick switching:** viewing player details (including age, country, height, weight, and BMI), a form to fill in or update physical metrics, notes/ID, switching between players from the top bar, and returning to the squad roster.
- **Skills overview and forecast:** viewing player skills (in a two-column layout highlighting recent jumps) along with forecasts and charts based on sidebar settings.
- **8-position fit evaluation:** ranking player fit across 8 roles (`GK`, `MD`, `SD`, `DM`, `M`, `W`, `OM`, `S`), viewing Top 3 highlights, and editing or resetting percentage weights per position.
- **Training management and OCR:** browsing saved trainings, adding new entries (including coach skill on training day, general training divided by 7, and side jumps), editing base skills, toggling the “Advanced” flag, deleting selected trainings, and parsing/correcting OCR entries.
- **Database management:** viewing the database filename, deleting all players after checkbox confirmation, and wiping the entire database before starting fresh.

---

## 4. How to Use Each Feature

### A. Sidebar — Language, Parameters, and Coach Settings
- **When to use:** before analyzing players or reviewing forecasts when you want to switch language (`PL` / `EN`) or adjust inputs (such as expected Efe, forecast horizon, forecast age, and per-skill head coach levels with `COACH_FACTOR` multipliers).
- **How it works:** changing sidebar controls refreshes player views, forecasts, and summaries.

### B. Adding a New Player
- **When to use:** when you want to manually add a player to the database along with a note or identifier (such as `id:...`).
- **How it works:** under **➕ Add new player**, enter last name, first name, and an optional note, then click **“Save player”**.

### C. XML Importer (login / password)
- **When to use:** in the current build this feature is disabled (`The XML importer is currently disabled in this version.`) and may be removed in the future in favor of `.json` import via the browser extension.
- **How it works:** use JSON export from the browser extension and file import instead of XML login.

### D. File Import (JSON / CSV) and Templates
- **When to use:** on initial database setup and on subsequent updates from JSON or CSV files (including browser extension exports).
- **How it works:** under **📥 Import from file (JSON / CSV)**, you can download sample templates (**“Download JSON template”**, **“Download CSV template”**), pick a file, and click **“Import to database”**.

### E. Database Management (Deleting Players / Wiping Database)
- **When to use:** when you want to remove all players and their trainings or wipe the entire database before starting fresh (for example before a clean import).
- **How it works:** under **🧹 Database**, you can check the confirmation box and click **“Delete all players”** or use **“Wipe entire database”**. This removes records from the database and returns to the roster view.

### F. Squad Roster and Opening a Player Card
- **When to use:** when starting work in the app to browse the squad, sort rows, and select a player.
- **How it works:** choose the sort field and direction, then click **“Open →”** on the selected player's row.

### G. Player Card: Physical Stats and 🧩 Skills & Forecast Tab
- **When to use:** when you want to view or update a player's age, country, height, weight, and BMI, and check current skill levels, recent jumps, and upcoming training forecasts.
- **How it works:** use the expandable physical stats form to save updates, and in **🧩 Skills & Forecast** inspect the two-column skill table, summary metrics, forecast table, and line chart (when training entries exist).

### H. Remaining Player Card Tabs: 🎯 Positions (8 roles), ➕ Add Training, 🕰️ Trainings & OCR, and 🗑️ Delete Player
- **When to use:** when you want to evaluate fit for 8 roles and customize their weights, manually add a training (including coach skill on training day, general training divided by 7, and side jumps removable with `✖`), browse or delete trainings, toggle the “Advanced” flag, run OCR on a screenshot, or permanently delete a player.
- **How it works:** pick the relevant tab on the player card, fill in or verify the data (especially for OCR imports, position weights, and manual overrides of the advanced training flag), and save changes to the database.
