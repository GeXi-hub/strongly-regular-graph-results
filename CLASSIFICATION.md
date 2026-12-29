# A complete classification of regular graphs in a fixed two-graph on 144 vertices

**Xi Ge and Zihong Tian** · Dated research record: 29 December 2026

## Theorem

The switching class of the explicitly defined symmetric sign matrix (S) below contains exactly **435,636** isomorphism classes of $\operatorname{SRG}(144,66,30,30)$ and **936** isomorphism classes of $\operatorname{SRG}(144,78,42,42)$, hence **436,572** regular graph isomorphism classes in total. Its switching automorphism group is isomorphic to $C_2\times C_2$. For each parameter set, 36 classes have automorphism group $C_2^2$, and the remaining classes have automorphism group $C_2$. All these regular graphs are non-vertex-transitive.

This is a classification of **one specified switching class**, not of all strongly regular graphs on 144 vertices. No claim is made that every class representative is Hadamard-diagonalizable or historically new.

## Fixed matrix

Use zero-based indices $0\le i,j<6$. Define the Latin square by
- $L(5,j)=j$, $L(i,5)=i$;
- $L(i,i)=5$ for $i<5$;
- $L(i,j)=2i-j\pmod5$ otherwise.

Index its 36 cells by $6i+j$. Let $C$ be the 18-by-36 incidence matrix of its six rows, six columns and six symbol classes, and put $B=6I+J-2C^{\mathsf T}C$. Let $K$ be the 36-by-36 sign matrix whose rows are encoded below. Read each nine-digit hexadecimal word as 36 bits, most significant bit first, replacing zero by +1 and one by -1.

```text
E81965230
740CB2918
BA067948C
5D033CA46
AE81BE523
D740DF291
6BA04F948
35D027CA4
9AE833E52
CD7439F29
E6BA1CF94
F35D2E7CA
F9AEB73E5
FCD75B9F2
7E6BADCF9
BF35D6E7C
5F9AEB73E
2FCD75B9F
06252B3F4
8312B59FA
C1897ACFD
60C49D67E
B0626EB3F
58311759F
AC188BACF
D60C45D67
6B0602EB3
B58301759
DAC180BAC
ED60E05D6
76B0702EB
3B5818175
9DAC0C0BA
CED62605D
E76B1302E
F3B5A9817
```

Set

```math
S=\begin{pmatrix} B&K&B&-K\\ K^{\mathsf T}&B&-K^{\mathsf T}&B\\ B&-K&B&K\\ -K^{\mathsf T}&B&K^{\mathsf T}&B\end{pmatrix}.
```

The Latin-square incidence identities give $Q^2=6Q+6J$, $QJ=JQ=18J$, where $Q=C^{\mathsf T}C$. Thus $B^2=36I$; exact multiplication of the encoded matrix verifies $KK^{\mathsf T}=36I$. Block multiplication gives $S^2=144I$, with diagonal one. The same matrix is recovered from the public Hadamard witness H144, by $S=(72I-X^{\mathsf T}X)/6$ where X comprises its first 66 rows.

## Regularity and the orbit principle

For a sign vector d and $D=\operatorname{diag}(d)$, define $A_d=(J-DSD)/2$. It is a simple graph, regular exactly when $Sd=sd$ for $s=\pm12$. Indeed, multiplying the regularity identity by D gives this eigenvector equation. Then $A_d^2=36I+(144-2s)J/4$, and the degree is $(144-s)/2$, yielding precisely the two stated parameter sets.

A permutation p preserves the two-graph exactly when there is a sign vector e satisfying $S_{p(i),p(j)}=e_ie_jS_{ij}$. Signed permutations act by $d'_{p(i)}=e_id_i$. Two graphs are isomorphic if and only if their sign vectors lie in the same signed-permutation orbit: the forward direction follows by substitution, and conversely an adjacency isomorphism p furnishes $e_i=d_i f_{p(i)}$. The stabilizer projects injectively onto the ordinary graph automorphism group because the only nonidentity kernel element, global sign, fixes no sign vector. This is the classical two-graph orbit principle of Bussemaker, Mathon and Seidel.

## Group computation

For each root r define the rooted switching representative $G_r$ with adjacency $(J-D_rSD_r)/2$, where $D_r=\operatorname{diag}(S_{ri})$. The root is isolated. Denote the total number of four-cliques by $c_r$ and the number containing i by $c_r(i)$. Every switching automorphism preserves the marker
```math
\left(c_i,\;\{\!\{(c_r,c_r(i)):0\le r<144\}\!\}\right).
```
The exact computation in pair_orbit_audit.cpp computes the number of edges in the common neighbourhood of each edge, sums these to obtain the four-cliques through each vertex (divide by 3) and the total (divide by 4). The markers give exactly 72 pairs $\{i,i+72\}$, $0\le i<72$. Any switching automorphism can only interchange members of each pair.

For two distinct i,j in either initial 36-block and k in the other initial 36-block, the signs of interchanges change the triple product by $(-1)^{b_i+b_j}$, where b denotes the swap bits. Hence all bits within each block agree. This gives at most four permutations. Both block swaps (swap i and i+72 for 0≤i<36, or for 36≤i<72) satisfy the signed permutation identity with e=(1,-1,1,-1) constant on successive 36-blocks. Their exact signed lifts commute, square to the identity, and together with global sign generate the group $C_2^3$, with permutation image $C_2^2$.

