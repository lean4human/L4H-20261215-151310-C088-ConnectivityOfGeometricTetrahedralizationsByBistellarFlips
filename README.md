# Connectivity of tetrahedralizations by flips in three dimensions

## Original statement

For every finite set of at least four points in three-dimensional real space with no four coplanar, is the graph of its full geometric tetrahedralizations connected under flips that replace two tetrahedra by three or three by two within a convex triangular bipyramid?

## Source or original work

The Open Problems Project attributes the question to Herbert Edelsbrunner, Franco P. Preparata and Douglas B. West in 1990 and to Barry Joe in 1991. Joseph O’Rourke and Erik Demaine maintained the entry.

## Definitions and assumptions

A tetrahedralization covers the convex hull, uses exactly the given points, and meets face to face. Every intermediate tetrahedralization uses those same points in their original positions. A flip exchanges the pair sharing the base triangle and the triple sharing the edge joining the apices, leaving the rest unchanged.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Flip Graph Connectivity in 3D

https://raw.githubusercontent.com/edemaine/topp/f351b28cdf824f3863ab526ae230303789cee27f/Problems/P.000028

File SHA-256: f60c19d8df0bb37a7ac758ab8d2742fa5ebc7268b75f074bb4048b64f18d0f45

Problem 28, Statement and Status/Conjectures

Is the \emph{flip graph} connected for general-position points in $\R^3$?
Given a set of $n$ points in $\R^3$,
the flip graph has a node
for each tetrahedralization of the set.
Two nodes are connected by an arc if there is a 2-to-3 or 3-to-2
``bistellar flip'' of tetrahedra between the two simplicial complexes.
In the plane, the flips correspond to convex quadrilateral diagonal switches;
in $\R^3$, a $5$-vertex convex polyhedron is ``flipped'' between two
of its tetrahedralizations.
