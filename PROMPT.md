# Proxy Checker maintenance prompt

Maintain this educational, browser-only proxy-checking interface.

- Never claim that entered proxies are actually used as the network route: the page sends requests through AllOrigins and its `X-Proxy-URL` header does not configure proxy routing.
- Keep that limitation prominent in the UI and documentation unless a trusted, authorized proxy-routing backend is implemented and verified.
- Use only proxies and endpoints the operator owns or is explicitly authorized to test. Do not add arbitrary-target scanning or high-volume traffic.
- Document every external request, the data it receives, and any local storage.
- Do not collect credentials or add embedded secrets.
- Verify changed UI behavior locally and describe checks and remaining limitations.
