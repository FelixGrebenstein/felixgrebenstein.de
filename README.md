# felixgrebenstein.de

Website for my apps, plain HTML, published with GitHub Pages at https://felixgrebenstein.de/

The start page (`index.html`) lists all apps. To add one, copy the `<li>` block and give the app its own folder.

## Full Circle: To-Do & Streaks

- App page: https://felixgrebenstein.de/todo-app/
- Privacy policy in English (`todo-app/privacy/`) and German (`todo-app/datenschutz/`). Change both together, along with the date at the top.

These are the home page and privacy policy on the app's Google sign-in screen, for the import from Google Tasks. Google checks them, so don't move them, and keep the name on the app page the same as on that screen: "Full Circle: To-Do & Streaks". The folder keeps the app's first name, `todo-app`, as on the older site.

## The older site

The app's first website is https://felixgrebenstein.github.io/ (repo `FelixGrebenstein.github.io`). The app, its Google Play listing and its calendar entries link there, and `.well-known/assetlinks.json` there lets calendar links open the app. That repo must never get a custom domain: GitHub would then redirect the whole of felixgrebenstein.github.io, and Android doesn't accept `assetlinks.json` behind a redirect. The domain belongs to this repo only (`CNAME`).
