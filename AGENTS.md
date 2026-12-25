# ChamberTech site

chambertech.net: one static page. One person sells two remote PC-tuning services and links to two free tools. Checkout is Shopify (Starter plan, store `be6008.myshopify.com`).

## Rules
- Plain HTML and one CSS file (`assets/ct.css`, tokens at the top, same colors as Chamber Game Optimizer). No JavaScript, no build step for the page.
- One primary (violet, glowing) button per screen. Carbon texture and glow live only in `.hero`.
- Red means before or error. Green means after. Never decoration.
- No taglines, helper text or secondary labels. If a screen needs one to make sense, fix the layout.
- Copy is first person ("I"). The owner is "Chamber" in public copy. Every performance number comes from a real session.
- Prices are typed in `index.html`. When a price changes in Shopify, change it here too.

## Map
- `index.html`: the whole site. `404.html`: not found.
- Booking: each service card is a GET form to `https://be6008.myshopify.com/cart/<variant id>:1`. Shopify opens checkout with the service in the cart; `attributes[...]` fields (the remote-access consent) land in the order's notes. Variant IDs: Overclock & Optimization `41053300850893`, Secure Boot / TPM `48362963730637`.
- Policies live in Shopify and are linked from the footer.
- `bench.json` + `tools/bench.mjs`: the hero benchmark. Edit `bench.json`, then run the tool; it rewrites the chart between the `<!-- bench -->` markers.
- `shopify-theme/`: the same design as a Shopify Online Store 2.0 theme, for when the store moves to a plan that allows custom themes. Its `assets/ct.css` is a copy; sync it from `assets/ct.css` before uploading.

## Commands
- Update the chart: `node tools/bench.mjs`
- Test the chart: `node tools/bench.test.mjs`
- Preview: `python3 -m http.server 8767` and open http://127.0.0.1:8767
- Never push, deploy or change DNS without the owner's go-ahead.

## Font
`assets/InterVariable.woff2` is Inter cut to Latin (Google's `latin` range), with both axes kept. The theme carries an identical copy. Characters outside the range (Polish, Cyrillic) fall back to Segoe UI or the system font. Keep `preserveNameIds`: the font's own name records are the only copy of its OFL licence here. Do not limit the axes: that changes how the text looks.

To rebuild from the full font in git history, with other characters if needed, run this in Bash from the repo root:

```sh
T=$(mktemp -d) && npm i --prefix "$T" subset-font@2.10.0 && git show db7efe4:assets/InterVariable.woff2 > "$T/full.woff2" && NODE_PATH="$T/node_modules" node -e '
const fs = require("fs"), subset = require("subset-font");
const range = "20-7E A0-FF 131 152-153 2BB-2BC 2C6 2DA 2DC 304 308 329 2000-206F 20AC 2122 2190-2193 2212 2215 FEFF FFFD";
let text = "";
for (const r of range.split(" ")) { const [a, b = a] = r.split("-").map(x => parseInt(x, 16)); for (let c = a; c <= b; c++) text += String.fromCodePoint(c); }
subset(fs.readFileSync(process.argv[1]), text, { targetFormat: "woff2", preserveNameIds: [0,1,2,3,4,5,6,7,8,9,11,12,13,14,25] })
  .then(f => ["assets", "shopify-theme/assets"].forEach(d => fs.writeFileSync(d + "/InterVariable.woff2", f)));
' "$T/full.woff2"
```

## Domain
The Shopify store's primary domain must not be chambertech.net once the static site is live there, or Shopify will redirect checkout links to the static site. Set `shop.chambertech.net` as the store's primary domain first, then point chambertech.net at the static host.
