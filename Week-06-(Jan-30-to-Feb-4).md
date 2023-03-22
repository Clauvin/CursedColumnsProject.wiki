# Week 6

## Jan 31, 2023 

After a side project took some extra time, back to here.

Added more tests to BlockMover, and now time to make Addressables work.

Let's see if this work: https://learn.microsoft.com/en-us/visualstudio/install/update-visual-studio?view=vs-2022

Installing takes a while. A good while :/

And it did not work.

Time to do the solution at: https://www.reddit.com/r/unity/comments/u9oy4r/error_cs0234_and_error_cs0246/

Did not work.

Fixed. There was an Assembly at the Script folder, that did not reference the Addressables, or ResourceManager. Adding references to both DLLs fixed it.

Addressables are finally being loaded.

Right, they aren't. Anyway, have to create tests and fix what's broken when I continue.

**Time Programming:** 6 hours 50 minutes.
**Procrastination:** 15 minutes.