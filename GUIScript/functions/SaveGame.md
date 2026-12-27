---
title: SaveGame
module: GemRB
---

**Prototype:** GemRB.SaveGame (savegame, description[, version, preview])
**Prototype:** GemRB.SaveGame (position[, version, preview])

**Description:** Saves the current game. If version is given, it will save 
to a specific SAV version.

**Parameters:**
  * position - the saved game's index; 0 and 1 are reserved
  * savegame - a save game python object (GetSaveGames)
  * description - the string that will also appear in the filename
  * version - an optional SAV version override
  * preview - an optional GSprite2D with an area screenshot

**Return value:** 0 on success

**Examples:** 

    GemRB.SaveGame (10, 'After meeting Dhall')

**See also:** [LoadGame](LoadGame.md), [SaveCharacter](SaveCharacter.md), [GetGamePreview](GetGamePreview.md)
