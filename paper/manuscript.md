# Structural Classification of Cross-Block Four-Term Arithmetic Progressions in Multi-Orbit Constructions

**Author:** Hongzhao Zhang  
**Affiliation:** DAZHuzhang. Art Team  
**Research project:** JSP-000158 (Erdős Problem #160)  
**Date:** November 29, 2026  
**Status:** Preliminary research manuscript. Not peer reviewed.

> **Note:** This work does **not** claim to solve Erdős Problem #160. It develops structural tools for studying local configurations that may arise in related colorings. Formal statements and proofs remain incomplete as indicated below.

---

## Abstract

We investigate the structural behavior of four-term arithmetic progressions (4-APs) arising in unions of multiple finite arithmetic-progression blocks. Although individual blocks may satisfy prescribed local admissibility conditions, their unions can generate new arithmetic progressions that are not contained in any single block. Understanding these cross-block configurations is therefore essential in the study of structured extremal constructions related to Erdős Problem #160.

This work develops a structural framework for identifying and controlling cross-block 4-APs. The main components are an exact cross-block classification criterion, interval-separation conditions, parity and coordinate-gap analysis, and a family of multi-orbit extension constructions. We also examine several explicitly audited construction families (PLUS1, PLUS2, PLUS12, PLUS32) together with a strict separation lemma.

**Keywords:** arithmetic progressions; four-term arithmetic progressions; extremal combinatorics; multi-orbit constructions; interval separation; parity constraints; structural classification.

---

## Contents

1. [Introduction](#1-introduction)
2. [Definitions and Notation](#2-definitions-and-notation)
3. [Cross-Block Classification](#3-cross-block-classification)
4. [Interval Separation Criterion](#4-interval-separation-criterion)
5. [Parity and Coordinate-Gap Analysis](#5-parity-and-coordinate-gap-analysis)
6. [PLUS Extension Constructions](#6-plus-extension-constructions)
7. [Strict Separation Lemma](#7-strict-separation-lemma)
8. [Open Problem](#8-open-problem)
9. [Relation to Erdős Problem #160](#9-relation-to-erdos-problem-160)
10. [Conclusions](#10-conclusions)
11. [Status of Results](#status-of-results)
12. [Citation](#citation)

---

## 1. Introduction

Four-term arithmetic progressions play a central role in additive and extremal combinatorics. A recurring difficulty in constructing sets without forbidden arithmetic configurations is that **local admissibility does not imply global admissibility**.

Suppose a finite configuration is decomposed into several arithmetic-progression blocks. Even if each block satisfies the required local conditions, their union may contain additional 4-APs whose elements are distributed across different blocks. We call these **cross-block 4-APs**.

This paper has four parts:

1. Exact classification of cross-block 4-AP configurations.
2. Interval-separation criteria for excluding cross-block progressions.
3. Joint analysis of parity and coordinate gaps.
4. Explicit extension constructions illustrating the criteria.

The results are motivated by Erdős Problem #160, but the structural questions are formulated independently.

## 2. Definitions and Notation

### 2.1 Four-term arithmetic progressions

A set `{a, a+d, a+2d, a+3d}` with `d != 0` is a *nondegenerate 4-AP*. In the integers we use the ordered form `(a, a+d, a+2d, a+3d)`.

### 2.2 Blocks and multi-orbit configurations

A block is

`B(x,d) = {x, x+d, x+2d, x+3d}`.

A *multi-orbit configuration* is a finite union

`U = union_{i=1}^{k} B(x_i, d_i)`,

where the starting positions `x_i` and common differences `d_i` may vary. The principal question is whether `U` contains a 4-AP whose elements are distributed among two or more distinct blocks.

### 2.3 Internal vs. cross-block progressions

- **Internal progression:** a 4-AP contained entirely in one block.
- **Cross-block progression:** a 4-AP whose elements occupy at least two different blocks.

Internal admissibility alone does not establish admissibility of the union.

## 3. Cross-Block Classification

The classification considers:

- the distribution of the four progression elements among blocks;
- the relative positions of the blocks;
- the common differences of the participating blocks;
- the possible crossing patterns between consecutive intervals.

**Structural Result 3.1 (Cross-Block Classification Framework).** Every cross-block 4-AP can be analyzed through its distribution among the participating blocks and the corresponding coordinate relations.

> **TODO:** The full formal statement, including the complete necessary-and-sufficient coordinate conditions, is to be inserted in the final theorem version. The framework has been verified on paper in the underlying research record.

## 4. Interval Separation Criterion

Let `L` be the relevant block-length parameter and `g` the separation between consecutive blocks.

**Theorem 4.1 (Interval Separation Criterion).** Under the interval and coordinate conventions of the cross-block classification framework, a separation satisfying

`g > L/3`

is **sufficient** to block the corresponding cross-block 4-APs.

This is a sufficient condition only. It must not be read as necessary without an additional proof.

> **TODO:** State the exact meaning of `L` and `g` and the coordinate conventions (including any constraints on the differences `d_i`), and include the full proof.

## 5. Parity and Coordinate-Gap Analysis

Interval separation alone does not describe every possible interaction between blocks. The classification uses these principles:

1. Parity of the participating coordinates must be considered together with their relative positions.
2. Coordinate gaps can eliminate candidate patterns that satisfy simpler interval conditions.
3. Admissibility of individual blocks does not guarantee admissibility of their union.
4. Cross-block configurations must be checked using the exact AP equations.

## 6. PLUS Extension Constructions

Explicitly audited families of multi-orbit constructions, serving as concrete applications.

| Family | Recorded verification data | Status |
|---|---|---|
| PLUS1-A3NEG7 | Coordinates and AP checks audited | Paper-verified |
| PLUS1-A3NEG10 | Coordinates and AP checks audited | Paper-verified |
| PLUS2 / PLUS12 | 4 admissible extensions; 10 4-APs in the full configuration; 8 progression constraints; 40 standard four-tuple projection witnesses (all checked) | Audited (finite evidence) |
| PLUS32 | Three-point comparison (NEG9, NEG11) plus strict interval-separation argument | Audited |

These finite verification results are explicit evidence for the corresponding constructions. They do **not** by themselves establish a theorem for arbitrary orbit parameters.

> **TODO:** Publish the explicit coordinate lists for each construction, ideally with a verification script (see [Roadmap](#roadmap)).

## 7. Strict Separation Lemma

The distance between relevant coordinates can restrict the possible common differences of a progression crossing multiple blocks. The audited argument identifies a necessary distance constraint for the adjacent cross-boundary crossing configuration. Combined with the interval-separation criterion, this rules out specific cross-block patterns.

> **TODO:** Insert the formal statement with the exact coordinate conventions and inequalities of the audited proof.

## 8. Open Problem

**Open Problem 8.1.** Can the cross-block classification, interval-separation criterion, parity restrictions, and PLUS extension constructions be incorporated into a single general theorem for multi-orbit configurations?

A satisfactory theorem would provide:

1. Necessary and sufficient coordinate conditions for cross-block 4-APs.
2. A unified description of admissible block separations.
3. Explicit treatment of parity-dependent configurations.
4. A general extension principle covering the PLUS families.
5. A clear distinction between internal and cross-block constraints.

This remains a research objective, not an established result.

## 9. Relation to Erdős Problem #160

The investigation is motivated by finding colorings of finite intervals in which every nontrivial 4-AP contains at least three distinct colors. The multi-orbit constructions are structural tools for local configurations in such colorings.

A classification of certain cross-block progressions does not automatically yield a new asymptotic bound for the original coloring function; that requires additional arguments.

## 10. Conclusions

Contributions recorded in this research program:

1. A structural framework for classifying cross-block 4-APs.
2. An interval-separation criterion with sufficient threshold `g > L/3`.
3. A combined parity and coordinate-gap analysis.
4. Audited PLUS1 constructions.
5. Audited PLUS2 and PLUS12 constructions.
6. An audited PLUS32 construction and strict separation lemma.

The next objective is a unified multi-orbit classification theorem.

## Status of Results

| Item | Status |
|---|---|
| Cross-block classification (Sec. 3) | Verified on paper; formal statement pending |
| Interval separation `g > L/3` (Sec. 4) | Sufficient condition established; conventions to be formalized |
| Parity / coordinate gaps (Sec. 5) | Principles recorded; formalization pending |
| PLUS1, PLUS2/12, PLUS32 (Sec. 6) | Audited; coordinates to be published |
| Strict separation lemma (Sec. 7) | Audited; formal statement pending |
| Unified theorem (Sec. 8) | Open |
| Erdős Problem #160 | **Not solved** |

## Roadmap

- [ ] Formal statement and proof of Theorem 3.1
- [ ] Precise definitions of `L`, `g` and proof of Theorem 4.1
- [ ] Formal statement and proof of the strict separation lemma
- [ ] Explicit coordinates for all PLUS constructions
- [ ] Script to machine-verify the PLUS constructions (all 4-APs and constraints)
- [ ] Unified multi-orbit classification theorem

## Citation

```bibtex
@misc{zhang2026crossblock,
  author = {Zhang, Hongzhao},
  title  = {Structural Classification of Cross-Block Four-Term Arithmetic
            Progressions in Multi-Orbit Constructions},
  year   = {2026},
  note   = {Preliminary research manuscript, JSP-000158, DAZHuzhang. Art Team},
  url    = {https://github.com/zhang0004-prog/multi-orbit-4ap-classification}
}
```

## Acknowledgments and Attribution

Based on research program JSP-000158, conducted under the attribution **DAZHuzhang. Art Team** (Hongzhao Zhang).

## License

The manuscript is intended to be distributed under CC BY 4.0. The repository code is under MIT. This is a preliminary public draft and has not been peer reviewed.
