# Wend site

Public website for **Wend**, the scenic walking, running and riding route app by Günay Studio.
Live at <https://yusufgunay-esq.github.io/wend-site/>.

The app source lives in a private repository; this repo holds only the site, so it can be public.

## Layout

```
index.html         English home
tr/index.html      Turkish home
privacy.html       Privacy policy (EN), the address Google Play asks for
gizlilik.html      Gizlilik politikasi (TR)
terms.html         Terms of service (EN)
hesap-silme.html   Account deletion, EN + TR (Google Play requirement)
404.html           GitHub Pages 404 page
styles.css         the whole design (cream ground, bordeaux route), also used by the legal pages
app.js             reveal-on-scroll only
assets/            screenshots (assets/tr/ holds the Turkish app screens), icon, og.png
sitemap.xml robots.txt llms.txt
```

Support address everywhere on the site: `wendapp.support@gmail.com` (same as `SUPPORT_EMAIL` in the app).

No build step, no framework, no dependencies. Static files are served as they are.

## The one launch switch

While the Google Play listing is still in internal testing, every call to action is
`mailto:wendapp.support@gmail.com?subject=Wend early access` ("Request early access").
The day the listing goes public, replace that address with
`https://play.google.com/store/apps/details?id=com.gunaystudio.wend` in the EN page, the TR page,
the four legal pages and `llms.txt`, and change the labels back to "Get it on Google Play".

## Rules

- Every sentence must describe something the app actually does. When a feature changes, the copy changes with it.
- English is the primary language, Turkish is the second. Keep both pages in step, including `hreflang`, `sitemap.xml` and `llms.txt`.
- Screenshots are real 390x844 app captures (EN and TR, light and dark), taken from the built app in a browser. The source images live in the app repo under `store/site-shots/`. To retake them after a UI change, build the app, serve `dist`, then run `node tools/site-shots.mjs --site D:/Projelerim/wend-site` in the app repo. Keep the OpenStreetMap attribution visible in the map screenshots and in the footer.
- Absolute site paths appear only in `404.html` (`/wend-site/`). If a custom domain is added, that file and the canonical/OG URLs are the things to change.

## Preview locally

```
node "<gunay-studio>/skills/tasarim/scripts/serve.mjs" .
```

## Deploy

GitHub Pages, branch `main`, root directory. Push and it is live in about a minute.
