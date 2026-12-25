# Wend

**The most beautiful loop from here.**

Wend finds a scenic walking, running or riding loop from wherever you stand, and draws it for you. Coast, trails and viewpoints come first. A street only enters a route when it is beautiful.

Android, in early access by request. iPhone after that.

[English site](https://yusufgunay-esq.github.io/wend-site/) · [Türkçe site](https://yusufgunay-esq.github.io/wend-site/tr/) · [Early access](mailto:wendapp.support@gmail.com?subject=Wend%20early%20access)

<img src="assets/hero.webp" width="300" alt="Wend drawing a coastal loop: Along the coast, 4.3 km, 64 minutes, 60% sea" />

## What it does

- Reads the land around you: shoreline, forest paths, viewpoints, quiet trails and the small paths many maps never show.
- Draws three loops that start and end where you stand, and names the coves, viewpoints and old stones on the way.
- Walk, run or ride. Runs avoid stairs and soft sand; rides never go the wrong way down a one-way street.
- Takes the weather quietly: wind leans into the trees, heat looks for shade, after rain it keeps to firm ground. No forecast screen.
- Goes further by car: pick 5, 15 or 30 miles and it shows places worth the drive, each with the walk waiting there. The loop starts from your car.
- Keeps a journal, works offline on the loaded route, and continues tracking with the screen locked.
- No account required, no ads, no feed.

Free core. Wend Plus adds unlimited car trips, worldwide planning, offline regions and watch routes, with a free trial on the yearly plan.

<table>
<tr>
<td><img src="assets/loop.webp" width="230" alt="A finished coastal loop: 3.2 km, 41 minutes, 90% seaside" /></td>
<td><img src="assets/ride.webp" width="230" alt="Ride selected: a 10 mile quiet streets route planned by distance" /></td>
<td><img src="assets/drive.webp" width="230" alt="A saved car by the coast with 5, 15 and 30 mile options" /></td>
<td><img src="assets/dark.webp" width="230" alt="The same coast at night in the dark map style" /></td>
</tr>
</table>

## Links

- [Privacy policy](https://yusufgunay-esq.github.io/wend-site/privacy.html) · [Gizlilik](https://yusufgunay-esq.github.io/wend-site/gizlilik.html)
- [Terms of service](https://yusufgunay-esq.github.io/wend-site/terms.html)
- [Account deletion](https://yusufgunay-esq.github.io/wend-site/hesap-silme.html)
- Support: wendapp.support@gmail.com

Map data © OpenStreetMap contributors.

---

## Website notes

This public repo holds the website only. The app source lives in a private repository.

```
index.html         English home
tr/index.html      Turkish home
privacy.html       Privacy policy (EN), the address Google Play asks for
gizlilik.html      Gizlilik politikasi (TR)
terms.html         Terms of service (EN)
hesap-silme.html   Account deletion, EN + TR (Google Play requirement)
404.html           GitHub Pages 404 page
styles.css         the whole design (cool white, near-black ink, raspberry route), also used by the legal pages
app.js             reveal-on-scroll only
assets/            screenshots (assets/tr/ holds the Turkish app screens), icon, og.png
sitemap.xml robots.txt llms.txt
```

No build step, no framework, no dependencies. Static files are served as they are.

### The one launch switch

While the Google Play listing is still in internal testing, every call to action is
`mailto:wendapp.support@gmail.com?subject=Wend early access` ("Request early access").
The day the listing goes public, replace that address with
`https://play.google.com/store/apps/details?id=com.gunaystudio.wend` in the EN page, the TR page,
the four legal pages and `llms.txt`, and change the labels back to "Get it on Google Play".

### Rules

- Every sentence must describe something the app actually does. When a feature changes, the copy changes with it.
- English is the primary language, Turkish is the second. Keep both pages in step, including `hreflang`, `sitemap.xml` and `llms.txt`.
- Screenshots are real 390x844 app captures (EN and TR, light and dark), taken from the built app in a browser. The source images live in the app repo under `store/site-shots/`. To retake them after a UI change, build the app, serve `dist`, then run `node tools/site-shots.mjs --site <path to this repo>` in the app repo. Keep the OpenStreetMap attribution visible in the map screenshots and in the footer.
- Absolute site paths appear only in `404.html` (`/wend-site/`). If a custom domain is added, that file and the canonical/OG URLs are the things to change.

### Preview and deploy

```
node "<gunay-studio>/skills/tasarim/scripts/serve.mjs" .
```

GitHub Pages, branch `main`, root directory. Push and it is live in about a minute.
