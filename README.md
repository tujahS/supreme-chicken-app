# Supreme Chicken

A free, mobile-friendly ordering page that can be installed on a phone from its browser. Customers can browse the product list, prepare a basket, and send an order to a selected branch on WhatsApp.

## Install on a phone

Open the published website in a browser and tap **Install app**.

- **iPhone or iPad:** tap **Install app**, then use the browser's Share button and choose **Add to Home Screen**.
- **Android:** tap **Install app**, or open the browser menu and choose **Install app** or **Add to Home screen**.

After the first visit, the app shell and product list are available offline. Sending an order requires an internet connection.

## Publish

This is a static Progressive Web App and requires no paid hosting or build step. To publish it, put these files in a public GitHub repository, select **Settings → Pages → Build and deployment → GitHub Actions** once, then push the files to `main`. The included workflow publishes the repository root to GitHub Pages. The resulting HTTPS site can be installed from a phone browser.
