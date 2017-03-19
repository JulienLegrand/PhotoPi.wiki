# How to use

## Configuration
Edit the config.py file to change settings (ie. resolution, path to media, etc.).
The result is not guaranted for all combinations.

## Change behavior
I've done many tests to find fun behaviors.
All these tests are called "sequences".
There are 3 at this times :
- sequencePhoto
- sequenceStopMotion
- sequenceVideo

It's materialized in code with 3 python files 'sequenceXXX.py'.
Sequences can be set to action 1 or 2 in the 'main.py' file.
Just call 'sequenceXXX.Start()' in the right place (it's not too difficult to find).

## Launch
just launch ./go.sh (with local or distant terminal).
- use key 1, left mouse button or GPIO switch (default pin #36) for action 1
- use key 2, right mouse button or GPIO switch (default pin #32) for action 2
- type Escape or Q to quit