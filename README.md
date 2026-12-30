# Cursor Finder

Free tools and guides for Windows that help people with low vision find things on the screen. Each one draws a ring or spotlight around something when you tap a key: the text cursor, the current search match or the mouse pointer.

## Disclaimer

This software is provided free of charge, "as is", without warranty of any kind, express or implied. That includes any warranty that it is fit for a particular purpose or free of errors. You use it at your own risk. It may miss or mark the wrong place, so don't rely on it where a mistake could cause injury or serious loss. To the fullest extent the law allows, the author accepts no liability for any loss or damage arising from its use. Nothing here excludes liability that can't legally be excluded. See the MIT License.

## What's in this repo

| File | What it's for |
| --- | --- |
| [CaretFinder.ahk](CaretFinder.ahk) | **Caret Finder** (beta). Double-tap the left Shift key to circle the text cursor where you're typing. |
| [CaretFinder_Manual.html](CaretFinder_Manual.html) | Manual for Caret Finder: how to install, use and configure it, and the programs it's known to work in. |
| [CaretFinder.ico](CaretFinder.ico) | Caret Finder's system tray icon. |
| [HighlightFinder.ahk](HighlightFinder.ahk) | **Highlight Finder** (alpha). After searching with Find (Ctrl+F), double-tap the right Shift key to circle the current match. |
| [HighlightFinder_Manual.html](HighlightFinder_Manual.html) | Manual for Highlight Finder: how to install, use and configure it, and the programs it's known to work in. |
| [HighlightFinder.ico](HighlightFinder.ico) | Highlight Finder's system tray icon. |
| [MousePointerFinder_Manual.html](MousePointerFinder_Manual.html) | Guide to finding the mouse pointer with tools from Microsoft: the built-in Windows Ctrl setting and PowerToys Find My Mouse. There's no script for this one. |

Each `.ico` file must be in the same folder as its `.ahk` script.

## What you need

- Windows 10 or Windows 11.
- [AutoHotkey v2](https://www.autohotkey.com/) (free), to run the `.ahk` scripts. Neither script needs administrator rights.
- The mouse pointer guide needs no AutoHotkey, only Windows and optionally [Microsoft PowerToys](https://github.com/microsoft/PowerToys).

## Reading the manuals

The manuals are HTML pages. GitHub shows their source code rather than the page itself, so download the file and open it in your web browser.

## Status

Caret Finder is beta and Highlight Finder is alpha. Both are still being tested, may not work in every program, and their settings may change between versions. Each manual lists the programs where they're known to work.

## Licence

Released under the [MIT License](LICENSE).
