# Launch notes

## Live storefront

- Page: https://andreyurima.github.io/ebook-freelance-starter-kit/ (HTTP 200, verified 16/12/2026)
- Files served: `/ebook.pdf`, `/ebook.epub`, `/cover.png`

## Buy button: NOT yet connected to a payment account

The buy button in `site/index.html` points to a placeholder:

    https://gumroad.com/l/REPLACE-WITH-YOUR-PRODUCT

It does not take payment yet. Creating a Gumroad product needs your own Gumroad account, which I cannot create or sign into.

## To go live in about 10 minutes (Gumroad free tier)

1. Sign up at gumroad.com (free).
2. Create a product: "The 30-Day Freelance Starter Kit". Price: set your own, or "pay what you want" with a minimum of 0 for a free test.
3. Upload `ebook/ebook.pdf` and `ebook/ebook.epub` as the product files. Gumroad emails them automatically after checkout.
4. Copy the product link (for example `https://<your-name>.gumroad.com/l/<slug>`).
5. In `site/index.html`, replace the `href` of the "Buy now" link with that URL.
6. Publish the change to `gh-pages`: edit `site/index.html`, commit it on `main`, then run `git subtree split --prefix site -b gh-pages-site` and `git push origin gh-pages-site:gh-pages --force-with-lease`. GitHub Pages rebuilds in about a minute.

Gumroad can be swapped for Ko-fi or Lemon Squeezy: only the `href` changes.

## Files

- `ebook/ebook.pdf` (about 280 KB)
- `ebook/ebook.epub` (about 1.2 MB)
- `ebook/cover.png` (1600×2400)
- `site/` (storefront, mirrored to the `gh-pages` branch)
