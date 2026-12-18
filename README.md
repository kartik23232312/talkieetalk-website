# TalkieeTalk website

Responsive static website for the TalkieeTalk English practice app. No package install or build step is needed.

## Run locally

```sh
python -m http.server 8000
```

Open `http://localhost:8000`. The primary pages are `/`, `/download`, `/privacy`, `/terms`, and `/support` (with `.html` equivalents for static hosts that do not support clean URL rewrites).

## Configure the APK

Update `js/config.js` to change the download URL, app version, file size, Android requirement, and SHA-256 checksum. The download page uses that same URL for its QR code. Keep the checksum aligned with the exact APK hosted at that URL. The displayed download count is stored only in each visitor's browser; it is not a global download statistic.

The current URL points to the latest GitHub Release asset. The local `Talkieetalk.apk` file is about 151 MiB and is excluded from regular Git commits because GitHub rejects individual files larger than 100 MiB. Publish APK releases as a GitHub Release asset or another hosted file, then update `js/config.js` if the URL changes.

## Hosting and security

Deploy the directory to Cloudflare Pages or Vercel. `_redirects` and `vercel.json` map the clean page URLs. `_headers` and `vercel.json` set browser security headers. GitHub Pages can serve the `.html` page URLs but does not apply those host-specific rewrite/header files.

The website does not connect to Supabase, process waitlist submissions, send the contact form, or implement app account and voice features. The waitlist form reports that it is not connected and points visitors to support. Before launch, verify that the privacy, terms, age requirement, support process and APK details match the released app and the operator's actual practices.
