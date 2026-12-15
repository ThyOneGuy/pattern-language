# 2. Semantic zoom

**Group:** interface. **Sits in:** [Holotable](01-holotable.md). **Completed by:** [Overview first](03-overview-first.md), [One question per level](04-one-question-per-level.md), [Object constancy](05-object-constancy.md).

**Problem.** The user needs to move between the whole and its parts without losing their place, and every page load or jump between screens adds resistance.

**Evidence.** Zoomable user interfaces: Pad (Perlin and Fox, 1993), Pad++ (Bederson and Hollan, 1994), ZoomWorld (Raskin, *The Humane Interface*, 2000). Semantic zoom changes what a thing shows as the user nears it, not only its size.

**Therefore:** one continuous space with no page loads. Zooming in moves down a level and zooming out moves up one. As the user nears a thing it shows more of itself: a group becomes its members, a member its parts.

**Check.** Every level is reached by zooming in the same space. The page never reloads, and no level opens as a new page.
