# Score Procedure

Moved verbatim from SKILL.md in v3.0. Score mode grades a written forecast
against what published since its stamp. Slates are menus and carry no
probabilities, so they are measured by the Review in `slate.md`, never scored.

Run this whenever the tracker has advanced past an existing forecast's stamp.

1. Read the newest forecast file and its stamp.
2. Stage the current tracker. Take every row dated after the stamp, up to the
   forecast's N.
3. Mark each forecast row hit or miss. A hit is the tag appearing at least once;
   for house tags also compare predicted count against actual.
4. Compute hit rate **by band**. Calibration means the 70% band lands near 70%,
   so a band that comes in at 95% was under-confident and one at 30% was over-
   confident.
5. Report the misses that mattered and any topic that ran and appeared nowhere
   on the list. Those are the method's blind spots and the most useful output
   of the whole loop.
6. Carry the band corrections into the next forecast and say that you did.

