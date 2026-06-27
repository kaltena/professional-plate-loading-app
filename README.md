# Professional Plate Loading App

A single-file, offline plate loading calculator for powerlifting, strongman, garage gyms, coaches, loaders, and meet directors.

## Usage

Open `plate-loading-app.html` in any modern browser. The app runs entirely offline and stores equipment, inventories, favorites, history, sessions, and preferences in the browser's Local Storage.

No frameworks, CDNs, APIs, build tools, or internet connection are required.

## Key Features

- Mobile-first dark gym interface with large touch-friendly controls
- Standard barbell, women's bar, power bar, deadlift bar, squat bar, SSB, buffalo bar, axle, trap bar, farmers handles, yoke, deadlift frame, Husafell frame, silver dollar deadlift, log press, circus dumbbell, and custom implements
- Multi-post loading for yokes, deadlift frames, silver dollar deadlifts, and other strongman equipment
- Unlimited custom equipment with empty weight, unit, sleeve length, sleeve diameter, notes, favorite toggle, and color
- Unlimited plate inventories for competition, training, strongman, garage gym, and meet setups
- Pound, kilogram, change, fractional, wagon wheel, steel, rubber, calibrated, bumper, metal, and homemade plate support
- Smart loading modes including fastest load, fewest plates, closest weight, competition style, symmetric, training style, largest plates first, minimize plate changes, wagon wheels first, and preserve change plates
- Visual side-view plate stack with scaled plate diameters and sleeve utilization
- Plate change mode that shows exactly what to remove and add between attempts
- Meet loader mode with large display, confirmation, flash screen, and voice announcement
- Session tracking with exercise, weight, sets, reps, notes, and timers
- Favorites and recent load history for one-tap reloads
- Side-by-side implement comparison
- Sleeve capacity and overflow warnings
- Local statistics for loaded weights, implement usage, and session trends
- Import/export backup as JSON, including browser download and upload of backup files
- Printable loading sheets
- Keyboard shortcuts and accessibility-friendly controls

## Data Storage

All data is stored locally in the browser using Local Storage under the app's storage key. Use the Backup tab to export a downloadable JSON backup file, paste JSON, or upload a JSON backup file for import.

## Files

- `plate-loading-app.html` - complete offline application
- `README.md` - usage and feature overview

## Deployment

Because the application is a standalone HTML file, it can be hosted on GitHub Pages, copied to a phone or tablet, emailed to meet staff, or placed inside any static web app package.
