# BaroqueByRaquel website

Website for **BaroqueByRaquel**, the fashion house of designer Raquel Ryan in Trinidad and Tobago. Prepared by Savvy Tech.

It is a plain static site (HTML and CSS with a little JavaScript), with no build step and nothing to install. It has six pages: Home (`index.html`), Collection, Couture, Services, About and Contact.

## Folder structure

```
index.html            Home page
collection.html       Collection with category filters, photo viewer and WhatsApp enquiry links
couture.html          Haute couture looks
services.html         Services
about.html            About Raquel, press feature and Emancipation 2026 shoot
contact.html          Contact details and booking form
assets/images/        Photos and the Baroque logo
assets/videos/        Studio reels and their cover frames
.nojekyll             Tells GitHub Pages to serve the files as they are
```

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `baroque-website`.
2. Upload everything in this folder to the repository, keeping the folder structure. Include the `.nojekyll` file, which some systems hide because its name starts with a dot.
3. In the repository, open **Settings**, then **Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Choose the `main` branch and the `/ (root)` folder, then save.
5. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/baroque-website/`.

To use her own domain name later, add it under **Settings > Pages > Custom domain** and point the domain's DNS to GitHub Pages.

## Booking form

The booking form on the Contact page sends requests through WhatsApp. When a visitor submits it, WhatsApp opens with their details already written in a message to Raquel (+1 (868) 317-8483), and they press send. To change the number, search the HTML files for `18683178483`.

## Before going live

- **Studio address:** 15 Branch Road, Aranguez, San Juan, Trinidad, West Indies (in the footer and on the Contact page).
- **Prices:** prices show as "Price on request", and each piece has an Enquire link that opens WhatsApp.
- **Photo and video rights:** confirm permission and credits for every photo and video, including the Red Runway and Lumière Photoworks shoots and the people shown wearing the pieces.
- **Fonts:** these load from Google Fonts, so the pages need an internet connection to show the intended typefaces.

## Credits

- Emancipation 2026 river shoot: photography by Versatile Studios Limited; model and hair @mspepperpot; makeup @bor_best_of_rogers; crown @islanzown.
- 2020 kente collection shoot and magazine photos: Versatile Studios TT.
- Roller rink shoot: Lumière Photoworks.
- Press: her Weekly Magazine, Trinidad Express Newspapers, 30 August 2020.
- All designs and garments: Raquel Ryan, BaroqueByRaquel ([@baroquebyraquel](https://www.instagram.com/baroquebyraquel/)).
