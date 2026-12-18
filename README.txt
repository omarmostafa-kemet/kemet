Kemet - كيميت
=============

Files:
  index.html              the whole app (works on its own, offline, opened as a file)
  manifest.webmanifest    web app manifest (name, icons, colours)
  sw.js                   service worker: caches the app so it opens with no internet
  icons/                  app icons (192, 512, maskable, apple-touch 180)

To make it installable on a phone it must be opened over https (or localhost).
Any static host works, for example:
  - Netlify Drop: drag this folder onto https://app.netlify.com/drop
  - GitHub Pages: push the folder to a repo and enable Pages
  - Cloudflare Pages: upload the folder

Then open the https link on the phone:
  iPhone: Safari > Share > Add to Home Screen
  Android: Chrome > menu (3 dots) > Install app
The app then opens full screen and works offline.

Opening index.html directly from the phone's file manager also works, but
without the install step (a file cannot register a service worker).
