# tauri45-preview

A **QA preview** of the student app in `mubnaly/tauri45`, published as static web assets so the
student side can be opened in a browser. It is not a release, it is not signed, and it is not the
Android build - the Android app is not published yet, which is why this exists.

What is served here is the contents of `www/` from `tauri45` after `npm run build`
(`scripts/sync-frontend.mjs`), placed at the root so the `<base href="./">` the script sets resolves
correctly under a project path.

Regenerate:

```
git clone https://github.com/mubnaly/tauri45
cd tauri45
npm ci
npm run build          # runs scripts/sync-frontend.mjs, sets <base href="./">
cp -a www/. ../tauri45-preview/
```

The Tauri runtime bridge is present in `index.html` but there is no Tauri host in a browser, so any
path that needs native HTTP, SQLite or files will not work here. That is expected, not a bug in the
page.
