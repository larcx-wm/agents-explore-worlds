# Agents explore worlds

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Software agents or people wander an interactive generated world, find where it breaks its own rules or forgets, and return a replay.

## Has anyone done it?
Nearly. Papers already do this for world models, and companies such as ManaMind and modl.ai sell AI agents that explore ordinary games and report bugs, but no company was found selling that exploration for generated worlds.

## What is still missing
Free exploration without set goals, a trustworthy automatic judge, exact replays, and any sign of a paying lab. I could not open World Model Arena (warena.ai), which returned an error again. One search for human-rating firms offering this found none, which is weak evidence. I did not check whether the released code works or whether game-testing companies already do this privately.

## The simplest thing people would do instead
Run the free public tests on each version (PlayWorld, WorldProbe, and the memory tests WRBench and WorldMemBench) and have staff play with the model and file bugs.

## How it could be tested
Needs a rented GPU. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
