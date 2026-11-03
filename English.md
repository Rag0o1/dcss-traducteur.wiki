**English** · [[Home]] (Français)

# DCSS Traducteur — about this project

A community **French translation of Dungeon Crawl Stone Soup** (DCSS) for the WebTiles version, designed to follow every game version, delivered as a browser extension (Firefox, Chrome, Edge, Brave, Opera, Vivaldi…).

* **It translates in your browser**, using local dictionaries. It sends nothing to anyone. There is no API and no account.
* **The game itself is unchanged.** The server still sends English; the extension replaces the text on screen with French (menus, messages, monsters, items, spells, gods, descriptions…).
* **Everything is plain text.** The dictionaries are simple `"English text": "French text"` files that anyone can fix or complete, even without programming.
* **The engine is reusable** for another language or another game version: all translations are also exported as plain text files in the repository (`export/`).

## Install
Download the latest zip from the [releases page](https://github.com/Rag0o1/dcss-traducteur/releases), unzip it, then load it as a temporary/unpacked extension in your browser. The step-by-step guide per browser is on the French page [[Installation]] (the commands and menu names are easy to follow even if you do not read French).

## Help
* Play, then press `F12` → Console and run `copy(JSON.parse(document.documentElement.dataset.dcssTextesNonTraduits || "[]").join("\n"))` to copy every text that is still in English. Paste the list in an [issue](https://github.com/Rag0o1/dcss-traducteur/issues).
* Fix or add a translation, then open a pull request.
* Want another language? Fork the repository; the guide is [[Outils et nouvelles versions]] (French) and the comments in the code are in French, but the structure is simple.

The project documentation is written in French, because the target audience is French-speaking players.
