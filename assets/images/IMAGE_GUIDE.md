# Dr. Mustafa Cosmetic Dental Center (`clinic-master`) — Image Asset Guide

Place your real clinic photography downloaded from **[Dr. Mustafa Cosmetic Dental Center (Facebook)](https://www.facebook.com/DrMustafaCdc/)** into this `assets/images/` directory using the **exact filenames** listed below before deploying.

Until local photos are placed here, `index.html` automatically falls back to curated, high-resolution Unsplash cosmetic dentistry & clinical dental suite photography (and a bespoke `MA` clinical navy & cobalt blue serif SVG monogram for the clinic logo) so the site renders 100% finished immediately.

## Required Filenames & Recommended Dimensions

| Filename | Where It Appears | Recommended Aspect / Resolution | Notes |
| --- | --- | --- | --- |
| `logo.png` | Sticky header & footer brand mark | Square `1:1` transparent PNG, min `400×400px` | Automatically falls back to the bespoke `MA` (`#0F2942` / `#2563EB`) serif monogram SVG badge if not yet placed. |
| `doctor-portrait.jpg` | Editorial Hero showcase card | Portrait `4:5` or `3:4`, min `1200×1500px` | High-resolution portrait of Dr. Mustafa Abdelrazeq or signature clinic hero photo from `@DrMustafaCdc`. |
| `clinic-interior.jpg` | About & Clinic Standards section | Landscape `4:3` or `16:10`, min `1400×1050px` | Clean, bright interior shot showcasing the Sweifieh dental suite, digital smile studio, and sterilization standards. |

## Optimization & Deployment Checklist

1. **Compress before uploading:** Export `.jpg` files as progressive JPEG (or WebP referenced in `CLINIC_CONFIG.images`) under **350 KB** for fast mobile 4G loading.
2. **Keep filenames exact:** Match lowercase filenames (`logo.png`, `doctor-portrait.jpg`, `clinic-interior.jpg`) because Netlify and Cloudflare Pages run on case-sensitive Linux servers.
3. **Instant zero-build deployment:** Drag and drop the `dr-mustafa-dental/` folder directly into **Netlify Drop** (`app.netlify.com/drop`) or connect it to **Cloudflare Pages** with no build command and output directory set to `/`.

## Cloning `clinic-master` for Another Clinic (60-Second Workflow)

1. Duplicate this folder.
2. In `index.html`, update the `:root` brand color variables (`--brand-bg`, `--brand-surface`, `--brand-primary`, `--brand-secondary`, `--brand-accent`, `--brand-border`).
3. Edit the single `CLINIC_CONFIG` JavaScript object at the top of `<script>` (clinic names, doctor credentials, WhatsApp/phone numbers, Google Maps URL, working hours, services, reviews, and FAQs).
4. Replace the three files in `assets/images/` (`logo.png`, `doctor-portrait.jpg`, `clinic-interior.jpg`).
