# Known Edits
- `app/cards.json` 
  - Unit, Tech, and Enemy cards
  - Note: Not enough to add cards on its own, but can edit stats of existing cards here
  - Likely (not yet tested) spots for adding new cards are `app/data.json` or `app/loot_list_card.json`

- `app/code0.js`, line 131600, setnumber(5) 
  - Defect threshold, gain a defect after every X Megaship damage. 5 by default.
