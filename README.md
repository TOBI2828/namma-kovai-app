# Namma Kovai — installable app

This is a Progressive Web App (PWA) version of the supplied HTML prototype. The same hosted site can be installed on Android, iPhone/iPad, Windows, and macOS using a supported browser.

## Publish it

PWAs must be served from HTTPS (or localhost during development); opening `index.html` directly as a file will not enable installation or offline support. Upload all files in this folder together to an HTTPS static host. Examples include GitHub Pages, Netlify, and Cloudflare Pages.

## Install it

- **Android (Chrome/Edge):** open the HTTPS site, then choose **Install app** or **Add to Home screen** in the browser menu.
- **iPhone/iPad (Safari):** open the HTTPS site, tap **Share**, then **Add to Home Screen**.
- **Windows (Chrome/Edge):** open the HTTPS site and use the install icon in the address bar or **Install Namma Kovai** in the browser menu.
- **macOS (Chrome/Edge):** use the install icon or browser menu. Safari can add the site to the Dock on supported macOS versions.

## Prototype data note

The existing app stores complaints and accounts in browser local storage. Data stays in that browser profile on that device; installing on another device does not sync it, and reports are not sent to a municipal service. A shared production app will need a backend. The charts also load Chart.js from a CDN.