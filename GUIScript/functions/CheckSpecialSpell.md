---
title: CheckSpecialSpell
module: GemRB
---

**Prototype:** GemRB.CheckSpecialSpell (globalID, SpellResRef)

**Description:** Checks if an actor's spell is considered special (splspec.2da).

**Parameters:**
  * globalID - global or party ID of the actor to use
  * SpellResRef - spell resource to check

**Return value:** bitfield
  * 0 for normal ones
  * SP_IDENTIFY - any spell that cannot be cast from the menu
  * SP_SILENCE  - any spell that can be cast in silence
  * SP_SURGE    - any spell that cannot be cast during a wild surge
  * SP_REST     - any spell that is cast upon rest if memorized
  * SP_HEAL_ALL - any healing spell that is cast upon rest at more than one target (healing circle, mass cure)
  * SP_AREA     - any spell that requires their ability header targets changed to area (knock)
  * SP_DEAD     - any spell that can target dead actors despite its target type being 1 (pst)
  * SP_NOCLONE  - any spell that should not be copied to simulacra
