# WorthMyTime app landing page

Static GitHub Pages-ready landing page for the WorthMyTime APK.

## Add the APK link

Edit `site-config.js` and replace `URL_1` with the public GitHub release asset URL, for example:

```js
window.WORTHMYTIME_CONFIG = {
  downloadUrl: "https://github.com/USERNAME/REPOSITORY/releases/latest/download/WorthMyTime.apk"
};
```

The site is intentionally static: no server, database, or user data is collected.
