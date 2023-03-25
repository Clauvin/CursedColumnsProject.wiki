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

## Still Mar 19

Testing the algorithm, manually. It seems to work, but dynamic programming looks like a better answer here - or at least, a way - dynamic or otherwise - to make the code pass faster through already checked blocks.

Ok, definitively we can make it better. Maybe... ok, this is a bit insane buuut... you know what? Memory is not a problem, usually. Processing is. So let's spend three extra Tilemaps on each game scene match check: one for verticals, one for horizontal and one for diagonals. If I'm using those extra Tilemaps to cut down blocks already seen for specific cases, I can speed up the process.

And that's it for today. Some would say that yeah, I'm optimizing something that I could optimize later, but this is going to be done a lot, so yeah, some optimization here is important.

**Time Programming:** 30 min.
**Procrastination:** 0 minutes.

## Mar 22

Well, it has been a very atypical day - I planned to use the day to program but... yeah, figures. At least I adjusted the wiki pages. Also, I will need two extra tilesets for diagonals instead of one.

Tomorrow, I will program by morning for sure.

## Mar 23

Right, time to iterate on the match check code... and yeah, I will need a proper class for this.

Part of it, done. The code already returns MatchSets. Still have to add code regarding the tilesets and to store the matchsets. Maybe will be able to do it today.

**Time Programming:** 2 hours.
**Procrastination:** 0 minutes.

## Still Mar 23

Back to it. Aaaaaaaaaaaaaaaand it seems that I don't have an easy way to just copy the tilemaps... so I will have to check on this tomorrow. Maybe I could instead add tiles to the check tilemaps and check if they ARE there, if they are, stop?

Nice, calling a new Tilemap() does NOT create a new Tilemap. .-. TOMORROW IS A NEW DAY, when I will fix this bug.

**Time Programming:** 1 hour 30 minutes.
**Procrastination:** 15 minutes.

## Mar 25

Let's fix the Tilemap bug? Let's. The solution is to not create the new Tilemaps by code, but to have them stored at start.

Ok, code fixed - I'm getting the matches, without any issues. So, next step? Writing tests for the whole thing.

But... I'm sleepy, and I always remember myself: programming when sleepy is a recipe to add bugs to your code. So, that's it for today. Tomorrow: a lot of tests for BlockMatchChecker (not hard to do, basically test functions, test checks with a preset tileset, etc).

**Time Programming:** 1 hour.
**Procrastination:** 15 minutes.