# Do newer theorems stand on more mathematics?

Mathematics builds on itself. You need numbers before you can have fractions, and fractions before you can have calculus. So a theorem from 1950 should rest on a much taller stack of ideas than one from 1650. Right?

I thought so too. Then I measured it on 247 famous theorems, and **there's no such pattern**. When a theorem was discovered tells you almost nothing about how much mathematics you need to state it. Something else does, and I didn't see it coming.

## How do you measure how "deep" a theorem is?

Normally you can't. A textbook says "let X be a topological space" and trusts you to know what that means.

But there's a project called **mathlib**, where hundreds of thousands of theorems have been written in a programming language called **Lean**. Lean checks every step of a proof, so nothing can be left out. Every idea has to be defined using simpler ideas, all the way down to the basic rules of logic.

That means you can follow the chain. To understand "infinitely many primes", you need "prime", which needs "irreducible", which needs "unit", and so on. I call the length of the longest chain the theorem's **depth**:

- Euclid's theorem that there are infinitely many primes is **7** deep.
- Pythagoras' theorem is **38** deep. mathlib writes it using an angle, and an angle needs cosine, which needs a lot.

## How I built it

**Get the connections.** I wrote a small Lean program that goes through all of mathlib and writes down which definition uses which. That gives a giant **graph**: 797,867 dots joined by about 30 million arrows.

**Measure the depth.** The depth of something is 1 plus the depth of the deepest thing it uses. If you handle the simplest definitions first, you only need to visit each one once. In code:

```python
depth[x] = 1 + max(depth[y] for y in uses[x])     # 1 if x uses nothing
```

This works on any graph without loops. Computer scientists call it finding the longest path in a **directed acyclic graph**.

**Decide what counts.** mathlib is full of helper definitions that no mathematician would call an idea. I let those pass connections along without adding to the depth.

**Date the theorems.** I needed the year each theorem was first stated. An AI model suggested the dates, and I checked them against other sources. For 135 theorems I could look up the mathematician behind them, and 97% of those dates fall within that person's adult life.

## What I found

![Theorem depth against year of discovery, with no trend](figures/strata.png)

**The year doesn't matter.** I measured the link with a **rank correlation**, which is 1 if newer always means deeper, -1 if newer always means shallower, and 0 if there's no pattern. The result was -0.10, too close to zero to mean anything.

**The real numbers matter enormously.** Numbers like 3.14159..., which fill in the whole number line, seem basic. We use them at school. But building them properly from whole numbers takes a long time: in mathlib they sit 22 levels deep. Any theorem that mentions them starts from there.

So the theorems split into two groups. The ones that never touch the real numbers are at most 21 deep. The ones that do are at least 22 deep. That one yes-or-no question explains **78%** of the differences in depth. The year explains 0.3%.

![Theorems split into two groups, depending on whether they use the real numbers](figures/cliff.png)

**New ideas are often simple.** We tend to picture modern mathematics as the top of a tower. But a *category*, a very abstract idea from 1945, is only 3 deep. Mathematicians keep inventing fresh starting points that need almost nothing.

## Was it just this library?

Maybe the pattern says something about mathlib and not about mathematics. So I checked:

- **Two other libraries,** Metamath and HOL Light, which are built on completely different foundations. There was no trend with the year in either one.
- **Treating numbers as given,** the way a school textbook does. Still no trend.
- **Dates from Wikipedia** and a history website instead of mine. Still no trend.

There *is* one place where the "newer means deeper" pattern shows up, and it's the history of the library itself. The simple theorems were added to mathlib first and the deep ones later. That's a pattern in how people *write mathematics down*, not in how they discovered it.

## Try it yourself

There's an interactive version. Download the project and open [docs/index.html](docs/index.html) in your browser. Pick any theorem to see the full chain of ideas underneath it.

```bash
git clone https://github.com/ralegionc/strata-of-mathematics
cd strata-of-mathematics
pip install -r requirements.txt
python -m pytest tests
```

Redoing the measurements from scratch needs Lean and a copy of mathlib, which takes several gigabytes. The steps are in the technical write-up.

## What it can't tell you

- **Depth isn't difficulty.** A deep statement can be easy to use, and a shallow one can take centuries to prove. Fermat's Last Theorem is easy to state.
- **It depends on how things are written.** You could state Pythagoras without angles and get a smaller number. That's why I compared libraries.
- **Some of the split is built in.** If a theorem mentions the real numbers, it can't be shallower than they are. The surprise is that almost nothing *else* gets that deep.
- **The dates are approximate,** especially for old results.

## Finding your way around the code

| File | What it does |
|---|---|
| `lean/Extract.lean` | Writes down which definition uses which |
| `src/graph.py` | Builds the graph |
| `src/measures.py` | Calculates depth |
| `src/dating.py` | Checks the years |
| `src/analysis.py` | Looks for patterns |
| `src/metamath.py`, `src/hollight.py` | The other two libraries |

Start with `src/measures.py`. The main idea is only a few lines.

## Want the details?

The [technical write-up](docs/TECHNICAL.md) has every check, eleven follow-up tests and the results that surprised me.
