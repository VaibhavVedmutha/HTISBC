# Hira Trading Inc – wholesale winter wear site

A simple website with a product catalogue, order list and WhatsApp ordering.
No server and no monthly cost. It runs free on GitHub Pages.

## Files
- `index.html`    the website customers see
- `products.json` your shop settings and product list
- `images/`       product photos
- `admin.html`    the owner tool. Keep it on your computer or phone; you do not need to upload it.

## Put it online (one time)
1. Create a free account at github.com and make a new **public** repository, for example `hira-trading`.
2. Click **Add file → Upload files** and upload `index.html`, `products.json`, `README.md` and the `images` folder.
3. Go to **Settings → Pages**. Under **Branch** choose `main` and the `/ (root)` folder, then Save.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/hira-trading/`.
5. Share that link on WhatsApp, Instagram and your Google Business profile.

## Add or change products (every time you get new stock)
1. Double-click `admin.html` to open it in your browser.
2. Tap **Load products.json** and choose your current `products.json` (this keeps old products).
3. Choose your new photos, fill in name, price, minimum order, sizes and colours, then tap **Download files**.
4. In GitHub open your repository, tap **Add file → Upload files**, and upload the new `products.json`
   and the new photos. Photos go inside the `images` folder (open that folder first, then upload).
5. Wait about a minute and refresh the site.

In `admin.html` you can also mark items Sold out or Few left, change prices, delete products and change shop settings.

## Who can do what
- **Customers** open the link. No password.
- **You (owner)** are the only person who can change the site, because only your GitHub account can upload files.
  There is no separate owner login page. Keep your GitHub password private and turn on two-step login.

## Good to know
- Products stay in "New Arrivals" for the number of days set in the tool (default 14), then move to the Archive automatically.
- The page must be opened through GitHub Pages (or any web server). Opening `index.html` by double-click will not load products.
- Customers' order lists are saved only on their own phone.
