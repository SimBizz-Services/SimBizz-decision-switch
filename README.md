# SimBizz Decision Switch

**A little clarity, on demand.**

SimBizz Decision Switch is a simple, responsive yes-or-no random picker for everyday decisions, built and maintained by **SimBizz**.

Type a question, select **Make a random pick**, and the app returns **YES** or **NO**. You can also make a pick without entering a question. Your recent questions and results appear in the history panel.

## Run it

No installation, account, API key, server, or build step is required.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Type an optional question and select **Make a random pick**.

The app can also be hosted as a static website using GitHub Pages, provided the files are used without modification and the SRUL terms are followed.

## Publish with GitHub Pages

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)`, then save.
4. GitHub Pages will publish the app at `https://simbizz-services.github.io/SimBizz-decision-switch/`.

## Privacy

Questions and decision history are saved in the browser's local storage on the device where the app is used. The app does not send this information to a server or over the internet. There is no account, analytics, external API, or remote font dependency. The **Clear all** control removes the saved decision history from this browser.

As with other browser-local data, clearing the browser's site data or using a different browser/profile/device may remove or separate the saved history.

## Technology

- HTML
- CSS
- Vanilla JavaScript
- Browser Web Crypto API for random selection when available
- `localStorage` for on-device history

## Ownership

SimBizz is the owner of SimBizz Decision Switch. All ownership and intellectual property rights remain with SimBizz. No ownership is transferred to users or recipients.

Repository: [SimBizz-Services/SimBizz-decision-switch](https://github.com/SimBizz-Services/SimBizz-decision-switch)

## License

**SimBizz Restricted Use License (SRUL) 1.0**

Everyone may use and run the app, including for commercial purposes, provided they use it in its unmodified form. Modifying the software, creating derivative versions, removing SimBizz branding or ownership notices, or claiming the app as someone else's work is not permitted without prior written permission from SimBizz.

Complete terms: [LICENSE](LICENSE).

This is a custom, source-available license, not an OSI-approved open-source license.
