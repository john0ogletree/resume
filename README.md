# Resume

My resume at [resume.jao.life](https://resume.jao.life).

## What this is

Two page files: `index.html` and `sw.js`. It has no analytics, no cookies, no third-party scripts and no font files. Its styles come from the shared stylesheet at `css.jao.life`. It also loads the shared data script at `data.jao.life`, which fills the email address, the temporary email note and the footer link, the common banner from `banner.jao.life`, and its tip dialog from `tip.jao.life` only when you open it. The service worker keeps the page, its stylesheet and the shared data files in the browser, so the page also opens with no network, and clears the banner's saved hide choice so the strip shows again on each visit. It opens from a smartwatch, a phone, a tablet or a TV, follows the light or dark setting of the device, and prints on one A4 page. The tip card and banner stay off the printed page. The footer links to `privacy.jao.life`, from the shared data file. The email line carries the temporary email note. The `privacy/` and `media/` folders are git submodules for the privacy policy and the pictures the page uses. Workflows in the privacy and media repos move those pointers here when those repos change. The workflow here in `.github/workflows/update-peer-submodules.yml` moves this repo's pointers in the privacy and media repos when this repo changes.

Every line on it is my own words, or comes from a public page of my church.

## Screen sizes

The summary is hidden below 300 px wide, so a watch keeps its space for the jobs. Below 240 px wide, the email address wraps inside the page so it does not push the page sideways. On screens wider than 1600 px, the text grows to 24 px and the side margins grow with it.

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

`index.html`, `sw.js` and `CNAME`. The cache is named `resume-page-v4`; change that name when the page changes in a way the old copy must not keep.
