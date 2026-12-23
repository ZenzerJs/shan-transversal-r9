# The symmetric transversal coefficient at uniformity nine

[Proof overview (PDF)](preprints/The-symmetric-transversal-coefficient-at-uniformity-nine-December-22-2026/paper.pdf) · [Contents](CONTENTS.md) · [Lean verification](LEAN_VERIFICATION.md) · [History](history.md)

A transversal is a set of vertices that meets every edge. Write $\tau(H)$ for the smallest size of such a set. If every edge of a finite hypergraph $H$ contains nine vertices and every two distinct edges share exactly one vertex, then

$$
10\tau(H) \le |V(H)| + |E(H)|.
$$

The coefficient $1/10$ is sharp. A single edge on nine vertices has transversal number one, and the number of vertices plus the number of edges is ten.

This is the rank-nine case of [Shan’s Problem 8.3](https://arxiv.org/pdf/2612.20621v1#page=32). The general question for higher uniformities is beyond the scope of this repository.

## Reading the proof

The [four-page overview](preprints/The-symmetric-transversal-coefficient-at-uniformity-nine-December-22-2026/paper.pdf) explains why a hypothetical counterexample leads to a matching problem on fourteen labels. Four disjoint triples in that system would give a transversal of size eight in a hypergraph whose minimum is nine.

The [Lean sources](CONTENTS.md#lean-proof) contain the full argument, including the finite exclusions. The [final declaration](lean/src/RankNineCoefficientFinal22.lean) uses a named proposition. The [independent check](verification/Check.lean) gives its explicit type.

```lean
∀ (H : Hypergraph) (t : Nat),
  H.Valid → H.Tau t → 10 * t ≤ H.n + H.m
```

## Verification and provenance

Open Math Lab developed this proof with AI assistance. The [independent replay](audits/independent-review.md) verified the complete source closure with Lean 4.37.0. The theorem depends on `propext`, `Classical.choice` and `Quot.sound`. To repeat the build from source, follow the [replay instructions](LEAN_VERIFICATION.md).

The [literature notes](preprints/The-symmetric-transversal-coefficient-at-uniformity-nine-December-22-2026/README.md#related-work) distinguish the theorem from earlier results and a separate issue with a degree lemma. Formal verification establishes neither priority nor publication acceptance.
