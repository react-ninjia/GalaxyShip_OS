<p align="center">
  <img src="assets/galaxyship_icon.svg" width="160" alt="GalaxyShip OS Logo">
</p>

<h1 align="center">GalaxyShip OS</h1>
<p align="center">
  Firmware ispirato a <b>Samsung One UI Liquid Glass</b> per <b>M5Stack Cardputer-Adv</b>
</p>

---

## Caratteristiche principali
- **Interfaccia Liquid Glass & Paesaggio Nordico**: rendering fluido senza lag grazie al double-buffering in RAM tramite `M5Canvas`.
- **Galaxy AI**: assistente intelligente basato sulle API di Google Gemini con lettura sicura della chiave API da microSD.
- **Camera S3R**: anteprima live wireless e scatto foto su microSD (`/DCIM`) collegando una **M5Stack AtomS3R-Cam**.
- **Galaxy Store**: download diretto dei firmware `.bin` della community Cardputer direttamente nella cartella `/apps/` della microSD.
- **Smart Hub (Moduli)**: scanner I2C automatico per la porta Grove (`G1`/`G2`) e schema pinout completo per il connettore posteriore Cap-Bus 14P.
- **Quick Settings & Impostazioni**: tendina rapida per Wi-Fi e luminosità schermo + regolazione volume codec audio ES8311 con salvataggio permanente in flash.

---

## Controlli da tastiera

| Tasto | Azione |
| :--- | :--- |
| **`;` `.` `,` `/`** | Navigazione (Su, Giù, Sinistra, Destra) e regolazione slider |
| **`Enter`** | Apri app / Conferma selezione / Scatta foto |
| **`Tab`** | Apri o chiudi i **Quick Settings** |
| **`ESC` (`` ` ``)** | Torna alla schermata **Home** da qualsiasi app |
| **`Backspace`** | Cancella carattere durante la digitazione |

---

## Configurazione microSD (Opzionale)
Formatta una microSD in **FAT32** per abilitare tutte le funzioni avanzate:
- `/DCIM/` — Cartella dove vengono salvate le foto scattate con **Camera S3R**.
- `/apps/` — Cartella dove **Galaxy Store** scarica i firmware `.bin` (avviabili tramite *M5Launcher*).
- `/galaxyship/config.txt` — File di testo per configurare **Galaxy AI** inserendo la riga:
  ```text
  GEMINI_KEY=la_tua_chiave_api_google_gemini
  ```

---

## Installazione rapida (tramite M5Launcher)
1. Scarica il file **`GalaxyShip_OS.ino.bin`** dalla sezione **Releases**.
2. Copia il file `.bin` sulla tua microSD.
3. Avvia il Cardputer-Adv con **M5Launcher** e seleziona `GalaxyShip_OS.ino.bin`.

## Compilazione da sorgente (Arduino IDE 2)
1. Installa il core **esp32** (`v3.1.1` stabile) dal Gestore Schede.
2. Installa le librerie **M5Cardputer**, **M5Unified**, **M5GFX** e **ArduinoJson**.
3. Seleziona **ESP32S3 Dev Module** con:
   - **USB CDC On Boot**: `Enabled`
   - **Flash Size**: `8MB (64Mb)`
   - **Partition Scheme**: `8M with spiffs (3MB APP/1.5MB SPIFFS)`
4. Apri `GalaxyShip_OS.ino` e carica sul dispositivo.

---

## Licenza
Distribuito sotto licenza **MIT**. Consulta il file `LICENSE` per maggiori dettagli.
