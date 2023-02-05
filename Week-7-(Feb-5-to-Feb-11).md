# Week 7

## Feb 5

Time to figure out why Addressables aren't loading properly. Ok, the reason is simple, Addressables are loaded assynchronously. Which means that I have to set them to be loaded, then wait until they are, and then do the rest.

And now the tile system works :D But it's drawn wrong. -_-