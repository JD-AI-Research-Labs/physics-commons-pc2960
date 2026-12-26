# Selection by the plaquette law

This completes the maximum-entropy classification. We continue to use a fixed sector and a common even period $m$ in every coordinate. The pattern of the uncovered sites refers to [§4 of the preceding argument](states.md).

## 1. Two copies over the same field

In the [binary representation](README.md) define for a scalar field $a$ the binary plaquette field
$$
 C(a)_\square=(a_e+a_{e'})(a_o+a_{o'})
$$
on the two diagonals of each elementary square, with $e,e'$ even and $o,o'$ odd. This is the sum modulo two of the four edge products $a_i a_j$. Thus a pair of scalar fields $a,b$ admits signs precisely when $C(a)=C(b)$. Indeed the mod-two edge sums $a_i a_j+b_i b_j$ then integrate along lattice paths independently of path, since any loop reduces by elementary square interchanges and backtracking. There are exactly two choices of signs, differing by a global flip. Lifting a periodic law with a fair choice between the two preserves its periods and adds zero entropy per site. The last fact also holds for arbitrary choices of signs because on a connected box they are determined up to one bit by the two fields there.

Let a periodic maximal law have scalar fields $(a,b)$ and common plaquette field $C$. Form $(a,a')$ from two independent samples conditional on $C$ of the first scalar field. Form $(b,b')$ likewise from the second. These laws retain the periods by uniqueness of conditional distributions up to null sets. Lift each with a fair choice of signs. **Both lifted laws are maximal**, and both give exactly the original plaquette law.

Here are entropy details. Use a vector of plaquette values with each lower corner as a single field coordinate. For any stationary-under-the-periods finite-alphabet pair $X,Y$, writing $h$ for per-site entropy,
$$
 \lim_{n\to\infty}\frac{H(X_{\Lambda_n}\mid Y_{\mathbb Z^d})}{|\Lambda_n|}
    =h(X,Y)-h(Y)
$$
on growing cubes. Conditioning on just $Y_{\Lambda_n}$ gives the upper bound. For the reverse inequality tile large cubes by blocks of a fixed side divisible by $m$. In bounding $H(X_{\Lambda_n}\mid Y_{\Lambda_n})$ above, use on each interior block the entropy conditional on the $Y$-values in that block and a fixed surrounding margin. Boundary errors are negligible. First take the cube limit, then let the margin tend to infinity. Thus the right side is at most the normalized conditional entropy for every such block, which gives the reverse inequality by taking growing blocks. Bounded incomplete boundary layers have negligible cost. A local deterministic factor adds zero entropy rate by a boundary-layer comparison.

Consequently
$$
 h(a,a')=2h(a)-h(C),\quad
 h(b,b')=2h(b)-h(C),\quad
 h(a,b)\le h(a)+h(b)-h(C).
$$
Use conditional independence given the whole field in the equalities and subadditivity in the inequality. The two lifted rates sum to at least $2h(a,b)=2h_*$. Neither can exceed $h_*$.

## 2. What a face would imply

Assume a periodic maximal law has a face as common pattern almost surely, as we may after conditioning on a positive-weight face component. By applying a target symmetry choose the face $a=0$ on even sites, $b=0$ on odd sites and zero signs as in (1). The common pattern transforms accordingly since the records use only common neighbors and inclusions.

In the first lifted law the averaged probability on even sites that the vector $(a,a')$ differs from $00$ is at most $4\epsilon_d$, where $\epsilon_d=e^{-cd/\log d}$ bounds the averaged membership error in [states.md](states.md). Indeed the sublattice average costs at most a factor two, and each coordinate has the original first-field marginal. For the other lift we have the same estimate on odd sites.

In each lift condition on the common pattern as before. On any component whose set of even colors contains a vector different from $00$, the averaged probability on even sites of seeing such a vector is at least
$$
 \tfrac18(1-4d\epsilon_d).
$$
In fact, when all neighbors obey that pattern the specified color is admissible and has conditional probability at least $1/8$ by the Gibbs property. The averaged union bound gives the displayed error. A pattern with all even colors of vector $00$ can only have a singleton there, since the two signs at the same vector are antipodal and have no common neighbor. This shows that the first lifted law has weight $1-O(\epsilon_d)$ on the vertex states fixed on even sites. The identical argument gives weight $1-O(\epsilon_d)$ on the vertex states fixed on odd sites in the other lift. The identification with the specific $\nu_P$ uses the shell convergence in [states.md, §2](states.md).

## 3. Opposite orientations have distinguishable laws

Take an even site $x$. Pair its $2d$ neighbors into $d$ pairs on distinct axes, for example $x+e_i$ with $x-e_{i+1}$ cyclically. Let $E_x$ be the event that on each associated square through $x$ the plaquette field equals one.

In a vertex state fixed on odd sites each pair needs an odd color different from the fixed one, so by (9) with parities exchanged,
$$
 \nu_P(E_x)\le \exp(-c d^2/\log d).
$$

For a vertex state fixed on even sites write its fixed color as $(w,s)$. With probability at least $1/2$ all sites at lattice distance two from $x$ have this color, by the one-site bound. Conditional on such an exterior, resample $x$ and its neighbors. Give $x$ color $(w+(1,1),s)$. For each neighboring pair take odd vectors $00,11$ respectively with signs $s+w\cdot y$ at vector $y$. These assignments match both possible even colors, and force $E_x$ because the first bit differs on both diagonals of every selected square. Accordingly
$$
 \nu_P(E_x)\ge \tfrac12\,8^{-(2d+1)}.
$$

These bounds are separated for large $d$. To distinguish the laws even in the presence of the small exceptional weights of §2, take the empirical frequency of $E_x$ over the even sites of a large box. Under each vertex state this converges in probability to its expectation. Indeed the states are parity-translation invariant and tail trivial by Gibbs extremality (conditioning on any tail event preserves the Gibbs property). The reverse martingale theorem therefore gives covariance tending to zero uniformly for translates of a fixed event outside large boxes. Averaging the covariance proves the assertion.

Use a threshold strictly between the two bounds. In the first lifted law the lower limit of the probability of exceeding the threshold is at least $1-O(\epsilon_d)$, and in the second its upper limit is $O(\epsilon_d)$. But this event depends only on the common plaquette field. The contradiction excludes all face components.

This proves the classification within a sector. A law supported on both sectors splits into its sector laws, still periodic for an even period and maximal whenever the original law was maximal, by affinity of entropy rate. The 32 vertex states are distinct. Opposite fixed parities have different plaquette statistics in the same sector, different colors fixed on the same sublattice are separated by the one-site estimate, and the sectors themselves are disjoint.
