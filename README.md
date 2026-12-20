# Tomify YouTube

A Manifest V3 browser extension that decorates YouTube thumbnails with a randomly chosen face image and prefixes titles with "Thomas REACTS to ". The overlays disappear on mouse hover.

## Install locally

1. Open chrome://extensions (or edge://extensions in Edge).
2. Enable Developer mode and select Load unpacked.
3. Select this repository folder containing manifest.json.
4. Open YouTube and refresh the page. Scroll to load more thumbnails; the MutationObserver decorates new elements.
5. Toggle the extension off and reload YouTube to undo the presentation changes.

## Customize

In content.js, faces is the source image URL list and styles contains four possible corner positions. To use your own permitted image, replace a URL in faces with an accessible image URL. Reload the extension and YouTube. To change the title prefix, edit prependTitle().

The extension operates only on the /www.youtube.com/ URL match in manifest.json; it changes the DOM in your browser, not the original videos or titles. External face URLs may become unavailable. YouTube changes to thumbnail markup may break selectors. No build step or automated tests are configured; installation was not performed on the user's browser.
