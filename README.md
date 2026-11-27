# Grimoire Trading Co. website

A plain HTML + CSS site with no build step and no JavaScript.

```
index.html      Home: welcome, new products, buying service, about, contact
products.html   New Arrivals page
sell.html       Sell Your Cards (buying service) page
css/styles.css  All styling. Colors are at the top under :root
images/         Logo goes here. Add product photos here too
```

## Links used on the site

These appear in all three `.html` files. To change one, find-and-replace it across those files.

| What | Current value |
| --- | --- |
| Email | `jason@grimoiretrading.com` |
| TCGPlayer store | `https://grimoiretrading.tcgplayerpro.com/` |
| Instagram | `https://www.instagram.com/grimoiretradingco` |
| Facebook | `https://www.facebook.com/profile.php?id=61593539513476` |
| Discord | `https://discord.gg/gqsPPhMFy4` |

## Logo

The site uses `images/logo.png` (header badge), `images/favicon.png` (browser tab) and `images/apple-touch-icon.png` (phone home screen).
They were trimmed and resized from the original `Jason'sLogo.png`, which stays on your computer and is not published.

## Adding product photos

Each product has a placeholder like this:

```html
<div class="product-img mtg" role="img" aria-label="Product photo coming soon">
  <svg ...></svg>
</div>
```

Replace the whole `<div>...</div>` with:

```html
<img class="product-img" src="images/your-photo.jpg" alt="Short description of the product">
```

Photos are cropped to a 4:3 box automatically. Update the product name and the line under it, and point "View on TCGPlayer" at that product's TCGPlayer page.

## Publishing

Upload the whole folder as-is to any static host, for example Netlify (drag and drop the folder), Cloudflare Pages, or GitHub Pages.

To preview locally, open `index.html` in a browser, or run:

```bash
python3 -m http.server 8765
```

## After changing styles.css

Bump the number in `css/styles.css?v=2` (to `v=3`, and so on) in all three HTML files.
GitHub Pages lets browsers reuse the old stylesheet for 10 minutes, and the new number makes them fetch the update right away.
