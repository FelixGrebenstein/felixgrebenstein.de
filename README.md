# felixgrebenstein.de

Website for my apps and browser extensions, plain HTML, published with GitHub Pages at https://felixgrebenstein.de/

The start page (`index.html`) lists them all. To add one, copy the `<li>` block, give it its own folder and add its privacy policy to the footer.

## Full Circle: To-Do & Streaks

- App page: https://felixgrebenstein.de/todo-app/
- Privacy policy in English (`todo-app/privacy/`) and German (`todo-app/datenschutz/`). Change both together, along with the date at the top.

These are the home page and privacy policy on the app's Google sign-in screen, for the import from Google Tasks. Google checks them, so don't move them, and keep the name on the app page the same as on that screen: "Full Circle: To-Do & Streaks". The folder keeps the app's first name, `todo-app`, as on the older site.

## Text Highlighter Pen

Up to version 2.1.0 it was called "1Click Text Highlighter & Marker".

- Extension page: https://felixgrebenstein.de/highlighter-extension/
- Privacy policy in English (`highlighter-extension/privacy/`) and German (`highlighter-extension/datenschutz/`). Change both together, along with the date at the top.

The extension's Chrome Web Store listing links to these pages and to the contact page, so don't move them.

Up to version 2.0.1, the extension asked one-click-marker-chrome.w3spaces.com for its mouse pointer picture. The policy still mentions that for people who haven't been updated yet. It can go from both languages once hardly anyone uses 2.0.1 any more.

## Contact

https://felixgrebenstein.de/contact/ is the support link in the Chrome Web Store, so don't move it either.

## The older site

The app's first website is https://felixgrebenstein.github.io/ (repo `FelixGrebenstein.github.io`). The app, its Google Play listing and its calendar entries link there, and `.well-known/assetlinks.json` there lets calendar links open the app. That repo must never get a custom domain: GitHub would then redirect the whole of felixgrebenstein.github.io, and Android doesn't accept `assetlinks.json` behind a redirect. The domain belongs to this repo only (`CNAME`).
