# Week 4

## Jan 3, 2022

Will have to compensate what I did not program at last Monday, but oh well.

First thing: have one place where everyone wanting to interact with the Tilemap references it instead of storing the same variable everytime. This should avoid problems... instead that in a certain way I'm already doing that: BlockMover receives the tilemap and passes the reference to the other Block classes, so let's keep it as it is, by now.