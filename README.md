# Moshbit

Moshbit is a proposed mobile app for the Moshbit music group. This repository currently contains planning notes only. There is no installable build yet.

## First workflow to validate

Can a performer quickly find the next song when the set changes during a show?

The following is a proposed rehearsal exercise. The group still needs to confirm that it reflects how they work.

1. Prepare a three-song set using fictional titles, in the order Sunrise, Echo, Finale.
2. Mark Sunrise as the current song. The performer should see Echo next.
3. Swap the two remaining songs while Sunrise is still playing. The performer should now see Finale next, with Sunrise still marked as current.
4. Advance to Finale, then Echo. The final screen should indicate that the set has ended.

## What to check at rehearsal

| Situation | Proposed behaviour |
| --- | --- |
| The set is empty | Show that no songs have been added. |
| A song appears twice | Keep each occurrence separate so moving one leaves the other in place. |
| A change arrives mid-song | Keep the current song visible and make the updated order clear. |

## Rehearsal drill: one phone goes offline

Use two phones or two paper setlists. Both start with Sunrise playing and Echo next. This drill tests how the group handles conflicting information without assuming that the app is already built.

1. Keep phone A connected. Take phone B offline before the running order changes.
2. On A, move Finale ahead of Echo. On B, keep the last known order visible.
3. Ask each performer, separately, which song comes next and how they know.
4. Reconnect B while Sunrise is still playing. Compare the two displays before advancing the set.

### Proposed offline cue

While disconnected, phone B labels Echo as the last known next song.

### Pass criteria

- The performer on B can tell that its running order may be out of date.
- The group agrees on the next song before Sunrise ends.
- After reconnection, both phones show Sunrise as current and Finale as next. Neither phone advances automatically.

Record any conflicting cues and how long it took to resolve them. If the performers disagree, revise the cue and repeat the drill.

## Decisions before implementation

- Who can change the running order during a performance?
- How do performers find out that the order changed?
- If a phone loses connectivity, what information should the performer still be able to rely on?

A useful rehearsal note describes who made a change, what the performer saw and how the group confirmed the next song. Use fictional song titles and omit private event details.
