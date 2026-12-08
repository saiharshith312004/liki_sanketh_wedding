# Likitha & Sanketh — Wedding invitation

A standalone, mobile-friendly animated wedding invitation website using original generated watercolor cartoons and the user-supplied swing reference image.

## Run locally

Open `index.html` in your browser, or open this folder in VS Code and choose **Open with Live Server**.

## Deploy to Vercel

Upload the folder as a static website, or push the folder to a GitHub repository and import it in Vercel. No build command or framework is required. The entry point is `index.html`.

## Details

- Wedding: Sunday, February 21, 2027
- Muhurtham: 9:31–11:18 AM IST
- Lunch: from 12:30 PM IST
- Venue: Pavani Gardens, Nellore, Andhra Pradesh
- Countdown targets 9:31 AM IST

## Customization

- Edit the wording and timing in `index.html`.
- Replace images in `assets/` with the same filenames to preserve layout.
- Change CSS colors in the `:root` block at the top of `index.html`.
- Google Maps currently opens a search for the venue; verify the precise venue listing before sending invitations.
- The optional music button plays simple synthesized chimes, not a copyrighted song.
- WhatsApp sharing will include the live website link after deployment; when opened as a local file, the link is not available.

## Images

`couple.png`, `ceremony.png`, and `lunch.png` are generated cartoon illustrations from this conversation. `swing-reference.png` is the reference illustration provided by the user; check its usage rights before public distribution if it is from a third-party source.

## Accessibility

The invitation opens with a button. Animations respect `prefers-reduced-motion`, and controls have accessible labels.
