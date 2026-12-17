<div align="center">

# Proxy Checker Suite

**Browser proxy-list workbench styled in Black Hole Liquid Glass for testing async concurrency UIs, CSV/TXT imports, sorting, and exports.**

[![Static App](https://img.shields.io/badge/Frontend-HTML5_%2B_ES6-ff453a?style=for-the-badge&labelColor=09070a)](#important-network-note)
[![UI](https://img.shields.io/badge/Style-Black_Hole_Liquid_Glass-f5f5f7?style=for-the-badge&labelColor=09070a)](#features)
[![License](https://img.shields.io/badge/License-MIT-34d399?style=for-the-badge&labelColor=09070a)](./LICENSE)

<br>

<img src="./docs/images/preview.png" alt="Proxy Checker Suite dashboard in Black Hole Liquid Glass UI" width="100%">

</div>

---

## Important Network Note

Browsers cannot open raw TCP sockets or arbitrarily route `fetch()` traffic through third-party HTTP proxy servers. This static app submits URLs through the **AllOrigins** CORS relay with an `X-Proxy-URL` header, which **does not** route AllOrigins requests through the entered proxy. Treat latency, IP (`ipify`), location (`ip-api.com`), and anonymity badges as an **educational async UI demonstration**, not proof that a proxy actually works. Real proxy verification requires a server-side backend.

## Features

- **Drag-and-Drop & Public Scrape**: Load `.txt`/`.json` proxy files or fetch sample lists directly into the editor.
- **Configurable Concurrency & Timeouts**: Adjust simultaneous worker count and millisecond timeout per request.
- **Sortable Results Table & Export**: Live stat cards (`Checked`, `Working`, `Failed`, `Success Rate`), column sorting, clipboard copy, and file export.

## Run Locally

```powershell
git clone https://github.com/RugerDiv/proxy-checker.git
cd proxy-checker
py -m http.server 8000
```

Open `http://localhost:8000` in your browser.

Licensed under [MIT](./LICENSE).
