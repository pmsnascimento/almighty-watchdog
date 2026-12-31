# Almighty Watchdog: store listing

## Summary

Pick an element on a web page and get a notification and a sound when it changes. No more refreshing by hand.

## Description

Waiting for a price to drop, an item to be back in stock or a status page to turn green? Checking by hand takes time, and the change is still easy to miss. Watchdog opens the page on a schedule, compares the one chosen element and raises an alert when it changes.

Features

- Pick the element with the mouse.
- Compare it as text, or as the first number in it.
- Check from every minute to once every 24 hours, set for each watch.
- A notification and a short beep for a change, a missing element or a failed check. Each kind can be switched off.
- Edit, pause, check now or remove each watch.
- Pages behind a login work, because each check uses the existing browser session.
- English and European Portuguese. Other languages can be imported from a file.

Good to know

- The browser must be running.
- Each check opens the page in a background tab and closes it afterwards.
- Elements inside frames from another site, or inside a closed shadow DOM, cannot be watched.

Privacy

- No analytics and no account.
- The watch list (page address, element, name and last value) stays in the browser.
- The log holds event names and watch numbers only, never page text or addresses.
- The network is used to open the watched pages and to check for a new version. The version check asks the public GitHub releases API when the About tab is opened (it can be switched off) or with Check now, and sends no token or cookies. It only checks: nothing is downloaded or installed by itself. The switch is About > Updates > Automatic check.
- A problem report leaves only when the user sends it. Addresses, paths, e-mail addresses and keys are removed from its text and a preview comes first. Attached files are not changed.

## Permissions justification

### storage

Keeps the watch list, the element being added and the notification switches in the browser.

### alarms

Wakes the extension up at the time of the next check. With nothing to watch there is no alarm.

### notifications

Shows the alert when a watched element changes, goes missing or cannot be checked.

### offscreen

Plays the alert beep. The background part of an extension cannot play audio by itself.

### scripting

Adds the element picker to the current page on a press of the add button, and reads the text of the watched element in the page opened for a check.

### activeTab

Gives access to the current tab only after the extension is opened and the add button is pressed, so the element can be picked.

### Optional host permissions (http://*/*, https://*/*)

Needed to open and read a watched page later, without a click. Nothing is granted at install: the browser asks for one site at a time, when a watch is added for it. Any web page can be watched, so the pattern has to cover any site.

## What's new

### 0.9.3

- Damaged stored data no longer stops checks, the popup, the log or the problem report.
- Picking an element on a page that does not allow it shows a message.
- The update check gives up after 10 seconds.
- The problem report also removes values written as senha or palavra-chave.

### 0.9.2

- The European Portuguese texts use impersonal wording.

### 0.9.1

- New Status tab with the current state, counters and summary tiles.
- New Notifications tab: each kind of alert can be switched off.
- Better number fields, with their own buttons, mouse wheel and arrow keys.
- Same size buttons, switches for on/off options and updated colours and tooltips.
- The About tab has one link to the other apps.
