# Christmas Site

Two static web pages that run in the browser with no build step.

## Pages

**Christmas card** (`index.html`)
An animated Christmas card with falling snow, twinkling stars and a glowing tree.
- Type a name in the box and the greeting updates live.
- A random quote appears each time the page opens, the name changes, or you press "Change message".

**Cloudpatch** (`hosting/index.html`)
A landing page for a free web hosting service.
- Check whether a free address is available.
- Compare the Free and Pro plans, read the three steps and open the FAQ.
- The address check and sign-up are a demo. Nothing is actually hosted.

## Live demo

- Card: https://nightster00.github.io/christmas-site/
- Hosting page: https://nightster00.github.io/christmas-site/hosting/

## Run it locally

Download the repo and open `index.html` in any browser. Open `hosting/index.html` for the second page.

## Host it on GitHub Pages

1. Go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then click **Save**.

## Customize

- Change the quotes in the `msgs` list near the bottom of `index.html`.
- Change the plan names and prices in `hosting/index.html`.

## Tech

Plain HTML, CSS and JavaScript. Fonts come from Google Fonts.
