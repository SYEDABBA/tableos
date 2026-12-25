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

## Android app
`TableOS.apk` in this repo (download: https://syedabba.github.io/tableos/TableOS.apk).
Package `app.tableos`, a WebView wrapper that loads the site full screen and runs a
foreground service that polls `hotels/{code}/alerts` every 15s and posts a phone
notification ("New order · Table 7 · 25") with sound and vibration, screen off or app closed.
After the owner or staff logs in, the page calls `TableOS.setHotelCode(code)` through the
JS bridge and the watcher starts.

Built by hand with aapt2/d8/apksigner against build-tools 34 and platform-35 android.jar:
- toolchain lives in /workspace/android (build-tools, platform, Corretto JDK 17)
- sources in /workspace/apk (AndroidManifest.xml, res/, src/app/tableos/*.java)
- signing key: /workspace/hotelmenu/keys/tableos-release.jks, alias `tableos`
- the keystore password is in the vault as "TableOS Android signing keystore"
- bump versionCode in AndroidManifest.xml for every build that must install over the last one

## Features
Guest: hotel logo + accent colour + name, offer banner, categories, item photos, cart, order,
live status (NEW / PREPARING / SERVED / CANCELLED) on the same screen.
Owner: live orders with a sales summary (today, 7 and 30 days, top items, excludes cancelled),
menu with add / on-off / delete / photo, daily offer, team (staff name + PIN), brand
(name, logo, accent), QR table sheet + poster, one-step hotel creation.
Staff: live orders, status buttons, no cancel (enforced in the security rules).

Photos are resized in the browser to 420px JPEG (~40-60 KB) and stored in the item doc;
Firebase Storage needs the paid plan, this does not.

## Demo data
Hotel Sai Sagar (code YNGQSH, owner PIN 123456) carries a demo menu: Idli Vada 60,
Masala Dosa 80, Filter Coffee 25, Masala Chai 30, Veg Biryani 180, Paneer Butter Masala 220,
with photos on four of them, and a running offer. The food photos are freely licensed
Wikimedia images used only to show the layout; a real hotel uploads its own.

## Known gaps
- The orders list shows the last 60; there is no day-by-day history.
- The APK has not been run on a physical phone yet. Everything below it is verified:
  the alert doc is written on every order and the exact REST call the app makes returns it.
- No item photos.
- API key in index.html is a public Firebase web key; restrict it to `syedabba.github.io` in Google Cloud.

## Auth and rules (December 2026)

- Owner: signs up with hotel name + email + password on one screen and lands on the QR tab with the hotel code. Login is email + password; the app finds the hotel with `where('ownerUid','==',uid)`.
- Existing demo hotel: `o.yngqsh@hotelmenu.app` / `123456` (a code+PIN fallback link still exists under the login form).
- Staff: hotel code + name + PIN, unchanged.
- `firestore.rules` in this repo is the source of truth and now includes the `/alerts` block. Publish it as-is; an older copy without `/alerts` breaks the phone app's new-order watch.
- Hotel functions are declared inside `match /hotels/{hid}` so `hid` is in scope; a top-level function using `$(hid)` does not resolve and silently denies every owner and staff read.
