# Storm Runner: Design Log

Final design calls for the Greenlight Review go/kill vote on Thursday 3 December 2026. Units: metres (m), metres per second (m/s), seconds (s), measured from the start of the run.

## Decisions

**DC-01: The runner never stops and runs at 7–9 m/s.**
With no input, the runner moves forward at a steady speed in that range.
Source: "never stops," and "Runner speed."

**DC-02: Three fixed lanes, one key or thumb per lane change.**
The runner snaps left or right between three set lanes. Each press moves them one lane.
Source: "The player," "Fixed lanes," and "one key or one thumb."

**DC-03: The storm starts 20–30 m behind and fills the back of the screen from the first frame.**
The storm is drawn as a wall across the back of the screen, so its distance is always visible.
Source: "Starting gap to storm," opening item 2, and "wall filling."

**DC-04: The storm starts at 5–6 m/s and rises steadily to 8.5–10 m/s at 90 seconds, with no sudden jumps.**
Source: "Storm speed at start," "Storm speed at 90 seconds," and "Storm speed-up."

**DC-05: A debris hit does not slow the storm, so the storm keeps its pace and closes the gap.**
After a hit, the runner loses ground while the storm carries on, so the gap shrinks.
Source: "does the storm keep its pace," and the pick "storm gets closer."

**DC-06: A burst moves the runner 6–10 m forward.**
Source: "Burst distance" and "The core move."

**DC-07: A burst cannot be used again for 4–6 seconds, shown by a simple timer.**
Source: "Burst cooldown, if cooldown is chosen," and the pick "simple timer cooldown."

**DC-08: No tutorial text appears in the first 10 seconds.**
The player sees the storm, meets debris, and finds the burst through play.
Source: "The opening should teach itself," and opening items 1–4.

**DC-09: Debris is 25–35 m apart at the start and tightens to 12–18 m by 90 seconds.**
Source: "Debris spacing at start" and "Debris spacing at 90 seconds."

**DC-10: A debris hit drops the runner to half speed for 0.75–1.25 seconds.**
Source: "Ground lost on a debris hit" and "Hitting one costs the runner ground."

**DC-11: Reaching the shelter at about 90 seconds wins the run, and being caught by the storm loses it.**
Source: "Winning and losing."

**DC-12: Score is 1 point per metre run, and restarting is instant with no menu.**
Source: "Score" and "Restarting should be instant."

## Changes from the first draft

DC-05 was rewritten. The first draft had no call about what happens to the storm after a debris hit. Your pick "storm gets closer" turned that open question into a decision, so DC-05 now says the storm keeps its pace. The storm speed ramp that used to sit there moved into DC-04. No calls were cut.
