# Proxy Checker Suite

An educational browser interface for pasting, uploading, or fetching a list of HTTP proxy addresses and displaying check-style results.

![Quick start: clone or download the project, run a local server, open it in a browser, and pull updates](docs/images/quick-start.svg)

## Important limitation

This page does **not** route requests through the proxy addresses entered. It calls the AllOrigins CORS service and sends each entered address in an `X-Proxy-URL` header; that header does not configure browser or AllOrigins network routing. Displayed latency, IP, location, anonymity, and Google checks may therefore describe the CORS service rather than the submitted proxy.

Treat this as a UI and learning demo, not evidence that a proxy works or protects an identity. Real proxy validation requires a trusted backend configured to route traffic through proxies the operator is authorized to test.

## External requests and privacy

- Tailwind CSS, Lucide icons, and Google Fonts load from public CDNs.
- The optional **Scrape** control requests a public list from ProxyScrape.
- Checks call AllOrigins with URLs for ipify, httpbin, and Google. The submitted proxy address is sent to AllOrigins in a request header.
- The reported IP is looked up through ip-api.com.

These services receive request and network metadata and may log it. Do not enter credentials, sensitive endpoints, or proxies without authorization. Public proxy lists are untrusted. Keep test volume modest and follow service terms. Saved results use this browser's local storage; the app has no backend.

## Clone, run, and update

This is a static browser demo: no package installation or build step is required. Install Git and Python 3 to clone and serve it locally.

On Windows, open PowerShell or the VS Code integrated terminal:

```powershell
git clone https://github.com/RugerDiv/proxy-checker.git
cd proxy-checker
py -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. In VS Code, use **File > Open Folder** to open `proxy-checker`, then **Terminal > New Terminal** to run the command. If `py` is not recognized, use `python -m http.server 8000`. Stop the server with `Ctrl+C`.

On Android with Termux, run:

```sh
pkg update
pkg install git python
git clone https://github.com/RugerDiv/proxy-checker.git
cd proxy-checker
python -m http.server 8000
```

Open <http://127.0.0.1:8000> in the phone's browser. Stop the server with `Ctrl+C`.

To update a clone, run `git pull origin main` from inside `proxy-checker`. A ZIP download is not a Git clone; download and extract the latest ZIP to update it.

## Prompts

See the project-specific [maintenance prompt](./PROMPT.md) and the [Prompt Collections index](https://github.com/RugerDiv/prompt-collections).

## License

Original code and prompt text are MIT-licensed. Third-party dependencies and services retain their own licenses and terms.
