# Meme Coin Investigator — Home Screen version

## Important
For iPhone installation, this must be served from an HTTPS website. Opening `index.html` as a local file or inside the ChatGPT preview will not install the full Progressive Web App.

## Publish free with GitHub Pages
1. Download and unzip this package.
2. Sign in to GitHub and create a new **public** repository, for example `meme-coin-investigator`.
3. Upload the files inside this folder (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) to the repository root.
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select **main** and **/(root)**, then Save.
6. Wait for GitHub Pages to publish. Open the HTTPS website address it gives you in Safari on your iPhone.
7. In Safari tap **Share** → **Add to Home Screen** → turn on **Open as Web App** if shown → **Add**.

## Scanner notes
- Live market data uses the public DexScreener API.
- Token supply, mint metadata, and largest token accounts use Solana mainnet public RPC.
- Public endpoints can rate-limit or fail; the page displays request errors.
- Largest token accounts are not the same as a complete unique-holder distribution.
- This is a research aid, not financial advice. It does not connect a wallet or execute trades.
