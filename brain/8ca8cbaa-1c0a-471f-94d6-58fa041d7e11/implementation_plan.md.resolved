# Local Development Setup Plan

We will set up your system to run locally in Laragon so you can test and enhance the flow, even without your physical hardware (Arduino, Thermal Printer, Barcode Scanner). 

## Open Questions
- Do you have any database seeders (dummy data for document types, departments, etc.) that you want me to run, or do you prefer to start with a completely empty database?

## Proposed Changes

### 1. Database Setup (SQLite)
Since you want the database to live inside the folder and you are just testing, **SQLite** is the perfect choice. It stores your entire database in a single file inside the `database/` folder, meaning you don't even need to open Laragon's MySQL or phpMyAdmin.
#### [NEW] `file:///c:/Users/Acer/Downloads/kiosk-system/kiosk/kiosk/database/database.sqlite`
#### [MODIFY] `file:///c:/Users/Acer/Downloads/kiosk-system/kiosk/kiosk/.env`
- Change `DB_CONNECTION=mysql` to `DB_CONNECTION=sqlite`
- Remove the `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` lines.

---

### 2. Hardware Mock Mode
To allow you to test the Kiosk form without getting stuck waiting for a physical drawer to open, I will add a tiny "Mock Mode" wrapper to your WebSocket. 
* **How it works:** It will try to connect to your Arduino. If it fails (because it's not plugged in), it will automatically intercept your `ws.send()` commands and fake a response (e.g., replying with `OPEN_DRAWER1` 500ms later). 
* **Why this is safe:** It changes ZERO of your existing variables or logic. When you plug your real hardware back in, it will automatically use the real hardware.

#### [MODIFY] `file:///c:/Users/Acer/Downloads/kiosk-system/kiosk/kiosk/resources/views/kiosk/submit.blade.php`
- Add a small `ws.onerror` fallback that overrides `ws.send` to dispatch fake `MessageEvent`s back to your existing listener when the socket is offline.

---

## Verification Plan

### Automated Commands
Once you approve this plan, I will run the following commands on your machine to get everything running:
1. `composer install`
2. `npm install`
3. `npm run build`
4. `php artisan migrate`

### Manual Verification
After the setup is complete:
1. You can open Laragon, start your web server, and navigate to the local site.
2. You can go to `/kiosk` and test submitting a document. The form should successfully "mock" the drawer opening, show you the tracking code, and submit the document without needing the physical thermal printer.
