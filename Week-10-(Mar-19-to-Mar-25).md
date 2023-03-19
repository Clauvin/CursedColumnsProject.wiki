# Week 10

## Mar 19

Pause visual indication and tests. Ok then...

Forgot that UI needs a lot of more to work than just Text objects. Right, fixed that.

Ok, tests added. Problem now is... right, how the hell do I do the checks for elimination?

Basically, the abstracted and simplified code would be like this:

* Check if each block have blocks adjacent to it, making horizontal, diagonal or vertical lines.
* If it does, remove those lines.
* Apply gravity on the blocks.

*Thinking*

* Initialize MatchSet arrays, one for each common block color;
* Check each non-impassable tile: on each impassable tile... {
* If tile is common, go deep horizontally, verrtically and diagonally and check if it has adjacencies of the same color, until it does not - if it has at least one, check if it has been counted already on the MatchSets of the same color and direction;
* Store the blocks it found as part of a new MatchSet, with the coordinates and its color, inside a MatchSet array of MatchSets of the same color;
* Remove all tiles of the MatchSets;
* Apply gravity on the remaining blocks;

This... should work? Have to test it, will do it later today.

**Time Programming:** 2 hours 45 minutes.
**Procrastination:** 0 minutes.