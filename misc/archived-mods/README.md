# My Windhawk Mods
My collection of Windhawk mods for tweaking the behaviours and UI of Microsoft
Windows and various apps.

## Archived mods

* [Transparent Idle Desktop Icons](#transparent-idle-desktop-icons)

---

## Transparent Idle Desktop Icons
[C++ source code](/misc/archived-mods/transparent-idle-desktop-icons.wh.cpp)

Makes desktop icons semi-transparent when they are not actively being interacted
with. When the mouse hovers over the desktop area, the icons will instantly
restore to full opacity. After the cursor leaves the desktop or remains idle
for the configured duration, the icons fade back to the custom opacity level.

![](/screenshots/transparent-idle-desktop-icons.png)

### ⚠️ Important note ⚠️
This mod has a known incompatibility with the
"[Desktop Live Overlay](https://windhawk.net/mods/desktop-live-overlay)" mod.
Running both mods simultaneously will cause the wallpaper to turn completely
black when interacting with the desktop, or artificially darken when idle. For
the best experience, it is highly recommended to use only one of these mods at a
time.
