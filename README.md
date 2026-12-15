# Resume

My resume at [resume.jao.life](https://resume.jao.life).

## What this is

Two files: `index.html` and `sw.js`. It has no analytics, no cookies, no third-party scripts and no font files. Its styles come from the shared stylesheet at `css.jao.life`. It also loads the shared data script at `data.jao.life`, which fills the email address, the temporary email note and the footer link, the common banner from `banner.jao.life`, and its tip dialog from `tip.jao.life` only when you open it. The service worker keeps the page, its stylesheet and the shared data files in the browser, so the page also opens with no network, and clears the banner's saved hide choice so the strip shows again on each visit. It opens from a smartwatch, a phone, a tablet or a TV, follows the light or dark setting of the device, and prints on one A4 page. The tip card and banner stay off the printed page. The footer links to `privacy.jao.life`, from the shared data file. The email line carries the temporary email note.

Every line on it is my own words, or comes from a public page of my church.

## One page, every screen

| | Watch, 200 × 200 | Phone, 390 × 852 | Tablet, 844 × 1080 |
| --- | --- | --- | --- |
| Light | <img src="https://media.jao.life/resume/watch-light.png" width="110" alt="Resume on a watch in light mode"> | <img src="https://media.jao.life/resume/phone-light.png" width="170" alt="Resume on a phone in light mode"> | <img src="https://media.jao.life/resume/tablet-light.png" width="240" alt="Resume on a tablet in light mode"> |
| Dark | <img src="https://media.jao.life/resume/watch-dark.png" width="110" alt="Resume on a watch in dark mode"> | <img src="https://media.jao.life/resume/phone-dark.png" width="170" alt="Resume on a phone in dark mode"> | <img src="https://media.jao.life/resume/tablet-dark.png" width="240" alt="Resume on a tablet in dark mode"> |

| | Laptop, 1280 × 800 | TV, 1920 × 1100 |
| --- | --- | --- |
| Light | <img src="https://media.jao.life/resume/laptop-light.png" width="400" alt="Resume on a laptop in light mode"> | <img src="https://media.jao.life/resume/tv-light.png" width="400" alt="Resume on a TV in light mode"> |
| Dark | <img src="https://media.jao.life/resume/laptop-dark.png" width="400" alt="Resume on a laptop in dark mode"> | <img src="https://media.jao.life/resume/tv-dark.png" width="400" alt="Resume on a TV in dark mode"> |

Each screen has a light and a dark shot, in a frame the size of that screen.

The summary is hidden below 300 px wide, so a watch keeps its space for the jobs. The other text is the same at every size.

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

The screenshots live in the `media` repo, served at `media.jao.life`. They show the live page inside a frame drawn in Firefox at the size of each screen, once in light mode and once in dark mode. They are pictures of the page in a frame I drew, not photos of real devices.

The print shots follow the same idea: the print view sits on a drawn sheet of A4 paper, and the second one is a closer look at the top of that sheet.

## Files

`index.html`, `sw.js` and `CNAME`. The cache is named `resume-page-v2`; change that name when the page changes in a way the old copy must not keep.
