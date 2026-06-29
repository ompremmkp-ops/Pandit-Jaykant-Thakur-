# Pandit Jaykant Thakur — Website

A single-page website for Vedic ritual and astrology consultation services, built to support both in-person and online (video) bookings for local and overseas clients.

## Features
- Bilingual — toggle between Hindi (default) and English
- Booking via WhatsApp and direct call (no separate booking system needed)
- Services overview: pujas, samskaras, astrology readings, muhurat consultations
- Mobile-responsive, single HTML file (no build step, no dependencies)

## Files
- `index.html` — the entire website (HTML, CSS, and JavaScript in one file)

## How to edit
Open `index.html` in any text editor. Look for:
- **Phone/WhatsApp number** — search for `910000000000` and replace every instance with the real number (country code + number, no spaces or symbols)
- **Bio and credentials** — in the "Background & experience" section
- **Testimonials** — near the bottom, in the "From families" section
- **Translations** — all Hindi and English text lives in the `translations` object near the bottom of the file, inside the `<script>` tag

## Deployment
This repo is connected to Netlify for automatic deployment. Any change pushed to the `main` branch will automatically redeploy the live site within a minute or two.

To deploy manually instead: drag `index.html` directly onto [app.netlify.com/drop](https://app.netlify.com/drop).

## License
Private project — all content and rights belong to the site owner.
