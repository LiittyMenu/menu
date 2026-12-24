# Shop menu: how to update

This repo is the shop's live menu website (GitHub Pages, published from `main`):
- Menu: https://liittymenu.github.io/menu/
- Counter tablet QR screen: https://liittymenu.github.io/menu/#counter

The owner is not technical. They will say things like "Blue Razz is out of stock",
"add X for $20" or "change the price of Y". Make the change, publish it, and confirm
in one or two plain sentences. Don't ask them to touch GitHub.

## Where things are

Everything is in `index.html`, in the block marked `EDIT YOUR SHOP HERE`:
- The QR code is permanent (it never changes, so it can be printed). `MINUTES`: how long each scan lasts (currently 5).
  Opening the QR link stores the start time and swaps the address to `#open`, so a refresh keeps the same countdown; only a new scan restarts it.
- `ITEMS`: one line per product: `name`, `category`, `price`, `desc`, `status`, optional `isNew`, `color`.
  - `status`: `"in"` (in stock), `"low"` (only a few left), `"out"` (sold out, shown faded with a "Sold out" badge).
  - Optional `priceLabel` replaces the shown price (e.g. `"$3 · 2 for $5"`, `"$2 each"`).
  - Optional `flavors` list shows flavor chips. To mark one flavor sold out, add its exact name to `soldOut`
    (shown crossed out). Use `status:"out"` only when the whole product is sold out.
    To mark one flavor low, add its exact name to `lowStock` (shows "Few left").
  - Pictures live in `images/` (JPEG, about 560px max side). `photos: { "Flavor": "images/x.jpg" }` gives each
    flavor its own picture (tapping a flavor shows it); `image:"images/x.jpg"` is one picture for the whole item.
    When the owner sends a product photo, crop/resize it with Pillow and save it there.
  - Every item has `brand`; all categories show grouped by brand, one box per type with a picture tile per flavor (same layout everywhere). Vapes `brand` (Geek Bar, Flum, Foger, Al Fakher). Flum types: Float Mello Pro, UT Bar Single Flavor (Clear Tank), UT Bar Dual Flavor (UT Bar Pro). Vapes show grouped by brand, one box per type
    (name + puffs in `desc`, written like "15K puffs"), with a picture tile per flavor.
  - Categories are listed in `CATEGORY_ORDER` (button order). True Wraps 2 Pack and 5 Pack are separate categories. A category with no items shows "Coming soon".
    "Grabba Leaf" category has 3 items: Grabba Leaf ($3), Grabba Leaf Green Pack ($8), Grabba Fronto Leaf ($8). Show Cigarillos were removed.
  - Don't list psilocybin/"magic mushroom" products. The owner was told this.
  - Categories come from the items, in the order they first appear. A new category name creates a new filter button.
- Keep `MENU_URL` as is. It works out the site address by itself.
- Changing `SECRET` replaces the QR code and stops the old one working (only if the owner asks).

## Publishing

1. Edit `index.html`.
2. Commit with `git config user.name Claude` and `git config user.email noreply@anthropic.com`.
3. Push straight to `main`. The site updates in about 1 to 2 minutes.

The owner should not see any Claude sign-in. The site must stay a single self-contained `index.html`.
