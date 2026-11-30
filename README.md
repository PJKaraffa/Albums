# Karaffa Vault LP and CD Collection Manager

A shared family LP collection backed by Supabase. It includes account sign-in, collector attribution and filtering, multiple pressings of the same album, album search and filters, Goldmine-style vinyl/sleeve condition grades, pricing, collection totals, pasted/uploaded album covers, editing, deletion, and CSV export.

The dashboard shows both **Physical copies** and **Unique albums/CDs**. Unique totals use the same normalized Artist + Title grouping as the collection cards and respond to the active search and filters.

The collection grid is responsive: desktop screens show about five cards per row, tablets show about three, and phones show two compact album/CD cards per row.

## Track listing update

Run `supabase-add-track-listing.sql` once in the Supabase SQL Editor, then upload the updated website files. LPs and CDs now include a multiline track listing field that is searchable, shown in physical-copy details, and included in CSV exports.

## Collections larger than 1,000 records

The LP and CD loaders automatically request Supabase data in stable 1,000-row pages until every accessible record has loaded. This removes the standard Supabase API display limit without changing the database or requiring additional SQL.

## Copy-count filter

The LP and CD toolbars include a copy-count dropdown for all albums, multiple copies only, or single copies only. Copy counts use the same normalized Artist + Title grouping as the collection cards and respect the active search, collector, genre, instrument, and condition filters.

The CD Collection is a separate page and Supabase table. Run
`supabase-add-cds.sql` once, then upload `cds.html` and `cds.js` with the other
website files. LPs remain in `albums`; CDs are stored separately in `cds`.

## Purchase location update

Run `supabase-add-purchase-location.sql` once in the Supabase SQL Editor, then upload the updated website files. LPs and CDs now have separate **Purchased from**, **Purchase city**, and **Purchase state** fields. New entries default to **Connecticut**; City and State are searchable, shown in copy details, and included in CSV exports.

## Setup

1. Create a Supabase project.
2. Open **SQL Editor**, paste in `supabase.sql`, and run it once.
3. The supplied `app.js` is already connected to the Karaffa Vault Supabase project.
4. Upload every supplied file to GitHub, replacing the files with the same names. With GitHub Pages, choose **Settings → Pages → Deploy from a branch**.
5. If GitHub is already hosting an older copy, wait for the deployment to finish and then press **Ctrl+F5** to force-refresh the page.

Never put the Supabase `service_role` key in this webpage. The anon key is intended for browser use; the included Row Level Security policies keep every collector's records private.

## Files

- `index.html` — page structure
- `cds.html` — separate CD Collection page
- `cds.js` — CD search, filters, copies, editing, images, totals, and CSV export
- `supabase-add-cds.sql` — separate CD table, indexes, and security policies
- `styles.css` — responsive visual design
- `cover-upload.css` — album-cover upload and preview styling
- `folders.html` — fast Genre and Style folder browser
- `folders.js` — automatic folder and album navigation
- `folders.css` — folder page styling

## Genre and Style upgrade

Run `supabase.sql` again once to add the new `style` column. Existing albums remain intact and appear under **No Style Assigned** until edited. Upload `folders.html`, `folders.js`, and `folders.css` beside `index.html` in the GitHub repository root.
- `app.js` — authentication, catalog, search, filters, CRUD, and CSV export
- `supabase.sql` — database table, indexes, security policies, and timestamp trigger
