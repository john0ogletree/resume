# Resume

My resume at [resume.jao.life](https://resume.jao.life).

## What this is

Three files: `index.html`, `sw.js` and `manifest.webmanifest`. It has no analytics, no cookies, no third-party scripts and no font files. Its styles come from the shared stylesheet at `css.jao.life`, with the page colours, narrow-screen email line and print rules (`.page-resume`) as utility classes on the page elements. The tab icon and app icons are in the `media` repo, served at `media.jao.life`, at `resume/favicon.svg`, `resume/icon-192.png`, `resume/icon-512.png` and `resume/apple-touch-icon.png`. The SVG tab icon follows the light or dark setting of the device; the app icons stay black on white. A web manifest lets a visitor add the resume to a phone home screen and open it full screen, with a preview of the page in the install prompt. The page loads the shared helper script from `js.jao.life/site.js?v=1`, the common banner from `banner.jao.life`, and its tip dialog from `tip.jao.life` only when you open it. The helper script adds the Auto, Light and Dark buttons to the footer and saves the theme choice in this browser only, under `jao-theme` in local storage. The service worker keeps the page, the shared stylesheet and the helper script in the browser, so the page also opens with no network, and clears the banner's saved hide choice so the strip shows again on each visit. It opens from a smartwatch, a phone, a tablet or a TV, follows the light or dark setting of the device, and prints on one A4 page. The footer has an About note, the updated date, a Save as PDF button, a Copy email button and links to `jao.life`, `updates.jao.life` and `privacy.jao.life`. The footer also has a JSON-LD Person entry in the head for search engines. The tip card, banner and footer helper block stay off the printed page; the open-to-work line still prints. The email line carries the temporary email note. The 404 page is a copy of the shared `css/404.html`.

Every line on it is my own words, or comes from a public page of my church.

## Screen sizes

The summary is hidden below 300 px wide, so a watch keeps its space for the jobs. The Languages pairs keep two columns at every width. Below 240 px wide, the email address wraps inside the page so it does not push the page sideways. The text, spacing and side margins grow with the screen width, with no fixed top or bottom size.

## Phone sizes

<img src="https://media.jao.life/resume/phones.png" width="760" alt="The resume on six phone sizes, from the iPhone 4 to the Surface Duo">

iPhone 4 (320 × 480), iPhone SE (375 × 667), iPhone 15 (393 × 852), iPhone 15 Pro Max (430 × 932), Galaxy Z Flip (415 × 1015) and Surface Duo (540 × 720). Every phone is drawn at the same scale, so a 320 px phone looks smaller than a 540 px one.

## Android sizes

<img src="https://media.jao.life/resume/phones-android.png" width="760" alt="The resume on four Android phone sizes">

Galaxy S23 (360 × 780), Pixel 8 (412 × 915), Pixel 8 Pro (448 × 998) and OnePlus 11 (412 × 919). The Pixel 8 and the OnePlus 11 are 4 px apart, so they look the same here.

## Print

<img src="https://media.jao.life/resume/print-a4.png" width="520" alt="The print view on one A4 page">

On paper the page becomes plain text, the volunteer blocks run in two columns, and the short descriptions stay in place. With 12 mm margins the page takes 1010 px of the 1032 px that fit on A4. It stays on one page with 22 px to spare.

The shot above shows that A4 page as a sheet on a light desk, in a frame I drew. The next one is the top of the same sheet, closer, so you can read the small text.

<img src="https://media.jao.life/resume/print-head.png" width="520" alt="Top of the printed sheet">

## Share card

<img src="https://media.jao.life/resume/og.png" width="520" alt="The share card for the page">

This is `resume/og.png` in the `media` repo, 1200 × 630. It is the image that other sites show when a link to resume.jao.life is shared.

The phone pictures live in the `media` repo, served at `media.jao.life`. They show the live page on several phone sizes.

The print shots follow the same idea: the print view sits on a drawn sheet of A4 paper, and the second one is a closer look at the top of that sheet.

## Files

`index.html`, `sw.js`, `manifest.webmanifest`, `404.html` and `CNAME`. The page colours, narrow-screen email line and print rules (`.page-resume`) are utility classes in `kernel.css`. The page shows the work in progress notice under the header, hidden in print, and in the footer. The cache is named `resume-page-v19`; change that name when the page changes in a way the old copy must not keep.
