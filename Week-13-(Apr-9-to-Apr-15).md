# Week 13

## April 10

Onwards.

Polished the player input, but there's more to do in that direction.

**Time Working:** 2 hours;
**Procastinating:** 0 minutes.

## April 14

And let's go onwards... well. More polishment to the player input... the time between a player controlled block set touching the ground and a next block showing up should be fixed, instead of being in practice, random - as it is, this is leading to blocks falling when they shouldn't.

Hm, also, sending a block down is NOT automatically making it activate the match checker... in other games this would make sense... in fact if I go with anomalous block configurations, this could work... hm. Ok, it's a feature, let it stay.

Back to fixing random gravity checks. Ok, done - while we still have some time discrepancy when a block shows up, now the player can't accidentally make blocks fall down all the way. More playing for tests.

The discrepancy will be fixed later.

Next: raise of difficulty... after some minutes. But basically the idea here is to increase the game speed - I won't be adding the cursed blocks, at least by now. Let's see.

*facepalm* Great, I forgot where I left the game bible. -_-

Right, so. -__________________- Let's make something simple by now...

And ok, values are in, tomorrow I'm going to make them be properly used (and refactor the code a bit).

**Time Working:** 3 hours;
**Procastinating:** 15 minutes.

## April 15

Ok, difficulty system is in but... I found a very weird bug where delayAfterMatchDiffValues starts with 11 values but then is initialized to 12 values?

Right, fixed, it was a typo. Things to fix:

* Have to add an difficulty UI;
* I shouldn't set up update checks for player inputs randomly, I should give one to the player and THEN start the delay count;
* I REALLY should stop using static variables for the DataManager.

Added the difficulty UI, and fixed some bugs regarding it.

Now, the update checks - horizontal and vertical movement solved, now have to fix the cycling. Should do this tomorrow.

**Time Working:** 3 hours;
**Procastinating:** 22 minutes.