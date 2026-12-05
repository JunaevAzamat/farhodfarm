# dorimed.uz/docs

"DILMUROD AZAMAT IQBOLI" XK dorixonasi (DORIMED) rasmiy hujjatlari sahifasi (GitHub Pages, statik HTML).

- `docs/index.html` — sahifa (ko‘rish, yuklab olish, ulashish)
- `docs/files/` — PDF hujjatlar
- `docs/img/` — sahifa rasmlari (PDF'dan `pdftoppm` bilan olingan)

## Hujjatni yangilash

1. `docs/files/` ichidagi PDF'ni xuddi shu nom bilan almashtiring.
2. Rasmlarni qayta yarating:
   ```sh
   cd docs
   pdftoppm -jpeg -jpegopt quality=80 -scale-to-x 1400 -scale-to-y -1 files/litsenziya.pdf img/litsenziya
   magick img/litsenziya-1.jpg -resize 480x -quality 78 img/thumb-litsenziya-1.jpg
   ```
3. Bet soni o‘zgarsa, `docs/index.html` ichida `data-pages` va "N bet" yozuvini yangilang.

## Domen

Asosiy domen: `dorimed.uz` (ahost.uz, NS rdns1-3.ahost.uz). Eski `farhodfarm.uz` alohida
`farhodfarm-redirect` repo orqali `dorimed.uz` ga yo‘naltiriladi.
