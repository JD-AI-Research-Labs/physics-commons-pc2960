# A contour estimate with nested color sets

Throughout, [PS](https://arxiv.org/pdf/2010.03177) denotes Peled and Spinka, *Long-range order in discrete spin systems*. We cite geometric lemmas by their numbering there. Many are from their [Rigidity of proper colorings](https://arxiv.org/abs/1808.03597). Only the lattice geometry in those lemmas is needed. Constants $c,C>0$ are absolute and may change between occurrences. All estimates are for sufficiently large $d$.

Use [the notation and comparison in the README](README.md). Work in a fixed sector with a vertex pattern $P_0=(\{z\},R(\{z\}))$ fixing even sites. A domain $\Lambda$ is finite, nonempty, connected and has connected complement. Sample uniformly with $P_0$ imposed on the internal boundary. Extend outside $\Lambda$ by independent uniform $P_0$ colors. This is a homomorphism, and on any larger box it is uniform subject to legality and $P_0$ on $(\Lambda^c)^+$ within the box. Write $U^{+r}$ for the closed nearest-neighbor $r$-neighborhood, $U^+=U^{+1}$, $\partial U$ for the edge boundary and $N(v)$ for the neighbors of $v$.

## 1. Records and localization

For each odd center $o$ set $a_o=R(R(f(N(o))))\in\mathcal A$. For each $A\in\mathcal A$ put
$$
 Z_A=\{o\text{ odd}:a_o\subseteq A\}^{+}.
$$
Each $Z_A$ is a regular even set, meaning that all its inside boundary sites are even and neither side has isolated vertices. Indeed, an excluded odd center has a neighbor of color outside $A$, which is excluded as well. For $e$ even in $Z_A$, $f(e)\in A$.

The record at a site is the list of sets $A$ for which it belongs to $Z_A$. At an odd site the least member is $a_o$. Write $D$ for all endpoints of edges across which a record changes. Away from $D$, the record specifies a pattern with even side its least member, and the site obeys the pattern. This follows at even sites by looking at an adjacent odd site. An exterior odd site has $a_o=\{z\}$. An exterior even site has an exterior odd neighbor, so all exterior records are those of $P_0$. An even internal boundary site also has that record. Thus $D$ is finite. An odd internal boundary site off $D$ has the exterior record as well.

Fix a finite test set $V$ of sites. Keep the connected components of $D^{+7}$ that separate some site of $V$ from infinity, counting containment as separation. Write $W$ for their union. We construct regular even sets $X_A$ agreeing with $Z_A$ on $W$ and having no record changes outside $W$ or across its boundary. In fact, for each component $J$ of $W^c$, its external vertex boundary lies in one connected component of $((D^{+7})^c)^+$ by [PS, Lemma 6.1](https://arxiv.org/pdf/2010.03177). This last set avoids $D$, so use the common external record throughout $J$. If $W$ is empty use the exterior record everywhere. Edges at the new joins have identical records, hence regularity is preserved. The exterior record remains unchanged throughout $\Lambda^c$ since this set is connected, unbounded and originally has constant record. Also every internal boundary site off the new change set has the exterior record.

Let $D_X$ denote the endpoints of record changes of $X=(X_A)_A$. Then $D_X=D\cap W$, $D_X^{+7}=W$, and write
$$
 L=\sum_{A\in\mathcal A}|\partial X_A|.
$$
Indeed, each endpoint in a kept component has its whole radius-seven neighborhood there, and every such component is a union of these neighborhoods. For nonzero $L$, $L\ge d^2$ by the even-set isoperimetric bound [PS, Lemma 4.1](https://arxiv.org/pdf/2010.03177), applied to a nonconstant $X_A$ or its finite complement.

We prove
$$
 \Pr(L=\ell)\le 2^{|V|}\exp[-c\ell/(d\log d)]\qquad(\ell>0). \tag{2}
$$

## 2. A small family of partial records

For a fixed $\ell>0$ it suffices to use at most
$$
 2^{|V|}\exp(C\ell\log^2 d/d^{3/2}) \tag{3}
$$
descriptions. A description consists of $K_A,U_A$ for each $A$, with
$$
 K_A\subseteq X_A\subseteq K_A\cup U_A,\qquad
 |U|\le C\ell\log d/\sqrt d,\qquad U:=\bigcup_A U_A\subseteq D_X^{+3}.
$$
Each odd $o\in U_A$ has at least $d$ neighbors in $K_A$.

Here are the details from [PS, Lemmas 8.2–8.4](https://arxiv.org/pdf/2010.03177). Lemma 8.3 with parities exchanged gives a set $J\subseteq D_X^+$ of size at most $r=C\ell\log d/d^{3/2}$ whose open neighborhood $N(J)$ meets every changing edge. In particular $D_X\subseteq J^{+2}$. Every component of $J^{+9}$ contains a component of $D_X^{+7}$ and so separates some site of $V$ from infinity. The possible $J$ number at most $2^{|V|}\exp(Cr\log d)$. To see this, group the points of $J$ by these components, and associate a witnessing site of $V$ to each group. Choose the set of witnesses and list the positive group sizes in witness order, with a grouping into runs for repeated witnesses. This takes at most $2^{|V|}C^{\lfloor r\rfloor}$ choices by compositions. For each size $s$, Lemma 8.4 translated to its witness gives $\exp(Cs\log d)$ choices, since its radius-ten enlargement is connected and separates the witness. Finally apply Lemma 8.2 to each **single** regular even set $X_A$ with separating set $N(J)$, exchanging parities and allowing both membership possibilities (rank one). The uncertainty set lies in $N(J)^+$ and has size at most $C|N(J)|$. The odd-site condition of that lemma is exactly the claimed $d$-neighbor property for this one set. The product over the fixed 40 indices costs at most $\exp(Cr\log d)$ more. This proves (3).

## 3. Separating the counting problem

Fix a description. Outside $U$ all records are specified. Take $S$ to consist of $U^+$ and the endpoints of all edges with different specified records at both ends. Put $T=S^+$. For every compatible $X$,
$$
 D_X\subseteq S\subseteq D_X^{+4},\qquad T^+\subseteq W.
$$
Outside $S$, each site and all its neighbors have the same specified record, with a least member. Group the sites outside $T$ into regions $H_P$ according to this pattern. The regions are fixed by the description. Distinct regions are at distance at least three since they and their immediate neighbors avoid $S$. Also $H_P$ for $P\ne P_0$ is finite and stays at distance at least three from $\Lambda^c$ by the boundary facts in §1. On every crossing edge between $T$ and $H_P$, both colors obey $P$, and an odd endpoint has type $a_o$ equal to its even side. This uses agreement on $T^+\subseteq W$.

Let $\Omega$ be any subevent of this description with $L=\ell$, and $\mathcal F$ the possible restrictions to $T$. Then
$$
 \Pr(\Omega)\le |\mathcal F|\,e^{-F},\qquad
 F=\log\pi_{P_0}(T)+\sum_{P\ne P_0}
 \log\frac{\pi_{P_0}(H_P)}{\pi_P(H_P)} . \tag{4}
$$
To verify this, work on a box large enough to contain $\Lambda,T$ and all finite nonbackground regions with room to spare. Write $M_0$ for the number of restrictions of $\Omega$ to the part of $H_{P_0}$ in this box. The numerator count is at most
$$
 M_0 |\mathcal F|\prod_{P\ne P_0} Z_P(H_P).
$$
For the denominator keep any of those $M_0$ restrictions. In each other region $H_P$ choose an orientation $Q$ of vertex order with $z_Q(H_P)\ge z_P(H_P)$, possible by (1) or symmetry. Use **all** assignments counted by $Z_Q(H_P)$. Relabel by a target symmetry and translate the whole region by one fixed lattice unit if the fixed sublattice is odd, so its boundary now obeys $P_0$. This is possible in either orientation, allowing a target symmetry swapping the two target parities in the shifted case. All translations use the same direction. Distinct regions stay nonadjacent, no exterior condition is disturbed, and the unused sites can be filled independently with $P_0$ colors. Each moved region now has $P_0$ color volume $\pi_Q(H_P)$. Thus the denominator is at least
$$
 M_0 \pi_{P_0}(T)\prod_{P\ne P_0}\pi_{P_0}(H_P)z_Q(H_P),
$$
where $Q$ is chosen separately in each factor. This gives (4).

## 4. Entropy from the odd centers

Give $\mathcal F$ the uniform law. For $o\in T$ odd, the type $a_o$ is computed from its neighbors in $T$ if they are all there. Otherwise its type is fixed by §3. It is fixed in any case for $o\notin U$. Let $m$ count ordered adjacent pairs $(o,e)$ in $T$ with $o$ odd such that for some $A$
$$
 e\in K_A,\qquad a_o\not\subseteq A.
$$
For these pairs the color at $e$ lies in $a_o\cap A$, a strict subset of $a_o$. Then
$$
 \log|\mathcal F|\le F+\frac{|U|\log40}{2d}
              -\frac{\log(4/3)}{2d}\mathbb E m. \tag{5}
$$
Indeed apply Shearer's inequality to the even colors using the neighborhoods in $T$ of odd centers in $T$, adding a singleton for each edge from an even site in $T$ to an odd site outside. This covers each even site $2d$ times. Bound the remaining conditional entropy of odd colors by summing their conditional entropies given their even neighbors in $T$.

For each odd center in $T$, first record its type in the neighborhood entropy, costing at most $\log40$ before division by $2d$, only for uncertain centers. Given this type, each even neighbor in $T$ contributes at most $\log|a_o|$, less at least $\log(4/3)$ on each counted pair. The odd color contributes at most $\log|R(a_o)|$ without division. A full star therefore has baseline $\log4$. Each missing neighbor in $H_P$ subtracts $\log|A|/(2d)$ for $P=(A,B)$, and each extra singleton next to $H_P$ adds that amount. This baseline is precisely $F$. Indeed the first term of $F$ is the number of odd centers in $T$ times $\log4$. For each finite $H_P$ the difference between the two crossing counts (extra minus missing) equals $2d$ times the number of odd sites minus even sites in $H_P$, by counting degrees. For $P_0$ the correction vanishes because $|A|=1$.

## 5. Recovering a full description

For a **fixed** $X$ take $K_A=X_A$, $U_A=\varnothing$ in §§3–4. Every edge of $\partial X_A$ goes from an included even site to an excluded odd center, whose type is not contained in $A$. Hence $m\ge \ell/40$. Equations (4)–(5) give
$$
 \Pr(X)\le \exp(-c_0\ell/d) \tag{6}
$$
for an absolute $c_0>0$.

For a partial description, call an odd center exceptional if it lies in $U_A\setminus X_A$ for some $A$. Such a center has at least $d$ neighbors in $K_A$ by §2 and each contributes to $m$. Take $b=\delta\ell/(d\log d)$ for a small fixed $\delta>0$. On the event with at least $b$ exceptional centers, $m\ge db$ for every restriction, so (4)–(5) bound its probability by $\exp(-c b)$ for large $d$, since $|U|/d=o(b)$.

Otherwise specify the fewer than $b$ exceptional centers among $U$ and their full records. All other odd entries are determined, using inclusion by default on the uncertain entries. Thus all $X_A$ are determined because every regular even set is the closed neighborhood of its odd part. The number of choices is at most $\exp(C b\log d)$ by the binomial bound, since $|U|/b\le C\sqrt d\log^2 d/\delta$. Here $C$ in the exponent can be fixed independently of $\delta$ for $d$ sufficiently large depending on $\delta$. Choose $\delta$ small and use (6). In both cases the exponential loss absorbs the exponential in (3), proving (2).
