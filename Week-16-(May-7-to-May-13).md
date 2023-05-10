# Week 16

## May 9

After a good reminder that I have bigger responsibilities than this project... ok.

Time to improve the UI.

My big problem so far is making sure that the UI and the blocks don't end up too close of each other, depending of the resolution but hang on. How games deal with that problem in general? And apps, by the way?

1 - Fixed resolutions. So the interfaces are ALWAYS at the same position, relative with the rest;
2 - The whole screen would become smaller or bigger, but keeping the same resolution;
3 - The UI would move UP to a certain point.

...breaking down my problem in small pieces, I have two problems.

Problem 1: the blocks move as they should if the screen is stretched and compressed horizontally, but they also get smaller if the screen is stretched and compressed vertically.

Problem 2: ok, we have three options from Unity on the table.
- Constant Pixel Style: fixed and constant, not matter the stretching.
- Scale with Screen Size: changes horizontall but not vertically.
- Constant Physical Size: bigger than Constant Pixel Stype, but constant.

Ok, let's work then to make the screen work as Labyrinth of Galleria - it fully changes its scale when the resolution is changed.

Will do that... tomorrow.

**Time Working:** 30 minutes;
**Procrastinating:** 30 minutes.