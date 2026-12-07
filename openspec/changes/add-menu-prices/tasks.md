# Tasks

## 1. Collect data

- [x] 1.1 Get the item names, short descriptions and TL prices from the owner; verify the list is written down in the task notes before editing

## 2. Implement

- [x] 2.1 Update the `#menu` section in `index.html` with the items and prices and remove the call-for-prices note; verify with `grep` that every item and price appears
- [x] 2.2 Add `hasMenu` `MenuItem` entries with `offers` to the JSON-LD; verify with a script that names and prices equal the visible menu
- [x] 2.3 Commit, push and wait for Pages; verify the live page shows the prices and Lighthouse stays at 90 or higher
