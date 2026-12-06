# Landing page

A browser home page in a single HTML file: your sites as logo tiles, a clock and,
optionally, the weather. Everything, including the logos, lives inside the one file,
so you can copy it to another PC and it just works. There is nothing to install, no
server and no browser flags.

## Getting started

1. Open `landingpage.html` in your browser (double-click it).
2. Press **Add your first site**, or **Edit sites** in the bottom-right corner.
3. Set it as your browser's home page or new tab page if you like.

## Using it

- **Sites tab:** add a site with a name, web address and logo. **Find a logo…** searches
  for one, or you can choose a picture file or paste a copied picture with Ctrl+V.
  Click a site to change it. Drag sites to reorder them, and drag any corner to resize
  all the logos.
- **Look tab:** background (colour themes, your own photo, or Wikimedia's picture of the
  day), clock and weather, box corners, colour, edge, width, sites per row, hover effect,
  and the font for site names.
- **Export / Import tab:** your changes are kept in the browser. **Export** saves a new
  copy of the page with your sites, logos and look built in. Put it in place of the old
  file, and that one file is all you need to move to another PC. **Import** loads the
  sites and look from a page you exported earlier.
- **Keyboard:** keys 1–9 open the first nine sites and 0 the tenth. Hold Shift to open
  the site in a new tab.

## What it connects to

The page works offline. It only goes online for the features you switch on:

| Feature | Service | What is sent |
|---|---|---|
| Find a logo | Wikimedia Commons, icon.horse | Your search words, or the site's address |
| Weather, sunrise and sunset | Open-Meteo | A rough map position (to about 1 km) |
| Town or postcode search | Open-Meteo, postcodes.io | What you type in the search box |
| Picture of the day | Wikimedia | Nothing personal; checked once a day |

The moon phase is worked out from the date, with no lookup.

## Notes

- Changes are stored in the browser's local storage for this page. Clearing site data
  for the page removes anything you haven't exported.
- Chrome, Edge and Brave share that storage between all pages opened from disk. So if
  you open two copies of this page from different folders, they show the same sites.
- The page is idle when nothing changes. The clock wakes only when the time it shows
  changes, and everything pauses while the page is hidden.
