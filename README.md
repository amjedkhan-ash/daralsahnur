# Dar Al Sahnur

Static shop for GitHub Pages. Orders are sent to your WhatsApp (Cash on Delivery).

## Files
- `index.html` the website (no need to edit)
- `products.js` your products, prices, stock and WhatsApp number
- `images/` your product photos

## Add photos
1. In GitHub: Add file > Upload files, drop photos into the `images` folder (create it by typing `images/` in the file name).
2. In `products.js` set `img:"images/your-photo.jpg"` for that product. Square photos look best. Keep each under 500 KB.

## Change prices
Edit `price` (normal) and `sale` (discount price, 0 = none) in `products.js`, then Commit changes. Set `stock:0` for sold out.

## WhatsApp number
Change `WHATSAPP` at the top of `products.js` (country code, digits only).

## Admin panel (admin.html)
Open `https://<your-github-username>.github.io/<repo>/admin.html`, paste your GitHub token, and manage products, photos, prices, stock, offers and the WhatsApp number. Changes are saved to the repo and go live in 1-2 minutes.
Token: GitHub > Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate. Select only this repository, set Contents to Read and write. Never share the token.
