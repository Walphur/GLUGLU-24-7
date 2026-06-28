# GluGlu Vending

Single-service Node.js/Express app: a touchscreen kiosk UI for a water vending machine ("GluGlu"), with MercadoPago payment integration and an HTTP bridge to an ESP32 micro-controller.

- `server.js` — Express server (static files + API endpoints).
- `index.html`, `style.css`, `script.js`, `gluglu.png` — kiosk frontend (vanilla JS, no build step).

## Cursor Cloud specific instructions

- Run the app with `npm start` (i.e. `node server.js`). It listens on `http://localhost:3000` (override with `PORT`). There is no build step (vanilla HTML/CSS/JS served statically) and no hot reload — restart the process after editing `server.js`.
- There are no automated tests and no lint config defined in `package.json`.
- The MercadoPago access token is currently hardcoded in `server.js` (not read from env). `POST /create_preference` calls the live MercadoPago API and needs network access; it returns a real `init_point`/QR. The frontend payment screen renders the QR via the external `api.qrserver.com` service.
- Backend state (`orders`, `colaDeCarga`) is in-memory only and resets on restart.
- ESP32 bridge endpoints: frontend posts `POST /activar_maquina` after an approved payment; the ESP32 polls `GET /check_maquina`, which returns the pending load once and then clears it.
- The kiosk frontend is in Spanish. Hidden admin panel: tap the logo 5 times, password `1234`.
