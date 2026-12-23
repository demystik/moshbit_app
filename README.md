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

## Decisions before implementation

- Who can change the running order during a performance?
- How do performers find out that the order changed?
- If a phone loses connectivity, what information should the performer still be able to rely on?

A useful rehearsal note describes who made a change, what the performer saw and how the group confirmed the next song. Use fictional song titles and omit private event details.
