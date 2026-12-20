# Lecture 09 — Closure, Interior and Boundary

For a set `A ⊆ ℝ`:

- **Interior** `int(A)`: points of `A` that have a neighbourhood completely inside `A`.
- **Closure** `cl(A)`: `A` together with all of its limit points.
- **Boundary** `∂A = cl(A) − int(A)`.

## Example: `ℚ`
- `int(ℚ) = ∅`, because every neighbourhood of a rational number contains irrationals.
- `cl(ℚ) = ℝ`, because every real number is a limit point of `ℚ`.
- `∂ℚ = ℝ`.

## Quick table

| Set `A` | `int(A)` | `cl(A)` | `∂A` |
|---|---|---|---|
| `(0, 1)` | `(0, 1)` | `[0, 1]` | `{0, 1}` |
| `[0, 1)` | `(0, 1)` | `[0, 1]` | `{0, 1}` |
| `ℚ` | `∅` | `ℝ` | `ℝ` |

## Practice
Find the interior, closure and boundary of `{1/n : n ∈ ℕ}`.

### Answer
- Interior: `∅`
- Closure: `{1/n : n ∈ ℕ} ∪ {0}`
- Boundary: `{1/n : n ∈ ℕ} ∪ {0}`
