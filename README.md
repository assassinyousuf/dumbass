# 💌 Pookie Proposal Project

A small, playful static site to ask your “pookie” out. It’s built with plain HTML/CSS and includes a playful interactive button and a contact form that can be wired to EmailJS for simple email delivery.

This README explains how to view the site locally, lists important files, and documents the recent mobile-friendly improvements.

## Quick overview
- Static HTML/CSS site: no build step required.
- Entry page: `index.html` (landing with GIF and the two buttons).
- Secondary page: `yes.html` (form page — currently uses EmailJS placeholders).

## Files of interest
- `index.html` — landing page with the moving “No” button and the “Yes” button that navigates to `yes.html`.
- `yes.html` — contains the contact form and the emailjs integration script (placeholders for keys/IDs).
- `styles.css` — styles for `index.html` (now includes responsive rules).
- `yes_style.css` — styles for `yes.html` (now includes responsive rules).

## Mobile / Responsive changes applied
I updated the site to be mobile-friendly. Key changes:

- Added `<meta name="viewport" content="width=device-width, initial-scale=1">` and `<meta charset="utf-8">` to both HTML files so mobile browsers render at the device width.
- Made images fluid (`img { max-width: 100%; height: auto; }`) so GIFs don't overflow the viewport.
- Added media queries (max-width: 600px) to:
   - Stack the buttons vertically and make them wider for easier tapping.
   - Scale down header text on small screens.
   - Limit GIF max-height so content doesn't get pushed off-screen.
- Updated form styles so inputs and submit button expand to full width on narrow screens and have larger touch targets.

If you want the moving/escaping “No” button disabled on touch devices (recommended for better UX on phones), you can wrap its logic with a touch-detection guard in `index.html`:

```html
// only run move logic on non-touch devices
if (!('ontouchstart' in window)) {
   // add mouseover handler that moves the button
}
```

## EmailJS (optional)
The form/scripts currently include placeholders. To enable email sending with EmailJS:

1. Create an EmailJS account and get a Public Key, Service ID, and Template ID.
2. In `yes.html`, replace the `emailjs.init("")` argument with your public key.
3. Update the `sendForm` call (or the action) to include your Service ID and Template ID.

Remember to never commit private API secrets to a public repo.

## How to view locally
The site is static so the quickest way is to open `index.html` in your browser. For a slightly more realistic environment (useful for fetches or consistent behavior), run a local static server.

In PowerShell / Terminal (requires Python installed):

```powershell
# from the project root
python -m http.server 8000
# or, if your system uses `py` launcher
py -m http.server 8000

# then open http://localhost:8000 in your browser
```

Or just double-click `index.html` to open it in your browser.

## Testing mobile
- Use your browser DevTools (Ctrl+Shift+I) → Toggle device toolbar to simulate phones. Check the stacked buttons, form width, and GIF sizing.
- Test on an actual phone by copying the project to a live host (GitHub Pages, Render, or local network server) if you want to try touch interactions.

## Next suggested improvements
- Disable the moving “No” button on touch devices (see snippet above).
- Replace EmailJS placeholders with your real values to enable form submissions.
- Add a small container max-width to center content on large screens for a more polished look.

## Contributing
PRs and issues are welcome. Keep changes small and focused (styling, accessibility, or small UX improvements are great).

---
_Enjoy — and may your Pookie say “Yes!”_ �

