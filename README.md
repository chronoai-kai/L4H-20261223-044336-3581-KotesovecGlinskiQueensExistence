# Nonattacking queens on every Gliński hexagon of side at least twelve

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

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Nonattacking queens on a regular hexagon in Gliński’s chess

https://raw.githubusercontent.com/oeis/oeisdata/40ecb6c02197ffb0e02d362bfb872bcc77d8399b/seq/A309/A309746.seq

Paper 6b2b1fe3ca2843b0b39956cd / 3 / root

SHA-256: 219d0caaa22831e88ed28b2fbc2df0786f7d5e4b6d4b5546abb6966efbe01e6a

OEIS A309746, revision 16, lines 3 and 4, placement rule and positivity conjecture from side length twelve

%N A309746 Number of ways of placing 2*n-1 nonattacking queens on a hexagonal board with edge-length n in Glinski's hexagonal chess.
%C A309746 Conjecture: for n >= 12 is a(n) > 0. Proved for n <= 20. - _Vaclav Kotesovec_, Sep 06 2019
