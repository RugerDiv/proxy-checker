# Proxy Checker Suite

An educational browser interface for pasting, uploading, or fetching a list of HTTP proxy addresses and displaying check-style results.

## Important limitation

This page does **not** route requests through the proxy addresses entered. It calls the AllOrigins CORS service and sends each entered address in an `X-Proxy-URL` header; that header does not configure browser or AllOrigins network routing. Displayed latency, IP, location, anonymity, and Google checks may therefore describe the CORS service rather than the submitted proxy.

Treat this as a UI and learning demo, not evidence that a proxy works or protects an identity. Real proxy validation requires a trusted backend configured to route traffic through proxies the operator is authorized to test.

## External requests and privacy

- Tailwind CSS, Lucide icons, and Google Fonts load from public CDNs.
- The optional **Scrape** control requests a public list from ProxyScrape.
- Checks call AllOrigins with URLs for ipify, httpbin, and Google. The submitted proxy address is sent to AllOrigins in a request header.
- The reported IP is looked up through ip-api.com.

These services receive request and network metadata and may log it. Do not enter credentials, sensitive endpoints, or proxies without authorization. Public proxy lists are untrusted. Keep test volume modest and follow service terms. Saved results use this browser's local storage; the app has no backend.

## Run locally

From the repository root, start Python's built-in static server:

```powershell
python -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. Stop the server with `Ctrl+C`.

## Prompts

See the project-specific [maintenance prompt](./PROMPT.md) and the separate [Ruger's Prompt Library](https://github.com/RugerDiv/ruger-prompt-library).

## License

Original code and prompt text are MIT-licensed. Third-party dependencies and services retain their own licenses and terms.
