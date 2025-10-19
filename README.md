# Currency Converter

A small web app that converts amounts between currencies. It demonstrates using a public API (or mock) to fetch exchange rates and a small UI to perform conversions.

Contents

- `index.html` — user interface
- `style.css` — page styles
- `script.js`, `codes.js` — application logic (API requests and conversion)
- `info.txt` — notes or API keys (if any)

How to run

1. If the app uses a real currency API, you may need an API key. Check `info.txt` for notes.
2. Open `index.html` in a browser. If CORS blocks requests from a local file, run a simple local server (see below).

Quick local server (Python)

- Run in the project folder: `python -m http.server 8000` and open `http://localhost:8000`.

Notes

- This project is useful for learning fetch/XHR and handling remote JSON APIs.
