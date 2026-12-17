# Firefox-SL v1.6.2

**Updated for the Nova design in Firefox 162 · Optimized for Firefox 162.**

A Safari-like Firefox theme for macOS, with translucent toolbars and menus.

<p align="center">
  <a href="Screens/Main-Window.png"><img src="Screens/Main-Window.png" alt="Firefox-SL main window" width="32%"></a>
  <a href="Screens/URL-Bar.png"><img src="Screens/URL-Bar.png" alt="Firefox-SL URL bar" width="32%"></a>
  <a href="Screens/Download-Box.png"><img src="Screens/Download-Box.png" alt="Firefox-SL download box" width="32%"></a>
</p>

## Install

1. Download and extract [Firefox-SL-v1.6.2.zip](https://github.com/IzsakiRobi/Firefox-SL/releases/download/v1.6.2/Firefox-SL-v1.6.2.zip).
2. In `about:profiles`, open the active profile's **Root Directory** using **Show in Finder**.
3. Quit Firefox, back up any existing `chrome` folder, then copy the extracted `chrome` folder into the profile root.
4. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`. Nova can no longer be turned off in Firefox 162, so `browser.nova.enabled` is not needed anymore.
5. For the translucent, frosted window like in Safari, set also `browser.tabs.allow_transparent_browser` to `true`, so the pages can be see-through, and set `widget.macos.sidebar-blend-mode.behind-window` to `true` (create it as Boolean if it is missing), so the desktop shows through the window, not only the window own content.
6. Fully restart Firefox.

The Home page's Nova design can remain enabled with `browser.newtabpage.activity-stream.nova.enabled` set to `true`.

To disable content appearing under the translucent toolbar, create the Boolean preference `sl.content-under-toolbar.disabled` in `about:config` and set it to `true`, then restart Firefox.

To make the page scrollbar start below the toolbar too, create the Boolean preference `sl.content-scrollbar-offset` in `about:config` and set it to `true`, then restart Firefox. With this the page body scrolls instead of the whole page, so some sites can behave little different (scroll restore, infinite scroll, anchor links). Also the content not slide anymore under the translucent toolbar, it is cut at the toolbar edge, so you lose the see-through effect, it is one or the other.
