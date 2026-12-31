Português: [README.pt.md](README.pt.md)

<p align="center"><img src="assets/logo.svg" width="96" alt="Almighty Watchdog logo"></p>

# Almighty Watchdog

**Alerts when a chosen element of a web page changes.**

A browser extension that reopens the page on a schedule, inside the browser, and compares the element. The data stays in the browser.

Opera and Chrome · No account · No cloud

## Screenshots

![The list of watched pages](docs/screenshots/en/sites.png)

## What it solves

Checking a price, a stock level or an order status by hand takes time, and a change is still easy to miss. Watchdog checks the chosen element and raises an alert when it changes.

## How it works

1. An element is picked on the page with the mouse.
2. At the set interval, the page opens in a background tab, with the existing browser session.
3. The element is compared as text, or as the first number in it.
4. A change, a missing element or a failed check raises an alert.

## Features

- **Flexible interval**: 1 minute to 24 hours for each watch.
- **Alerts**: notification, short beep and icon counter.
- **No repeats**: a missing element or failed check warns once, until recovery.
- **Signed-in pages**: pages behind a login work.
- **Watch list**: edit, pause, check now or remove.
- **Limits**: no cross-origin iframes or closed shadow DOM; the browser must be running.

## Privacy and data

The watch list and last values stay in the browser. Watched pages load as in any visit. The only other request is the update check (GitHub), on opening About or with **Check now**, without token or cookies. It only checks: nothing is downloaded or installed. Off switch: About > **Automatic check**. No analytics. No keys are needed.

## Languages

The interface lives in plain language files. Anyone can add a missing language without changing the application. See [Add a language](docs/manual.md#add-a-language).

## Get it

- [Latest release](https://github.com/pmsnascimento/almighty-watchdog/releases/latest): `almighty-watchdog-opera.zip` or `almighty-watchdog-chrome.zip`
- [User manual (English)](docs/manual.md) · [Manual em português](docs/manual.pt.md)

Quick start: [install the extension](docs/manual.md#install), open a page, click the Watchdog icon, then **+**, and pick the element.

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](LICENSE).

## Technical details

Manifest V3 · JavaScript · Opera and Chrome · No dependencies
