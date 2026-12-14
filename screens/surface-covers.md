# Surface covers and repeated tangent cones

The [Atlas benchmark](https://github.com/pportilla/atlas/blob/1486c9812188587e59868f40a598220a92a23967/benchmarks/intrinsic_covers.py) and the [surface timeout search](https://github.com/pportilla/atlas/blob/1486c9812188587e59868f40a598220a92a23967/benchmarks/resolution-timings.md#intrinsic-surface-regressions-and-larger-exceptional-fibres) give 36 distinct equations over ℚ at the origin. The Zoo gained 26 records. The quartic cover `cusp4` already had a record. The [9 open cases](surface-covers-open.json) are a separate seed file for further runs.

Write $G_t=z^3+tzy^3+x^9+xy^4$ and $f_t=G_t^2+y^{10}+4x^{20}+z^7$. The first two records are $f_0$ and $f_1$. Both have Milnor number 803. The graph columns count vertices and edges in the recorded intrinsic resolution before any contractions. Repeated edges count separately.

## Benchmark cases

| Case | Zoo record | μ | τ | Vertices | Edges |
| --- | --- | ---: | ---: | ---: | ---: |
| `original_0` | [Square of a form of weight nine · t = 0](../records/s-weight-nine-square-0.json) | 803 | 610 | 5 | 4 |
| `original_1` | [Square of a form of weight nine · t = 1](../records/s-weight-nine-square-1.json) | 803 | 605 | 3 | 2 |
| `mixed_0` | [Square of a form of weight nine · t = 0 with x¹⁰G₀](../records/s-weight-nine-square-0-x10.json) | 803 | 609 | 5 | 4 |
| `mixed_1` | [Square of a form of weight nine · t = 1 with y⁵G₁](../records/s-weight-nine-square-1-y5.json) | 803 | 605 | 3 | 2 |
| `quintic` | [Doubled Fermat quintic with a degree-11 mixed term](../records/s-fermat-quintic-double.json) | 969 | 743 | 1 | 0 |
| `cubic_3` | [Tripled Fermat cubic with a mixed term](../records/s-fermat-cubic-triple.json) | 890 | 692 | 1 | 0 |
| `cubic_4` | [Tripled Fermat quartic with a mixed term](../records/s-fermat-quartic-triple.json) | 2003 | 1508 | 1 | 0 |
| `branches` | [Doubled Fermat cubic with 3 arms and two edges per arm](../records/s-fermat-cubic-double-branches.json) | 212 | 171 | 4 | 6 |
| `branches_4` | [Doubled Fermat quartic with 4 arms and two edges per arm](../records/s-fermat-quartic-double-branches.json) | 499 | 389 | 5 | 8 |
| `branches_5` | [Doubled Fermat quintic with 5 arms and two edges per arm](../records/s-fermat-quintic-double-branches.json) | 974 | 741 | 6 | 10 |
| `branches_6` | [Doubled Fermat sextic with 6 arms and two edges per arm](../records/s-fermat-sextic-double-branches.json) | 1685 | 1260 | 7 | 12 |
| `orbit_27` | [Doubled Fermat cubic with a degree-9 perturbation](../records/s-fermat-cubic-double-gap-3.json) | 260 | 232 | 28 | 27 |
| `mixed_xy` | [Square of a form of weight nine · t = 1 with x²y⁴G₁](../records/s-weight-nine-square-1-x2y4.json) | 803 | 605 | 3 | 2 |
| `mixed_xyz` | [Square of a form of weight nine · t = 1 with xy⁵z⁴](../records/s-weight-nine-square-1-xy5z4.json) | 803 | 605 | 3 | 2 |

## Other completed cases

| Case | Zoo record | μ | τ | Vertices | Edges |
| --- | --- | ---: | ---: | ---: | ---: |
| `br1` | [Square of a form of weight nine · t = 1 with x⁸y⁶](../records/s-weight-nine-square-1-x8y6.json) | 803 | 605 | 3 | 2 |
| `high1` | [Square of a form of weight nine · t = 1 with x²¹](../records/s-weight-nine-square-1-x21.json) | 803 | 605 | 3 | 2 |
| `wt0` | [Square of a form of weight nine · t = 0 with powers (24,12,9)](../records/s-weight-nine-square-0-24-12-9.json) | 1085 | 863 | 7 | 6 |
| `deep3` | [Doubled Fermat cubic with a degree-8 mixed term](../records/s-fermat-cubic-double-gap-2.json) | 317 | 267 | 1 | 0 |
| `deep4` | [Doubled Fermat quartic with a degree-10 mixed term](../records/s-fermat-quartic-double-gap-2.json) | 679 | 558 | 1 | 0 |
| `more4` | [Doubled Fermat quartic with a mixed term and a final power of z of degree 11](../records/s-fermat-quartic-double-z11.json) | 495 | 389 | 1 | 0 |
| `genus5` | [Tripled Fermat quintic with a mixed term](../records/s-fermat-quintic-triple.json) | 3794 | 2801 | 1 | 0 |
| `more5` | [Doubled Fermat quintic with a mixed term and a final power of z of degree 13](../records/s-fermat-quintic-double-z13.json) | 969 | 741 | 1 | 0 |
| `cuspb4` | [Quartic cover of a perturbed tripled (2,3) cusp](../records/s-triple-cusp-z4.json) | 132 | 117 | 14 | 13 |
| `node4` | [Double cover branched over a perturbation of (y⁴ − x⁸)²](../records/s-double-cover-y4-x8.json) | 105 | 105 | 3 | 2 |
| `pair5` | [E8 surface together with the smooth sheet z = y²](../records/s-e8-smooth-sheet.json) | ∞ | ∞ | 14 | 12 |
| `quad3` | [Tripled quadric with seventh and eighth powers](../records/s-triple-quadric-x7-y8.json) | 199 | 180 | 15 | 14 |
| `cusp4` | [Quartic cover of a perturbed doubled (3,4) cusp](../records/s-double-face-octic.json) | 108 | 90 | 14 | 13 |

## Open cases

Seven embedded searches reached their time limits. For `wt1` and `square3`, Atlas computed the embedded resolution and both zeta functions, then reached the time limit in the intrinsic search. The table gives the last stage Atlas reported in each quick search.

| Case | Equation | Search | Seconds | Last stage |
| --- | --- | --- | ---: | --- |
| `wt1` | `(z^3+z*y^3+x^9+x*y^4)^2+y^12+4*x^24+z^9` | Intrinsic | 420 | Checking charts for normal crossings (order method) |
| `odd0` | `(z^3+x^9+x*y^4)^2+x^21+2*y^11+z^7` | Embedded | 420 | Blowing up centre B19 (order method) |
| `square3` | `(x^3+y^3+z^3)^2+(y^4+z^4)^2+(x^9+2*y^9+3*z^9)` | Intrinsic | 420 | Checking charts for normal crossings (order method) |
| `gap4` | `(x^4+y^4+z^4)^2+(x^11+2*y^11+3*z^11)` | Embedded | 420 | Blowing up centre B3 (complete method) |
| `square4` | `(x^4+y^4+z^4)^2+(y^5+z^5)^2+(x^11+2*y^11+3*z^11)` | Embedded | 420 | Checking charts for normal crossings (order method) |
| `quartic3` | `(x^3+y^3+z^3)^4+x^4*(x^3+y^3+z^3)^3+(x^16+2*y^16+3*z^16)` | Embedded | 360 | Checking charts for normal crossings (order method) |
| `split3` | `(x^3+y^3+z^3)^2+2*x^8+(x^9+2*y^9+3*z^9)` | Embedded | 420 | Searching for the next centre (complete method) |
| `cusp5` | `z^5+(y^3-x^4)^2+x^7*y` | Embedded | 360 | Checking charts for normal crossings (complete method) |
| `cuspb3` | `z^3+(y^2-x^3)^3+x^10` | Embedded | 420 | Checking charts for normal crossings (complete method) |

Run the open seeds from the Atlas checkout with a separate output directory. The builder writes the collection once every seed completes.

```sh
python3 tools/build_resolution_zoo.py --seeds ../resolution-zoo/screens/surface-covers-open.json --out /tmp/atlas-surface-covers --seconds 900
```

## Checks

Atlas [1486c98](https://github.com/pportilla/atlas/commit/1486c9812188587e59868f40a598220a92a23967) computed both resolutions on CPU, both zeta functions and a verified pole check for each new record. The seeds specify the search policy or the time allowed for each quick resolution. Replaying the saved charts reproduced the vertices and edge attachments of all 26 intrinsic graphs. For `node4`, the solver also supplies ray and root annotations that the graph replay omits.

For the weight-nine examples where the ordinary local algebra calculation was slow, a temporary C++ driver used [Atlas’s exact jet arithmetic](https://github.com/pportilla/atlas/blob/1486c9812188587e59868f40a598220a92a23967/native/jet_module.hpp) over ℚ. It reduced all monomial multiples of the partial derivatives up to a weighted cutoff, including the equation for τ. With weights (1, 2, 3), the last three weight layers had to vanish in the quotient. Nakayama’s lemma then gives the full local length. A second cutoff confirmed each value. The same calculation reproduced the ordinary local lengths for `original_0` and `mixed_0`.

For the tripled Fermat quintic, ordinary total-degree jets through degrees 35 and 36 gave τ = 2801. Finiteness certifies isolation, so the embedded A’Campo sum χ = 3795 gives μ = χ − 1 = 3794. The Jacobian quotient through degree 50 modulo 1,000,000,007 gave the same upper bound.
