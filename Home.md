Welcome to the algoprob wiki!


I keep design notes here.


Todo:

- Populate the database
- Citation support. Bibtex. So probably we have to move to pandoc? Or maybe we can still use python. (might need to change markdown engine)
- data structure support.
- reductions. Show the problem directly reduce to another problem. Should this be special? Some reductions are trivial. Maybe we can categorize algorithms that do nothing more than a trivial reduction.
- Problems are just function types, with some amount of decorations. Algorithms are functions that satisfy the type (and of course solves the problem). I should learn type theory to encode everything in an even nicer way.
- Maybe I should just learn Haskell and be super productive with it.

Thoughts:

The data for each problem has two layers
- The core information. Human readable.
- The computational information. Does not have to be that human readable. The point is to do extra computations, which could affect the presentation. 

The presentation should be possible with the computational layer completely removed. 