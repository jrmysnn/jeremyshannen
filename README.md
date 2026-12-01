# Jeremy & Shannen Wedding Invitation

A responsive, static wedding invitation website hosted on GitHub Pages at https://jeremyandshannen.online. No build step is required: edit the files and push.

## Event details on the page

- **Date:** Sunday, December 20, 2026
- **Schedule:** 3:00 PM garden ceremony · 5:30 PM grazing · 6:00 PM reception
- **Venue:** Angel Gabriel's Garden, Sta. Maria, Bulacan ([Maps](https://maps.app.goo.gl/J6DLzpmKj7XB2bGL6) · [Facebook](https://www.facebook.com/AngelGabrielGarden))
- **Dress code:** semi-formal or formal, in the wedding palette

If any of these change, update every place they appear:

- `index.html`: hero, "Our day", venue schedule, final note
- `script.js`: the `ceremony` date drives the countdown and the walking couple
- `calendar.ics`: `DTSTART`/`DTEND` are in UTC (PHT minus 8 hours); bump `SEQUENCE` when you change it

## Files

- `assets/`: photos, monogram, walker sprite sheets, and `venue-map-qr.png` (QR code for the Google Maps link)
- `qr-gcash.jpg`, `qr-metro.jpg`: QR codes for monetary gifts
- `calendar.ics`: the "Save the date" calendar invite

The page has `noindex` so search engines don't list it (it includes the guest list). Remove that meta tag if you want it searchable.

After changing CSS or JS, bump the `?v=` value on the `styles.css` and `script.js` links in `index.html` so guests' browsers load the new version.
