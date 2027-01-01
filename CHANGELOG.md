# Changelog

Notable changes to resume.jao.life. Dates and times are Eastern Time (Augusta, Georgia), newest first.

## 2027-01-01

### 17:30 ET

- Add the shared search box from `search.embed.js`. It highlights matching words on the page. Bump the page cache to `resume-page-v29`.

### 00:50 ET

- Remove Chime from the Tip project text, the Payments skill list, and the tip card. Bump the page cache to `resume-page-v28`.

## 2026-12-30

### 16:31 ET

- Move the phone, print, screenshot, and share card pictures into single-file repos, update links and manifest screenshots, and bump the page cache to `resume-page-v27`.

### 15:34 ET

- Update the Bluesky profile links in `index.html` to the new handle `john0ogletree.bsky.social`, bump the saved copy to `resume-page-v26`, and update the README.

### 14:38 ET

- Update the remaining jao.life labels and description text to use the GitHub Pages addresses, and bump the saved copy to `resume-page-v25`.

### 13:58 ET

- Update the content security policy inline script hashes after the GitHub Pages URL change, and bump the saved copy to `resume-page-v24`.

### 13:51 ET

- Move the page to `https://john0ogletree.github.io/resume/`, remove the custom domain and CNAME file, update manifest links, and bump the saved copy to `resume-page-v23`.

### 12:47 ET

- Load icons from `icon.jao.life`, allow `icon.jao.life` in the content security policy image list, and bump the saved copy to `resume-page-v22`.
### 12:18 ET

- Replace utility classes on the resume page with semantic component names and bump the saved copy to `resume-page-v21`.

### 10:01 ET

- Load the page style sheet `resume.css` from `css.jao.life` after `kernel.css`, keep it in the service worker, and bump the saved copy to `resume-page-v20`.

### 09:03 ET

- Restore the regular page markup, class names, content security policy hash and cache name used with the regular style sheet.

## 2026-12-29

### 23:11 ET

- Restore the tip card title line height and update the content security policy hash for the inline tip loader.

### 18:14 ET

- Use utility classes only for the shared footer, buttons, work-in-progress notice, 404 page and banner host; remove the old class hooks from the markup and script, load `site.js?v=2`, and bump the cache to `resume-page-v20`.

## 2026-12-27

### 09:50 ET

- Add the work in progress notice under the header, hidden in print, and in the footer, bump the cache to `resume-page-v19` and update the README.

## 2026-12-26

### 17:15 ET

- Keep the Languages pairs in two columns below 300 px wide. Remove the `max-w-300` stacking classes from the list, bump the cache to `resume-page-v18` and update the README.

## 2026-12-24

### 18:20 ET

- Load the shared helper script from `js.jao.life` as `https://js.jao.life/site.js?v=1`, allow `https://js.jao.life` in the content security policy, bump the cache to `resume-page-v17` and update the README.

## 2026-12-22

### 01:12 ET

- Point the Updates link in the footer and `404.html` at `updates.jao.life`, and update the Updated date to December 22, 2026.
- Bump the page cache to `resume-page-v16`.

## 2026-12-20

### 22:05 ET

- Add the shared helper script from `css.jao.life/site.js` to the page and allow it in the content security policy. It adds the Auto, Light and Dark theme buttons to the footer, saved in this browser only under `jao-theme`.
- Rework the footer: an About note, the updated date, a Save as PDF button, a Copy email button and links to `jao.life`, `jao.life/updates/` and `privacy.jao.life`. Add a clear "Open to work" line under the role. Keep the open-to-work line visible in print while the shared footer block stays off paper.
- Add a JSON-LD Person entry to the head for search engines.
- Add `404.html`, a copy of the shared not-found page.
- Cache `https://css.jao.life/site.js` in the service worker beside the shared stylesheet. Bump the cache to `resume-page-v15`.
- Note the new footer, buttons, helper script, JSON-LD and 404 page in the README.

## 2026-12-19

### 23:48 ET

- Use colon responsive class names on the resume page, such as `min-w-1600:pt-4`, `max-w-300:flex-col`, `print:inline`, `print:before-content-1` and `max-w-239:wrap-break-word`. The page looks the same. Bump the cache to `resume-page-v14`.

### 23:05 ET

- Share more duplicate utility classes in `css.jao.life/kernel.css`, so the page uses fewer class names and the shared stylesheet is smaller. The page looks the same. Bump the cache to `resume-page-v13`.

### 22:08 ET

- Share duplicate utility classes in `css.jao.life/kernel.css`, so the page uses fewer class names and the shared stylesheet is smaller. The page looks the same. Bump the cache to `resume-page-v12`.

### 21:49 ET

- Go back to one global utility-first stylesheet. Remove the local `page.css` file, put the page colours, narrow-screen email line and print rules in `css.jao.life/kernel.css` as utility classes, and load only the shared stylesheet. Remove the page's own stylesheet from the content security policy and the service worker cache. Bump the cache to `resume-page-v11`.

### 20:47 ET

- Move the page colours, narrow-screen email line and print rules (`.page-resume`) into a local `page.css` file loaded after `kernel.css`. Allow the page's own stylesheet in the content security policy and keep it in the service worker cache. Bump the cache to `resume-page-v10`. The page looks the same.

