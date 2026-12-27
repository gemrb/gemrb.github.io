---
title: LoadWindow
module: GemRB
---

**Prototype:** GemRB.LoadWindow (WindowID, windowPack[, position])

**Description:** Returns a Window from the specified window pack.
The window won't be displayed.

**Parameters:**
  * a window ID, see the .chu file specification
  * windowPack: which window pack (.chu) to take the window from
  * position: where to place it on screen (defaults to WINDOW_CENTER, see GUIDefines.py)

**Return value:** GWindow

**See also:** [Window_GetControl](Window_GetControl.md), [Window_ShowModal](Window_ShowModal.md)
