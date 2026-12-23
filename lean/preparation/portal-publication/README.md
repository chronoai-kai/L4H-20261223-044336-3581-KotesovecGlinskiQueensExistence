# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Nonattacking queens on every Gliński hexagon of side at least twelve

## Original statement

    Take a regular hexagonal board with $n$ cells on each side. Use integer triples $(x,y,z)$ with
    $$x+y+z=0,\qquad \max(|x|,|y|,|z|)<n.$$
    In Gliński’s chess a queen moves along the three rook axes or the three bishop axes. Thus a set of cells is nonattacking if, for each of
    $$x,\quad y,\quad z,\quad x-y,\quad y-z,\quad z-x,$$
    the values of that expression on the occupied cells are pairwise distinct.
    
    Let $a(n)$ count the sets of $2n-1$ such cells. Count different sets separately, even when a rotation or reflection takes one to the other.
    
    Is $a(n)>0$ for every integer $n\ge12$? In other words, can one place $2n-1$ mutually nonattacking queens on every such board?

## Source or original work

    Vaclav Kotesovec posed this conjecture in revision thirteen of OEIS A309746 on September 6, 2019. His two plates exhibit placements for all side lengths from twelve to twenty.

## Definitions and assumptions

    The side length $n$ is a positive integer. Each queen occupies a distinct cell and the board contains no other pieces.
