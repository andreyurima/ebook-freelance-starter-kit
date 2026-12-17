# The 30-Day Freelance Starter Kit

Ebook project: manuscript in Markdown, exported to PDF and EPUB, with a static storefront.

## Layout

- `ebook/book.md`: manuscript (source)
- `ebook/cover.svg` → `ebook/cover.png`: cover
- `ebook/ebook.pdf`, `ebook/ebook.epub`: exports
- `ebook/print.css`: stylesheet used for the PDF
- `site/`: static storefront (GitHub Pages publishes this folder from the `gh-pages` branch)

## Rebuild

Requires pandoc (`pip install pypandoc_binary`) and Chrome or Edge for the PDF step.

```powershell
pandoc ebook/book.md -o ebook/ebook.epub --toc --toc-depth=2 --epub-cover-image=ebook/cover.png
pandoc ebook/book.md -s -o ebook/book.html --metadata title="The 30-Day Freelance Starter Kit" --toc --css=print.css --embed-resources
# print ebook/book.html to ebook/ebook.pdf with headless Chrome (--print-to-pdf)
```

Then copy `ebook/cover.png`, `ebook/ebook.pdf` and `ebook/ebook.epub` into `site/`.

## Sales

See `LAUNCH.md` for the live URL, the buy link, and how to set the payment account.
