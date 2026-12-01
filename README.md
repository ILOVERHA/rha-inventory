# RHA Rental Inventory

Rental inventory and checkout tracker for the Residence Halls Association (RHA) at Michigan State University.

## Pages

- **Public availability page** (`public.html`): browse RHA's equipment and games, see label numbers and what's available, and build a cart of label numbers to paste into the rental request form.
- **Team site** (`index.html`): for RHA officers only. Log rentals and returns, manage inventory and supplies, and track overdue items. Requires a team code.
Team site (officers, needs the team code): https://iloverha.github.io/rha-inventory/
Public page (renters, with the cart): https://iloverha.github.io/rha-inventory/public.html

## How it works

The site is static and hosted on GitHub Pages. Data is stored in a Google Sheet through a Google Apps Script web app. The public page only reads item names, label numbers, and availability. It never shows renter information.

## Renting equipment

Request a rental through the RHA Rentals form on Involve@State. Pickup is confirmed by email at RHA.Media@msu.edu.

## For officers

- The web app URL is set in `config.js`.
- After editing the Apps Script, deploy a new version for changes to take
