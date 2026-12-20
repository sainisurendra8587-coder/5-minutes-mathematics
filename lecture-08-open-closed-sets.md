# Lecture 08 — Open Set vs Closed Set

## Open set
A set `U ⊆ ℝ` is **open** if every point of `U` is an interior point:
for every `x ∈ U`, there exists `ε > 0` such that `(x − ε, x + ε) ⊆ U`.

Example: `(0, 1)` is open.

## Closed set
A set is **closed** if it contains all of its limit points.
Equivalently, its complement is open.

Example: `[0, 1]` is closed. Every finite set, such as `{1, 2, 3}`, is closed.

## The common trap: `[0, 1)`
`[0, 1)` is **neither open nor closed**.

- Not open: no neighbourhood of `0` lies completely inside the set.
- Not closed: `1` is a limit point, but `1 ∉ [0, 1)`.

## Quick revision

| Set | Classification |
|---|---|
| `(0, 1)` | Open |
| `[0, 1]` | Closed |
| `[0, 1)` | Neither |
| `(0, 1]` | Neither |
| `∅` and `ℝ` | Both open and closed (clopen) |

## Practice

1. In `ℝ`, is `ℚ` open, closed, or neither?
2. Is `{1/n : n ∈ ℕ} ∪ {0}` open, closed, or neither?

### Answers
1. `ℚ` is neither: it has no interior point and does not contain all its limit points.
2. It is closed: its only limit point is `0`, and `0` is included.
