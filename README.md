# Snapshot window finder

A small browser tool for **Snapshot**, a homebrew Magic: The Gathering format where every deck is built from four adjacent Standard-legal sets (a "window").

Pick a set and the tool shows every four-set window that contains it, each with a copyable card pool code and a link to that window's cards on Scryfall. It can also roll a random window for everyone to build from.

## Features

- **Window finder:** choose a set from the list, search box or dropdown, or step through sets with the Older and Newer buttons. Each window is drawn as a strip of four sets, newest on the left.
- **Random window:** rolls one of the 104 windows with equal odds. Each roll gets its own link, so you can send it to an opponent.
- **Copy and Scryfall links:** every window has a card pool code (such as `TOR-ODY-APC-7ED`) and a Scryfall search for its cards.
- **Shareable links:** the page address tracks the selected set or rolled window, such as `#WAR` or `#TOR-ODY-APC-7ED`.

## Which sets count

The list runs from Alpha/Beta/Unlimited (1993) to Strixhaven (2021), oldest first, in release order. A set counts if it was legal in Standard and sold in randomised booster packs.

- **Alpha, Beta and Unlimited** count as one set.
- **Chronicles** counts, as it was Standard legal.
- **Time Spiral** includes its Timeshifted cards.
- **Portal, Starter, Un-sets, Welcome Decks** and other products that skipped Standard or boosters are left out.

## Using it

There's nothing to install or build. Open `index.html` in any modern browser, or host the folder on any static host such as GitHub Pages.

The page needs an internet connection only for its web font (Google Fonts) and for the Scryfall links. It works without the font, falling back to Arial Narrow or Arial.

## Editing the set list

The sets live in one list near the top of the script in `index.html`, one per line, in release order:

```
CODE|Set name|Year
```

For example, `MRD|Mirrodin|2003`. The windows are worked out from this order, so adding, removing or reordering a line updates everything.

## Disclaimer

This is unofficial fan content, not approved or endorsed by Wizards of the Coast. Magic: The Gathering and its set names are property of Wizards of the Coast LLC. Card searches are provided by [Scryfall](https://scryfall.com).