## Complete enumeration

Write a sign vector uniquely as
```math
d=(w_1+x,w_2+y,w_1-x,w_2-y)^{\mathsf T}
```
where w1,w2,x,y are ternary (entries 0, ±1), and in each coordinate precisely one of w1,x and one of w2,y is nonzero. Block multiplication gives
```math
Sd=12\varepsilon d
\iff Bw_1=6\varepsilon w_1,\quad Bw_2=6\varepsilon w_2,\quad
y=\varepsilon K^{\mathsf T}x/6,\qquad \varepsilon\in\{1,-1\}.
```

For the positive eigenspace, $Bw=6w$ holds exactly when all 18 components of Cw coincide. To see necessity let M be the sum of w: $2C^{\mathsf T}Cw=M\mathbf1$ implies $2\|Cw\|^2=M^2$. Each of the three six-component groups of Cw sums to M, so equality in Cauchy–Schwarz forces every component to be M/6. Sufficiency follows directly. For full sign vectors this means the same number h of positive entries on every line. Exhaustively selecting the h positive cells in each row and testing the other lines gives the counts for h=0,…,6: 1,24,315,640,315,24,1, summing to 1320. Independently exact rational elimination and all sign assignments to free coordinates reproduce 1320.

The negative eigenspace has dimension 15 (since $B^2=36I$, trace B=36). Exact rational elimination of B+6I expresses its 21 pivot coordinates in its 15 free coordinates. Enumerate all $3^{15}$ free assignments and retain precisely those with ternary pivot values. The verification yields 9647 ternary vectors, 4620 different supports, and 60 full sign vectors.

If x is nonzero then $K^{\mathsf T}x$ takes values in $\{0,6,-6\}$; x has even weight and belongs to the kernel modulo 3. Exact row reduction gives rank 18 over F3, so enumeration of the 18 kernel coefficients uniquely covers all $3^{18}$ ternary vectors, including zero. Test only one of each nonzero sign pair, having first nonzero coordinate +1.

For the positive branch the complement of supp(x) is the support of w1: the parity of its size on each of the 18 lines must coincide, by the Cw condition. Since each line has even length, this is also required of supp(x). For the negative branch the complement of supp(x) must be one of the 4620 exact supports. Apply the analogous necessary conditions to y. First filter x by its even weight and left support; then test the exact transform and right support. Every valid solution passes these filters, without needing the positive support test to be sufficient.

| Step | Exact count |
|---|---:|
| F3 nullspace (including zero) | 387,420,489 |
| Nonzero first-positive representatives | 193,710,244 |
| Positive left support and even weight | 6,601 |
| Negative left support and even weight | 446 |
| Valid exact transform after either left test | 358 |
| Positive left and right tests | 36 |
| Negative left and right tests | 36 |

Every final candidate has x and y of full support. Thus w1=w2=0, and conversely every such candidate is sufficient, giving 72 solutions including sign for each epsilon. If x=0 then y=0, and both w vectors are independently full signs.

The two lifted block swaps and global sign generate independent sign changes of the three components (w1,w2,(x,y)). The first case has orbits of size 4; the second has size 2. Consequently the exact isomorphism counts are
```math
1320^2/4+72/2=435636,\qquad 60^2/4+72/2=936.
```
The stabilizers have orders 2 and 4 respectively in the elementary abelian signed group, and their projections are graph automorphism groups. All automorphism groups are too small to act transitively on 144 vertices.

## Scope and citations

The ordinary parameter existence is established in [Brouwer's SRG table](https://aeb.win.tue.nl/graphs/srg/srgtab101-150.html). The orbit method and two-graph theory are classical: J. J. Seidel (1976), D. E. Taylor (1977), and [F. C. Bussemaker, R. A. Mathon and J. J. Seidel (1981), *Tables of two-graphs*](https://doi.org/10.1007/BFb0092256). Relevant classification and rank studies include [E. Spence (1995)](https://doi.org/10.1016/0024-3795(95)00158-N), McKay and Spence (2001), and [Abiad and Haemers (2016)](https://arxiv.org/abs/1412.2945). The earlier BSHM witness and 77 graphs are documented in the [original research repository](https://github.com/GeXi-hub/butson-hadamard-existence-survey/blob/main/BSHM144_EXISTENCE.md); the first graph is [House of Graphs 58429](https://houseofgraphs.org/graphs/58429).

The group order excludes switching equivalence to vertex-transitive graphs. The rooted binary ranks of this class are 56; exact comparisons to specific prior constructions yield different ranks or four-clique invariants. In particular, [Abiad–Haemers, Lemma 4.1](https://arxiv.org/abs/1412.2945) bounds the rooted binary rank of any direct graphical 4×36 Hadamard product by 2+34=36 (normalized factors are alternating adjacency matrices with an isolated root). These are scoped exclusions, not a worldwide originality certification.

The separate 77-graph catalogue consists of fixed Hadamard-row switches and is not the full classification. Other lower bounds or extensions from the ongoing manuscript are not asserted in this record. Verification sources and an exact rerun log are linked from the repository.
