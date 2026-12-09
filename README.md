# Fawndy USA — test page

Single-page test build of the US version of FashionFinder: upload a photo → AI finds up to 3 clothing items → each item links to search results on **Amazon, Walmart and SHEIN**.

- 5 free searches for guests (counter stored in the browser)
- "Sign up & get more searches" button and paywall window are placeholders ("Coming soon")

Note: in this page the photo is recognised through Claude's artifact runtime (`claude.use("sample")`), so recognition works only when the page is opened as a claude.ai artifact. Hosted anywhere else (e.g. GitHub Pages) the UI loads but the search button stays disabled. The full app with its own Gemini backend, sign-in and limits lives in `fashion-finder-usa`.
