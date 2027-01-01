# Resume

My resume at [john0ogletree.github.io/resume](https://john0ogletree.github.io/resume).

## In plain words

This is my resume. It shows my work history, skills, and volunteer work.
You can read it on a watch, phone, tablet, computer, or TV, and it prints on one A4 page.

## Words used here

- **Style sheet:** a file that tells web pages how to look.
- **Helper script:** a small set of instructions that the browser runs.
- **Service worker:** a small helper that saves copies of a page and its files in the browser for offline use.
- **Web manifest:** a small setup file. It gives a page a name, colours, and icons, and lets a visitor add the page to a phone home screen.
- **Tab icon:** the small picture in a browser tab. **Home-screen icons:** the pictures on a phone's main screen. **Share card:** the picture shown when a link is shared.
- **Local storage (`localStorage`):** a small storage box inside the browser. It keeps data on this device only, not on a server.
- **Cookie:** a small file a website can ask your browser to store so it can remember you later. **Analytics:** tools that count visitors.
- **Install prompt:** the question a device shows when you choose to add a page to the home screen.
- **Search engine:** a service such as Google that finds web pages. **Page head:** the hidden setup part of a web page.
- **Pixel (px):** a tiny dot on a screen.
- **GitHub Pages:** the service that keeps the site's files online.

## What this site is

The site uses three files: `index.html`, `sw.js`, and `manifest.webmanifest`.
It has no analytics, no cookies, no scripts from other companies, and no font files.
Its styles come from `kernel.css` and `resume.css` at `john0ogletree.github.io/css`. The resume page colours, narrow-screen email line, and print rules are in `resume.css`.

The tab icon and home-screen icons are in the `icon` repo at `john0ogletree.github.io/icon/resume/`.
The tab icon follows the light or dark setting of the device. The home-screen icons stay black on white.
The web manifest lets a visitor add the resume to a phone home screen and open it full screen. The install prompt shows a preview of the page.

The page loads the shared helper script from `john0ogletree.github.io/js/site.js?v=1`, the common banner from `john0ogletree.github.io/banner`, the shared search box from `john0ogletree.github.io/search/search.embed.js`, and its tip dialog from `john0ogletree.github.io/Tip` only when you open it.
The helper script adds the **Auto**, **Light**, and **Dark** buttons to the footer. It saves the theme choice in this browser only, in local storage under `jao-theme`.
The search box highlights matching words on the page and keeps nothing.

A service worker keeps the page, the shared and page style sheets, and the helper script in the browser, so the page also opens with no network. It clears the banner's saved hide choice, so the strip shows again on each visit.

The footer has an About note, the updated date, a **Save as PDF** button, a **Copy email** button, and links to `john0ogletree.github.io/Link-in-bio`, `john0ogletree.github.io/updates`, and `john0ogletree.github.io/privacy`.
A small profile block in the page head helps search engines list the page.
The tip card, banner, and footer helper block stay off the printed page. The open-to-work line still prints. The email line carries the temporary email note.
The 404 page is a copy of the shared `css/404.html`.

Every line on the resume is my own words, or comes from a public page of my church.

## Screen sizes

The summary is hidden below 300 px wide, so a watch keeps its space for the jobs.
The Languages pairs keep two columns at every width.
Below 240 px wide, the email address wraps inside the page so it does not push the page sideways.
The text, spacing, and side margins grow with the screen width.

## Phone sizes

<img src="https://john0ogletree.github.io/resume-phones/phones.png" width="760" alt="The resume on six phone sizes, from the iPhone 4 to the Surface Duo">

iPhone 4 (320 × 480), iPhone SE (375 × 667), iPhone 15 (393 × 852), iPhone 15 Pro Max (430 × 932), Galaxy Z Flip (415 × 1015), and Surface Duo (540 × 720).
Every phone is drawn at the same scale, so a 320 px phone looks smaller than a 540 px phone.

## Android sizes

<img src="https://john0ogletree.github.io/resume-phones-android/phones-android.png" width="760" alt="The resume on four Android phone sizes">

Galaxy S23 (360 × 780), Pixel 8 (412 × 915), Pixel 8 Pro (448 × 998), and OnePlus 11 (412 × 919).
The Pixel 8 and the OnePlus 11 are 4 px apart, so they look the same here.

## Print

<img src="https://john0ogletree.github.io/resume-print-a4/print-a4.png" width="520" alt="The print view on one A4 page">

On paper, the page becomes plain text. The volunteer blocks run in two columns, and the short descriptions stay in place.
With 12 mm margins, the page takes 1010 px of the 1032 px that fit on A4. It stays on one page with 22 px to spare.

The picture above shows that A4 page as a sheet on a light desk, in a frame I drew. The next one shows the top of the same sheet, closer, so you can read the small text.

<img src="https://john0ogletree.github.io/resume-print-head/print-head.png" width="520" alt="Top of the printed sheet">

## Share card

<img src="https://john0ogletree.github.io/resume-og/og.png" width="520" alt="The share card for the page">

This is `og.png` in the `resume-og` repo, 1200 × 630. It is the picture that other sites show when a link to john0ogletree.github.io/resume is shared.

The phone pictures live in the single-image repos `resume-phones` and `resume-phones-android` at `john0ogletree.github.io/resume-phones` and `john0ogletree.github.io/resume-phones-android`, and the install screenshots are in `resume-screenshot-phone` and `resume-screenshot-wide`. They show the live page on several phone sizes.
The print shots follow the same idea: the print view sits on a drawn sheet of A4 paper, and the second one is a closer look at the top of that sheet.

## Files

- `index.html` — the resume page.
- `sw.js` — the offline helper. The saved copy is named `resume-page-v29`. Change that name when the page changes in a way the old copy must not keep.
- `manifest.webmanifest` — the web manifest. It gives the page its name, colours, icons, and screenshots for the home screen.
- `404.html` — the shared not-found page.

The page shows the work-in-progress notice under the header, hidden in print, and in the footer.
The site has no build step, no ready-made code packages, and no server.
