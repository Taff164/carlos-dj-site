# DJ Carlos Website

This is a static three-page DJ website for DJ Carlos, built with HTML, CSS, and vanilla JavaScript.

## Pages

- `index.html` - Homepage with hero section, upcoming gigs, and neon branding.
- `mixes.html` - Mixes page featuring a custom audio player, visualizer, and track list.
- `booking.html` - Booking request page with form submission and confirmation modal.

## Features

- Neon-inspired dark theme with pink/purple accents
- Responsive layout optimized for mobile and desktop
- Scroll-triggered fade-up animations using Intersection Observer
- Page loader overlay with animated logo and progress bar
- Custom audio player with waveform visualizer and mini player
- Booking form with `type="email"`, native date picker, and submission UX
- Footer with social links, contact email, and copyright notice

## GitHub

Repository: https://github.com/Taff164/carlos-dj-site

## Local Usage

1. Open the `Dj Booking` folder in your browser.
2. Open `index.html`, `mixes.html`, or `booking.html` directly.
3. For local audio playback, make sure the MP3 files are present in the project folder.

## Live Preview

- Use a simple static server if you want a local preview with browser history enabled.
- Example: `npx serve .` from the `Dj Booking` folder, then open the displayed local URL.
- Or install a live server extension in VS Code and open `index.html` from the workspace.

## Screenshots

> Replace the following placeholder image path with your own screenshot if desired.

![DJ Carlos Homepage](./screenshot-homepage.png)

## Notes

- The form submits using Formspree. Update the `action` URL in `booking.html` if you need a different endpoint.
- Replace placeholder social links in the footer with real profile URLs as needed.
