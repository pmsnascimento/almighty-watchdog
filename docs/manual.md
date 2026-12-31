# Watchdog user manual

The summary is in the [README](../README.md). A Portuguese version is in [manual.pt.md](manual.pt.md).

## What it does and how it works
An element of the page is selected, such as a price or an order status, and the extension reads it again at the set pace, comparing the text or the value. When the content changes, an alert appears. The data stays only in the browser.

**Privacy.** The watched pages load in the browser, as in any visit, and nothing is sent out. The watch list and the last values stay in the browser. The only other request is the update check, which sends no token or cookies. No analytics.

## Install

1. Download `almighty-watchdog-opera.zip` (Opera) or `almighty-watchdog-chrome.zip` (Chrome) from the [latest release](https://github.com/pmsnascimento/almighty-watchdog/releases/latest) and unzip it to a permanent folder.
2. Open `opera://extensions` or `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select that folder.

## Features

- Watch prices, stock, status pages or lists.
- Pick the element with the mouse. Compare as text or as the first number in it.
- Interval from 1 minute to 24 hours for each watch. Edit, pause, check now, remove.
- Counter on the icon.
- A missing element or a failed check alerts once, until it recovers.
- Not covered: elements in cross-origin iframes or closed shadow DOM. The browser must be running.

## How to use

1. Open the page and click the Watchdog icon, then **+**.
2. Click the element to watch on the page. The browser asks once per site for access.
3. Choose how often to check (from 1 minute to 24 hours) and whether to compare as text or as the first number in it.
4. Leave the browser running. A notification and a beep follow when the element changes, goes missing, or the check fails.
5. Each watch in the list can be edited, paused, checked now or removed.

![Picking the element to watch on a demo page](screenshots/en/pick.png)

![The form to add a watch](screenshots/en/add-watch.png)

![The list of watched pages](screenshots/en/sites.png)

![The form to edit a watch](screenshots/en/edit-watch.png)

![The Status tab](screenshots/en/status.png)

## Settings

The popup has the tabs Status, Sites, Notifications, Settings, Monitoring, About.
**Settings** has the theme and the switches for monitoring, the alert notification and sound. The interval and compare mode belong to each watch.
**Export settings** and **Import settings** use one JSON file; the watch list is not part of it.

![The Settings tab](screenshots/en/settings.png)

The **Notifications** tab has one switch for each kind of alert: change, missing element and failed check. All are on by default.

![The Notifications tab](screenshots/en/notifications.png)

## Monitoring

The **Monitoring** tab has the log (level, file size, files to keep, retention, copy diagnostic info) and one chart of
resources with live, 1 h, 24 h and 7 d ranges. Its code is loaded only when the tab is opened.
The **Monitoring** switch (also on Settings) stops sampling and history writes; the history and the log are kept.

- Memory is the JavaScript memory of the open window only, not of the background worker.
- Disk used is the browser estimate of the stored data. Browsers give extensions no CPU or disk I/O figures.
- History is recorded after the tab is opened, while the window stays open.
- There is no log folder or config folder.

![The Monitoring tab](screenshots/en/monitoring.png)

## Language and updates

![The About tab](screenshots/en/about.png)

**About** has the language list, **Import language** and the update check.

The extension only checks for updates: nothing is downloaded or installed by itself, and no notification is shown.

- **When:** on first opening the **About** tab, with **Automatic check** on (the default), and with **Check now**. There is no background check.
- **What is sent:** one request to the public GitHub releases API (`api.github.com`), without token or cookies. As with any web request, GitHub sees the IP address.
- **Result:** a newer version is named in the tab, and **Get update** opens the releases page on GitHub. With no newer version, the button reads **Up to date**.
- **Switch off:** **About** > **Updates** > **Automatic check**. **Check now** keeps working.
- **To update:** download the new zip, replace the files in the same folder and reload the extension on the extensions page. Keeping the same folder keeps settings and data.

## Add a language

1. In **About**, click **Export English**. It saves `en.json`, the reference file, with every key of `locales/en.json`.
2. Set `_code` (such as `fr` or `x-mine`) and `_name` (the name shown in the list), and translate the other texts.
   Keep every key and add none. No text may be empty.
3. In **About**, click **Import language** and select the file.

The file is limited to 1 MB and kept in the storage of the extension. A new code adds a language. The file name is free;
a file without `_code` is named after the code, such as `fr.json`.

Translations can be sent through Issues.

## Report a problem

**About** has **Report a problem**. The preview is exactly what leaves: addresses, paths, e-mail addresses, keys and similar
data are removed. **Save report as zip** downloads it, **Copy to clipboard** copies it, and **Open GitHub issue** opens a new
issue with type and description filled in; attach the zip there. After an unexpected error, the next start shows the form once.

No data is collected or sent without an explicit click: no telemetry, no background or automatic upload. The exceptions are
what is set up in the extension (the watched pages are opened on their schedule) and the update check, which can be switched off.

**Logs** takes the last session (since the browser started), the last 24 hours (default) or the last 7 days, up to 2 MB of log text. **Add file...**
attaches screenshots or other files chosen by hand (at most 5 files and 10 MB in total; unsafe names are refused). Their names are cleaned, but
their content is **not redacted**; they go only into the zip.

![The Report a problem form](screenshots/en/report.png)

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](../LICENSE).