## 2026-12-18

### 11:49 ET

- Switch the SVG tab icon to a dark tile with white art in dark mode.

### 03:16 ET

- Use the new John Ogletree branded favicon, ICO fallback and app icons.
- Mark the 192 px app icon as maskable too.

## 2026-12-17

### 20:55 ET

- Add a small ICO favicon fallback for old browsers, bookmarks and crawlers.
- Bump the page cache to v9.

### 20:04 ET

- Match the home screen and Apple touch icons to the new black J mark favicon.

### 19:05 ET

- The page text, spacing and side margins now scale with the screen width in a straight line.

### 18:42 ET

- Add phone and desktop screenshots to the web manifest, so the install prompt shows a preview of the resume.

### 18:34 ET

- Add a web manifest and app icons, so the resume can be added to a phone home screen and open full screen.
- Allow the manifest in the content security policy.
- Bump the page cache to v8.

### 14:40 ET

- Load the tab icon from `media.jao.life/resume/favicon.svg` instead of an inline data URL.
- Allow `media.jao.life` in the content security policy for images.
- Bump the page cache to v7.

### 14:15 ET

- Remove the data repo and its shared script. Put the email address, email note and Privacy policy link back in the page.
- Remove data.jao.life from the content security policy and stop caching the shared data files.
- Bump the page cache to v6.

### 13:32 ET

- Add the global footer from data.jao.life and remove the local footer.
- Keep the remote-work note above the footer and hide the global footer in print.
- Bump the page cache to v5.

### 13:10 ET

- Remove the privacy and media submodules and the workflows that moved their pointers.
- Remove the README note about the submodules and pointer workflows.

## 2026-12-15

### 20:40 ET

- Wrap the long email address on screens narrower than 240 px wide so the page does not scroll sideways at 200 × 200.
- Bump the page cache to `resume-page-v4`.

### 19:32 ET

- Add a workflow that moves this repo's pointers in `privacy` and `media` (`resume-site`) when `main` changes, and note it in the README.

### 14:19 ET

- Add the privacy and media repos as git submodules at `privacy/` and `media/`.
- Note the submodules in the README.

### 14:06 ET

- Add a workflow that moves this repo's submodule pointer in the root repo as soon as `main` changes.

### 13:38 ET

- Load the renamed shared stylesheet, `kernel.css`, and bump the page cache to v3.

### 11:58 ET

- Let the text grow to 24 px and the side padding grow on screens wider than 1600 px.
- Update the README screen sizes note.

### 07:21 ET

- Remove the framed resume device pictures and footer shots from the media repo.
- Update the media index and README to keep only the remaining phone and print pictures, and note that the pictures are static with no rebuild tool.
- Remove the device picture links and rename the README heading to "Screen sizes".

### 05:08 ET

- Load the email address, the temporary email note and the footer link from the shared data file at data.jao.life.
- Allow data.jao.life in the content security policy and keep the shared data files for offline use in the service worker.

### 05:01 ET

- Add the temporary email note next to the email address.

### 04:44–05:05 ET

- Link to the privacy policy at privacy.jao.life in the footer.

### 04:28–04:36 ET

- Add the tip card, the tip dialog and the EAS banner, and update the summary, footer and README to name those outside files.
- Allow the banner and tip scripts, inline dialog styles and the banner reset script hash in the content security policy.
- Clear the banner hide choice on each visit in the service worker and keep the tip card and banner off the printed page.

### 04:10–04:20 ET

- Add a service worker and a content security policy hash so the page opens with no network.
- Match the dark palette and font stack of the other sites, add theme-colour metas and remove the unused media preconnect.
- Say "no tracking" in the footer and describe the worker in the README.

### 00:26 ET

- Use utility classes in the resume page.

## 2026-12-14

### 23:34–23:41 ET

- Load the shared stylesheet and remove its version parameter.

## 2026-12-13

### 12:09 ET

- Preconnect to the jao.life pages linked from the resume.

## 2026-12-11

### 19:46–19:57 ET

- Show a share card when the resume is shared.
- Keep only the page and the README.

## 2026-12-10

### 21:38–21:50 ET

- Load the pictures from media.jao.life and say how to add a picture.
- Show the page on six phone sizes and four Android sizes.

### 21:02–21:32 ET

- Show the resume in a frame for each screen and the print view on a drawn sheet.
- Give every screen a light and a dark shot, and keep the fold off the text in the shots.

### 17:43–18:41 ET

- Add a README with screenshots of the page and the print view.
- Add the contributing rules the other repo has.

### 16:59–17:23 ET

- Cut lines that could not be backed up and correct the church details.
- Fix the print bullets, keep 11:00 am together, and print the summary and volunteer intro too.

### 16:05–16:30 ET

- Run the page and the text the full width of the screen.
- Say what the no-outside-code rule means.

### 13:44–15:58 ET

- Add the resume as one self-contained page with work, education, skills, languages and volunteer history.
- Keep the detail line on a watch, list Brink POS, fit the print view on one A4 sheet, fix the printed volunteer text, add the COVID lines and say how to get in touch.
