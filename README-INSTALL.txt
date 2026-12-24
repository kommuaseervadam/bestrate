BESTRATE PWA FILES

Upload these files to the ROOT of your existing GitHub repository, keeping the icons folder: \n- customer.html (replace existing)
- provider.html (replace existing)
- manifest.webmanifest (new)
- service-worker.js (new)
- icons/icon-192.png (new)
- icons/icon-512.png (new)

Do not upload the ZIP itself as a replacement for your website. Extract it first and upload the listed files/folder.

The service worker only caches the app pages and same-origin assets. Supabase authentication, database calls, and the Supabase CDN are not cached; the app still needs internet for live data and login.

Install on Android: open https://kommuaseervadam.github.io/bestrate/customer.html in Chrome, wait for the page to load, tap Chrome's three-dot menu, then choose Install app or Add to Home screen (wording varies).
