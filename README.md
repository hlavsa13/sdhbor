# SDH Bor u Sedlčan – web sdhbor.cz

Statické HTML stránky bez buildu. Veřejná adresa: https://sdhbor.cz/

## Nahrávání

Push do větve `main` spustí GitHub Actions „Nahrání na Wedos“ (`.github/workflows/deploy.yml`),
které přes SFTP nahraje změněné soubory na VEDOS.hosting a ověří novou verzi na
https://www.sdhbor.cz/version.json. Změny se dělají vždy v GitHubu, ne ručně na serveru.

- `index.html` a `clenove.html` workflow kontroluje na serveru, proto je nepřejmenovávat.
- Nahrazenou fotku uložit pod novým názvem, u CSS a JS zvýšit číslo v `?v=`
  (prohlížeče a ochrana VEDOS si soubory pamatují až 30 dní).
- `.github` a `README.md` se na server nenahrávají.

## Struktura

- `index.html`, `historie.html`, `clenove.html`, `souteze.html`, `akce.html`, `kronika.html`, `jednaci-kniha.html`, `404.html`
- stránky jednotlivých akcí a soutěží (`<název>-<rok>.html`), fotky v `images/<název>-<rok>/`
- `css/`, `js/`, `images/logo/`, `sitemap.xml`, `robots.txt`

## Nová akce nebo soutěž

Stránka podle existující, záznam v `akce.html` (pole `all`) nebo `souteze.html` (`allResults`),
případně karta v Novinkách na úvodu (miniatura 800 px široká jako `<n>-card.jpg`) a adresa v `sitemap.xml`. Fotky zmenšit pod 300 kB (max. 1280 px).
