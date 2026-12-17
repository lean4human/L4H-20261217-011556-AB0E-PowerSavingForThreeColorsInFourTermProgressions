# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    A fixed power saving for colorings that give every four-term progression at least three colors

## Original statement

    For a positive integer $N$, let $h(N)$ be the least $k$ for which $\{1,\ldots,N\}$ admits a coloring with at most $k$ colors such that every four-term arithmetic progression in the interval uses at least three distinct colors.
    
    Do there exist real constants $\varepsilon>0$ and $C>0$ such that $h(N)\le C N^{1-\varepsilon}$ for all sufficiently large $N$?

## Source or original work

    Zach Hunter, MathOverflow question 410808, final paragraph, 15 December 2021. Hunter proposed a fixed power saving for the color threshold in Erdős Problem 160.

## Definitions and assumptions

    A progression is $a,a+d,a+2d,a+3d$, with integers $a,d$ satisfying $1\le a$, $d>0$ and $a+3d\le N$. The color condition is imposed on every such pair $(a,d)$.
