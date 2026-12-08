# Baroque website concepts

Two website concepts for **BaroqueByRaquel**, a fashion house in Trinidad and Tobago. Prepared by Savvy Tech.

- `index.html` is the landing page, where you pick a concept.
- `white/` is Concept A, a light, editorial design.
- `black/` is Concept B, a dark, dramatic design.
- Every page has a switcher at the bottom to jump to the same page in the other concept.

Each concept has five pages: Home, Collection, Services, About and Contact. It is a plain static site (HTML and CSS with a little JavaScript), with no build step and nothing to install.

## Folder structure

```
index.html            Landing page with both concepts
white/                Concept A (white)
black/                Concept B (black)
assets/images/        Photos and the Baroque logo, shared by both concepts
assets/videos/        Studio reels and their cover frames
assets/previews/      Screenshots used on the landing page
.nojekyll             Tells GitHub Pages to serve the files as they are
```

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `baroque-website`.
2. Upload everything in this folder to the repository, keeping the folder structure. Include the `.nojekyll` file, which some systems hide because its name starts with a dot.
3. In the repository, open **Settings**, then **Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Choose the `main` branch and the `/ (root)` folder, then save.
5. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/baroque-website/`.

To preview it without GitHub, open `index.html` in a web browser.

## Before going live

- **Booking forms:** they show a thank-you message but do not send anything yet. Connect them to a form service (for example Formspree) or replace them with a WhatsApp or email link.
- **Placeholders:** fill in everything shown in [brackets], such as the address, opening hours, phone, email, piece names, prices and turnaround times.
- **Photo and video rights:** confirm permission and credits for every photo and video, including the Red Runway shoot and the people shown wearing the pieces.
- **Fonts:** these load from Google Fonts, so the pages need an internet connection to show the intended typefaces.

## Credits

- Emancipation 2026 river shoot: photography by Versatile Studios Limited; model and hair @mspepperpot; makeup @bor_best_of_rogers; crown @islanzown.
- All designs and garments: BaroqueByRaquel ([@baroquebyraquel](https://www.instagram.com/baroquebyraquel/)).
