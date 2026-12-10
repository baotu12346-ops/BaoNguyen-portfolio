# Bao Nguyen — AE065 Portfolio

Editable, responsive static website for GitHub Pages. No framework, account system, external fonts, or build step is required.

## Content status

The five requested pages are present. The approved homepage, statement of purpose, and written reflection are preserved verbatim. The approved cover letter body is preserved verbatim with its private phone/email header line removed. The reflection is 508 words.

The original IMP reflection recording is now included as a compressed, metadata-stripped MP4. The original `Bao_Nguyen_Informational_Interview_Presentation.pptx` was referenced in the previous chat but could not be recovered as a file. Its absence is clearly labeled. A recovered 14-slide speaking script is included; it is not the original PowerPoint. Reattach the original deck to complete that component.

## Preview and edit

Open `index.html` in a browser, or serve this folder with any static web server. Edit the `.html` files directly in any text editor or GitHub’s file editor. Shared styling is in `assets/styles.css`; mobile menu behavior is in `assets/site.js`. All website paths are relative so project Pages hosting works.

When changing approved prose, update both the page and corresponding file in `assets/documents/`. Public document downloads are HTML or plain text. Printable HTML copies support the browser’s Print / Save as PDF command. Reflection print styling uses Times New Roman, 12 pt, double spacing, and left alignment.

## Files

- `index.html`: professional portrait, approved introduction, and elevator pitch.
- `professional-profile.html`: public résumé, cover letter, LinkedIn.
- `informational-interview.html`: English outreach translation, interview summary, recovered presentation script, full assignment text.
- `statement-of-purpose.html`: approved statement.
- `imp-reflection.html`: approved reflection, embedded reflection video, and recording script.
- `privacy.html`: disclosed privacy edits and source limitations.
- `assets/documents/`: public downloads and print editions.
- `assets/media/elevator-pitch.mp4`: compressed, metadata-stripped elevator pitch.
- `assets/media/imp-reflection.mp4`: compressed, metadata-stripped IMP reflection.
- `.nojekyll`: tells GitHub Pages to serve static files directly.

## Privacy

Private phone/email details, private Zoom URLs/passwords, personal Facebook links, original chat screenshots, source filenames containing phone numbers, and original video location/device metadata are excluded. The original documents and uncompressed video are not included in the public folder. Read `privacy.html` for the complete disclosure.

## Media

Elevator pitch: 72.44 seconds, 720 × 1280, H.264 video, AAC audio, MP4 with fast-start metadata, 5,846,784 bytes. The original was 141,373,373 bytes. The recording is preserved without trimming or speed changes, so it exceeds the one-minute target by about 12 seconds.

IMP reflection: 148.81 seconds, 720 × 1280, H.264 video, AAC audio, fast-start MP4, 12,015,840 bytes. The original was 290,140,619 bytes. It is preserved without trimming or speed changes, so it exceeds the two-minute target by about 29 seconds. Native playback controls, a poster, and an MP4 download are included. Both preparation scripts remain distinct from verified transcripts.

Place a privacy-reviewed original PowerPoint in `assets/documents/`, then replace the missing-deck notice with a working download link. Inspect slide notes, hidden slides, embedded screenshots, links, and document properties for private information.

## Publish without overwriting existing work

1. Sign in to the intended GitHub account and create a **new public repository** named `ae065-portfolio`. If that name already exists, use a new name such as `bao-nguyen-ae065-portfolio`; do not replace an existing repository’s files.
2. Upload the **contents** of this folder, preserving its `assets/` subfolders. `index.html` must be at the repository root. Do not upload only the ZIP file or put the site one folder below the repository root. Include `.nojekyll`.
3. Open repository **Settings → Pages**. Under **Build and deployment**, set **Source: Deploy from a branch**, choose **main**, choose **/(root)**, and select **Save**.
4. Wait for the Pages deployment to finish and use GitHub’s **Visit site** link. The expected address has the form `https://ACCOUNT.github.io/REPOSITORY/`; this is a template, not confirmation that publishing succeeded.
5. Test the published site while signed out: all five pages, document downloads, LinkedIn, video sound, playback, seeking, and mobile menu. Inspect the Pages deployment if any link returns 404.
6. Submit the verified public website URL on Canvas by **December 11, 2026 at 11:59 PM Eastern**. The local preview URL and ZIP path are not submission URLs.

GitHub documentation: [Creating a Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site), [Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site), [File limits](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).

## Verification scope

Desktop and 390 px mobile layouts were inspected in a browser. Mobile menu, interview translation expansion, and in-page navigation were exercised. The elevator pitch loaded at 720 × 1280, reported 72.436667 seconds, and advanced during browser playback without a media error. A complete FFmpeg decode passed. Local path/anchor checks, approved-text comparisons, privacy scans, media metadata inspection, file-size checks, and ZIP integrity checks are recorded in the accompanying verification report. A browser download-event check timed out; direct HTTP/file checks are used to verify download targets.
