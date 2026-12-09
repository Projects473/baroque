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
contact.html          Contact details, booking calendar and request form
admin.html            Raquel's private page: her bookings and closing days
favicon.ico, favicon-16.png, favicon-32.png   Browser tab icons (the B emblem)
apple-touch-icon.png  iPhone home-screen icon
icon-192.png, icon-512.png, icon-maskable-512.png, site.webmanifest   Android home-screen icons
og-image.jpg          Picture shown when the site is shared on WhatsApp, Facebook and so on
assets/images/        Photos and the Baroque logo
assets/videos/        Studio reels and their cover frames
.nojekyll             Tells GitHub Pages to serve the files as they are
```

## Publish on GitHub Pages

1. The site lives in the **Projects473/baroque** repository on GitHub.
2. Upload everything in this folder to the repository, keeping the folder structure. Include the `.nojekyll` file, which some systems hide because its name starts with a dot.
3. In the repository, open **Settings**, then **Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Choose the `main` branch and the `/ (root)` folder, then save.
5. After a minute or two the site is live at `https://www.baroquebyraqueltt.store/` (set by the `CNAME` file; keep it in the repository).

To use her own domain name later, add it under **Settings > Pages > Custom domain** and point the domain's DNS to GitHub Pages.

## Booking calendar

The Contact page has a calendar with two tabs: **Fitting or consultation** (hourly times) and **Full-day booking** (weddings, events, shoots). Opening hours are Monday to Friday 9 AM to 6 PM (last start 5 PM) and Saturday 9 AM to 3 PM (last start 2 PM). Sundays are closed. Customers can book up to 90 days ahead. To change these, edit `WEEK`, `SAT` and `AHEAD` near the top of the calendar script in `contact.html`.

Everything runs on one Google Sheet, **Baroque Bookings**, in Greg's Google account. Raquel never signs in to anything.
- Each request is saved in the sheet and **emailed to baroqueintdes@gmail.com**. The customer gets a "request received" email if they give their address.
- Booked times and closed days disappear from the website calendar.
- **Raquel's link** (`admin.html#key=...`) shows her upcoming bookings with WhatsApp, Call and Cancel buttons, and lets her tap days to close them.

Until the sheet is connected, the calendar still works and sends requests to Raquel on WhatsApp.

### Setup (Greg, once, about 10 minutes, on a computer)
1. Go to sheets.google.com and create a blank spreadsheet called **Baroque Bookings**.
2. **Extensions > Apps Script.** Delete what is in the editor, paste in all of `Baroque Booking Script.gs`, and click **Save**.
3. In the bar at the top, choose **setup** and click **Run**. Click **Review permissions**, choose your account, then **Advanced > Go to Baroque Bookings (unsafe) > Allow**. (Google shows this for any script you add yourself.)
4. **Deploy > New deployment.** Click the gear and choose **Web app**. Execute as: **Me**. Who has access: **Anyone**. Click **Deploy** and copy the **Web app URL** (it ends in `/exec`).
5. Paste that URL in two places: between the quotes of `data-api=""` in `contact.html`, and `const API = ''` in `admin.html`. Upload both files to GitHub.
6. Back in the sheet, open the **Start here** tab and copy Raquel's link. Send it to her on WhatsApp. She taps it once and adds it to her home screen from that page (the key stays in the address, so the home-screen icon works).
7. Make a test booking on the website. It should appear on Raquel's link and in her Gmail.

If you change the script later: **Deploy > Manage deployments > Edit (pencil) > Version: New version > Deploy**, so the URL stays the same.

### Raquel's routine
- **New booking:** an email arrives, and it shows on her link under **Bookings**. She taps **WhatsApp** to confirm with the customer.
- **Cancel:** tap **Cancel booking**, then tap again. The time opens up on the website.
- **Close a day:** **Close days** tab, tap the day (it turns black), tap **Save**. Tap it again and Save to reopen.

### Good to know
- Booking emails come from Greg's Gmail address, under the name "Baroque website". Replying goes to the customer.
- Lost phone: in Apps Script run **newRaquelLink**, then send her the new link from **Start here**. The old link stops working.
- You can also type closed dates into the **Closed dates** tab, including ranges (Until) and part days (From and To).
- `admin.html` is hidden from Google ("noindex") and does nothing without Raquel's key.

## WhatsApp request form

Below the calendar, the request form sends requests through WhatsApp. When a visitor submits it, WhatsApp opens with their details already written in a message to Raquel (+1 (868) 317-8483), and they press send. To change the number, search the HTML files for `18683178483`.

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
