# TableOS — hotel menu + table QR ordering

Live: https://syedabba.github.io/tableos/

Demo hotel: code `YNGQSH` · owner PIN `123456` · staff `Ravi` / `123456`
Guest page: https://syedabba.github.io/tableos/#/m?h=yngqsh&t=5

## What it is
One static PWA that serves three roles:
- **Guest** (`#/m?h=CODE&t=TABLE`): menu for one hotel, only items switched on, daily offer banner, cart, place order. No install, no login.
- **Owner** (`#/o`): create a hotel (generates the code), live orders with Preparing/Served, menu with on/off switches, daily offer, team (staff name + PIN), printable per-table QR sheet and poster.
- **Staff** (`#/w`): hotel code + name + PIN, live orders, status buttons.

## Backend
Firebase project `hotel-menu-syed` (Spark, free), Firestore in asia-south1, Email/Password auth.
- `hotels/{code}` — name, ownerUid, tables, offer
- `hotels/{code}/menu/{item}` — name, price, category, available
- `hotels/{code}/orders/{id}` — table, items, total, status
- `hotels/{code}/staff/{uid}` — name

Rules (`firestore.rules`): guests may read one hotel's menu and create an order; orders are readable only by that hotel's owner or its own staff; menu writable only by the owner; hotels cannot be listed. Verified: unauthenticated order read returns 403, menu read returns 200.

Auth accounts are synthetic emails derived from the code (`o.<code>@hotelmenu.app`, `s.<code>.<name>@hotelmenu.app`) with the PIN as the password, so no email is ever collected.

## Deploy
The site is the repo root of `SYEDABBA/tableos` (branch `main`, GitHub Pages).
`git push` to main, Pages rebuilds in ~20s. A token for that repo is kept at
`/workspace/hotelmenu/.gh-token` in the sandbox (do not commit it).

## Known gaps
- Phone notification: in-page sound/vibration/notification on new order (permission is asked on the first order). No push when the app is closed. An optional ntfy topic `tableos-<code>` receives each order; installing the ntfy app and subscribing to that topic is the current closed-app workaround.
- No APK. The site is installable (manifest + service worker); PWABuilder built a package but the artifact cannot be pulled out of the remote browser.
- No item photos.
- API key in index.html is a public Firebase web key; restrict it to `syedabba.github.io` in Google Cloud.
