---
title: SetTimedEvent
module: GemRB
---

**Prototype:** GemRB.SetTimedEvent (FunctionName, rounds[, keep])

**Description:** Sets a timed event to be called by the Game object. If 
there is no game loaded, this command is ignored. If the game is unloaded, 
the event won't be called. There is only one timed event: a new one replaces 
the pending one, unless that one was set with keep.

**Parameters:** 
  * FunctionName - a python function object
  * rounds       - the delay with which the function should be called
  * keep         - if set, later calls are ignored until this event has run

**Return value:** N/A

**See also:** [Control_SetEvent](Control_SetEvent.md)

