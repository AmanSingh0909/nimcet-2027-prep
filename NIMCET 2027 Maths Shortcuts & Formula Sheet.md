# NIMCET 2027 Maths: Shortcuts & Formula Sheet

Nov 22, 2026 · @Aman SIngh

## How to use this sheet

Learn one shortcut, then prove it on questions the same day: a formula you have not used on 10 problems is not yet yours.

1. Read one topic block below (10-15 minutes) and copy its formulas into your own notebook by hand.
2. Solve 15-20 MCQs on that topic at about one minute each.
3. For every miss, write the reason in a mistake log: concept gap, calculation slip, or time.
4. Redo the missed questions after 3 days and again after 10 days.

The syllabus is the revised NIMCET one (effective 2026). Complex numbers, vectors, 3D geometry and differential equations are not in it, so they are left out here.

## Set theory and logic

These are the cheapest marks in the paper: every question follows one of a few counting rules or truth-table patterns.

**Counting with sets** (|A| = m, |B| = n)

```math
\text{Subsets} = 2^n,\quad \text{Proper subsets} = 2^n - 1,\quad |A \times B| = mn
```

```math
\text{Relations from A to B} = 2^{mn},\quad \text{Functions A to B} = n^m,\quad \text{One-one} = {}^{n}P_{m}
```

```math
n(A \cup B) = n(A) + n(B) - n(A \cap B)
```

```math
n(A \cup B \cup C) = \sum n(A) - \sum n(A \cap B) + n(A \cap B \cap C)
```

- Symmetric difference: A △ B = (A - B) ∪ (B - A), so n(A △ B) = n(A) + n(B) - 2 n(A ∩ B). Also A △ A = empty set and A △ empty set = A.
- Relations on a set of n elements: reflexive = 2^(n² - n), symmetric = 2^(n(n+1)/2). Equivalence relations for n = 1, 2, 3, 4 are 1, 2, 5, 15.
- Relation checks: reflexive needs every (a, a); symmetric needs every (a, b) to have (b, a); transitive needs (a, b) and (b, c) to give (a, c). Test with the smallest counterexample, not a proof.
- Function checks: one-one if f(a) = f(b) forces a = b. Onto if range = codomain. A function is invertible only if it is both.

**Logic shortcuts**

- Implication: p → q is the same as \~p ∨ q, and the same as its contrapositive \~q → \~p. The converse (q → p) and inverse (\~p → \~q) are different from it but equivalent to each other.
- Negation of p → q is p ∧ \~q. Negation of p ↔ q is p ↔ \~q.
- De Morgan: \~(p ∧ q) = \~p ∨ \~q, and \~(p ∨ q) = \~p ∧ \~q.
- p ↔ q is true only when p and q have the same truth value.
- A truth table for n statements has 2^n rows.

**Tautology test in 20 seconds.** Try to make the whole statement false. An implication is false only when the left side is true and the right side is false, so assign those values and see whether the rest stay consistent. If you cannot make it false, it is a tautology. If you cannot make it true, it is a contradiction.

- Standard tautologies: p ∨ \~p, (p ∧ q) → p, p → (p ∨ q), \[(p → q) ∧ p\] → q.
- Standard contradiction: p ∧ \~p.

## Probability and statistics

Most questions here reduce to four tools: complement, conditional probability, Bayes, and the variance shift rules.

**Probability core**

```math
P(A \cup B) = P(A) + P(B) - P(A \cap B)
```

```math
P(A \mid B) = \frac{P(A \cap B)}{P(B)},\qquad \text{independent: } P(A \cap B) = P(A)\,P(B)
```

```math
P(E_i \mid A) = \frac{P(E_i)\,P(A \mid E_i)}{\sum_j P(E_j)\,P(A \mid E_j)}
```

- "At least one" = 1 - P(none). Use this first whenever you see "at least".
- Odds in favour a : b means P = a / (a + b).
- Bayes shortcut: draw a tree. Multiply along each branch that ends in the observed event, then divide the branch you want by the sum of all such branches.
- Mutually exclusive means P(A ∩ B) = 0. Independent events with non-zero probability are never mutually exclusive.
- Counting facts: n coins give 2^n outcomes, two dice give 36, three dice give 216. A standard deck has 52 cards (13 per suit, 4 aces, 12 face cards).

Ways to get each sum with two dice (memorise this row):

| Sum              | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  |
| ---------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ways (out of 36) | 1   | 2   | 3   | 4   | 5   | 6   | 5   | 4   | 3   | 2   | 1   |

**Statistics core**

```math
\text{Variance } \sigma^2 = \frac{\sum x^2}{n} - \bar{x}^{\,2},\qquad \text{SD} = \sqrt{\sigma^2}
```

```math
\text{Mode} = 3\,\text{Median} - 2\,\text{Mean}
```

```math
\text{Mean deviation about } a = \frac{\sum |x - a|}{n}
```

- Shift and scale: adding k to every value moves the mean by k and leaves SD unchanged. Multiplying every value by k multiplies the mean by k, the SD by |k| and the variance by k².
- Mean deviation is smallest when taken about the median.
- For the first n natural numbers: mean = (n + 1) / 2 and variance = (n² - 1) / 12.
- For two numbers a and b: variance = ((a - b) / 2)².
- Combined mean of two groups: (n1 m1 + n2 m2) / (n1 + n2).
- Combined variance: \[n1 (σ1² + d1²) + n2 (σ2² + d2²)\] / (n1 + n2), where d is each group's mean minus the combined mean.
- Coefficient of variation = (SD / mean) × 100.
- Moments: the r-th central moment is μr = Σ f (x - mean)^r / N. Always μ1 = 0 and μ2 = variance.
- Grouped data: use the step-deviation method (subtract an assumed mean, divide by class width) so you never multiply large numbers.

## Algebra

Algebra is the largest block of the paper. Quadratics, progressions and P&C each deserve their own practice day.

**Quadratic equations** (roots α, β of ax² + bx + c = 0)

```math
\alpha + \beta = -\frac{b}{a},\qquad \alpha\beta = \frac{c}{a},\qquad |\alpha - \beta| = \frac{\sqrt{b^2 - 4ac}}{|a|}
```

```math
\alpha^2 + \beta^2 = (\alpha + \beta)^2 - 2\alpha\beta,\qquad \alpha^3 + \beta^3 = (\alpha + \beta)^3 - 3\alpha\beta(\alpha + \beta)
```

- Discriminant D = b² - 4ac. D > 0 gives two real distinct roots, D = 0 equal roots, D < 0 no real roots.
- Quick roots: if a + b + c = 0 then x = 1 is a root. If a - b + c = 0 then x = -1 is a root.
- Build a new equation without solving: roots reciprocal → swap a and c. Roots k times larger → replace x by x/k. Roots increased by k → replace x by x - k.
- Roots of opposite sign need c/a < 0. Both roots positive need sum > 0, product > 0 and D ≥ 0.
- If a > 0 and D < 0, the expression is positive for every x. Minimum value is (4ac - b²) / 4a at x = -b / 2a (maximum if a < 0).
- Common root of two quadratics: subtract them to get a linear equation and substitute.

**Indices and logarithms**

```math
\log_a(mn) = \log_a m + \log_a n,\qquad \log_a b = \frac{\log_c b}{\log_c a},\qquad \log_a b \cdot \log_b a = 1
```

- a^(log_a x) = x, and log\_(a^k) b = (1/k) log_a b.
- a^(log_c b) = b^(log_c a): swapping base and exponent keeps the value.
- Always check the domain: the argument of a log must be positive and the base positive and not 1.
- For an inequality, flip the sign when the base is between 0 and 1.

**Progressions and series**

```math
\text{AP: } a_n = a + (n-1)d,\quad S_n = \frac{n}{2}\,[2a + (n-1)d]
```

```math
\text{GP: } a_n = ar^{n-1},\quad S_n = \frac{a(r^n - 1)}{r - 1},\quad S_\infty = \frac{a}{1 - r}\ (|r| < 1)
```

- HP: the reciprocals form an AP, so convert and solve as an AP. For two numbers, HM = 2ab / (a + b).
- AM ≥ GM ≥ HM for positive numbers, and AM × HM = GM² for two numbers.
- Three terms in AP: take a - d, a, a + d. In GP: a/r, a, ar. The sum of an AP is (number of terms) × (average of first and last).
- Sums of powers: Σn = n(n+1)/2, Σn² = n(n+1)(2n+1)/6, Σn³ = \[n(n+1)/2\]². The sum of the first n odd numbers is n².
- Telescoping: Σ 1/(k(k+1)) from k = 1 to n equals n/(n+1). Split each term as 1/k - 1/(k+1).

**Permutations and combinations**

```math
{}^{n}P_{r} = \frac{n!}{(n-r)!},\qquad {}^{n}C_{r} = \frac{n!}{r!\,(n-r)!},\qquad {}^{n}C_{r} + {}^{n}C_{r-1} = {}^{n+1}C_{r}
```

- Decide first: does order matter (permutation) or not (combination)? Then check for repeats and restrictions.
- Repeated letters: arrangements = n! / (p! q! ...). MISSISSIPPI gives 11! / (4! 4! 2!).
- Circular arrangements of n people: (n - 1)!. If clockwise and anticlockwise are the same: (n - 1)! / 2.
- Keep some items together: glue them as one block, arrange, then multiply by the internal arrangements of the block.
- Keep some items apart: total minus together.
- Distribute n identical items into r boxes: (n + r - 1) C (r - 1) if boxes may be empty, (n - 1) C (r - 1) if each gets at least one.
- Diagonals of an n-sided polygon: n(n - 3) / 2. Triangles from n points with p collinear: nC3 - pC3.
- Rectangles in an m × n grid of squares: (m+1)C2 × (n+1)C2.
- Derangements for n = 3, 4, 5 are 2, 9, 44.
- nCr = nC(n - r) and nCr = nCs implies r = s or r + s = n.

**Binomial theorem**

```math
(x + y)^n = \sum_{r=0}^{n} {}^{n}C_{r}\, x^{n-r} y^{r},\qquad T_{r+1} = {}^{n}C_{r}\, x^{n-r} y^{r}
```

- Sum of all coefficients: put x = 1. Sum of even-place and of odd-place coefficients are each 2^(n-1).
- Middle term: n even gives T(n/2 + 1). n odd gives two middle terms, T((n+1)/2) and T((n+3)/2).
- Term independent of x: write the general term, set the power of x to 0, solve for r.
- Greatest term: find r from T(r+1) / T(r) = ((n - r + 1) / r) × |y / x| ≥ 1.
- For (1 + x)^n with small x, the first two terms give 1 + nx, which also helps in approximation questions.

**Matrices and determinants**

```math
|AB| = |A||B|,\qquad |kA| = k^n |A|,\qquad A\,(\operatorname{adj}A) = |A|\,I,\qquad |\operatorname{adj}A| = |A|^{n-1}
```

- A^(-1) = adj(A) / |A|, which exists only when |A| ≠ 0. Also (AB)^(-1) = B^(-1) A^(-1) and (AB)^T = B^T A^T.
- Row operation R_i → R_i + k R_j leaves the determinant unchanged. Swapping two rows flips its sign. Two identical or proportional rows give 0.
- Take a common factor out of a row before expanding. Expand along the row or column with the most zeros.
- A skew-symmetric matrix of odd order has determinant 0.
- Special types: idempotent A² = A, involutory A² = I, nilpotent A^k = 0 for some k.
- Linear systems AX = B: unique solution if |A| ≠ 0 (Cramer's rule). For a homogeneous system AX = 0, a non-trivial solution exists exactly when |A| = 0.
- If |A| = 0, check consistency by comparing rank of A with rank of the augmented matrix: equal gives infinitely many solutions, different gives none.
- A 2 × 2 inverse in seconds: swap the diagonal entries, negate the off-diagonal ones, divide by the determinant.

## Coordinate geometry

Learn the conic table below by heart. Most tangent and normal questions are a direct substitution into it.

**Points and lines**

```math
\text{Section formula (internal): } \left(\frac{m x_2 + n x_1}{m+n},\ \frac{m y_2 + n y_1}{m+n}\right)
```

```math
\text{Distance of } (x_1, y_1) \text{ from } ax + by + c = 0:\quad \frac{|a x_1 + b y_1 + c|}{\sqrt{a^2 + b^2}}
```

```math
\tan\theta = \left|\frac{m_1 - m_2}{1 + m_1 m_2}\right|
```

- External division: use (m x2 - n x1) / (m - n). Midpoint is the m = n case. Centroid is the average of the three vertices.
- Area of a triangle = (1/2) |x1(y2 - y3) + x2(y3 - y1) + x3(y1 - y2)|. Three points are collinear when this is 0.
- Parallel lines: m1 = m2. Perpendicular lines: m1 m2 = -1.
- Distance between parallel lines ax + by + c1 = 0 and ax + by + c2 = 0 is |c1 - c2| / √(a² + b²).
- A line through the intersection of L1 = 0 and L2 = 0 is L1 + λ L2 = 0. Use it instead of solving for the intersection point.
- Foot of the perpendicular or reflection of (x1, y1) in ax + by + c = 0: (x - x1)/a = (y - y1)/b = -(a x1 + b y1 + c) / (a² + b²) gives the foot. The reflection uses twice that value.

**Pair of straight lines** (ax² + 2hxy + by² = 0 passes through the origin)

- Angle between the lines: tanθ = 2√(h² - ab) / |a + b|.
- Perpendicular if a + b = 0. Coincident if h² = ab. Real lines need h² ≥ ab.
- The general second-degree equation ax² + 2hxy + by² + 2gx + 2fy + c = 0 is a pair of lines when abc + 2fgh - af² - bg² - ch² = 0.

**Circle**

```math
x^2 + y^2 + 2gx + 2fy + c = 0:\quad \text{centre } (-g, -f),\quad r = \sqrt{g^2 + f^2 - c}
```

- Circle with diameter endpoints (x1, y1) and (x2, y2): (x - x1)(x - x2) + (y - y1)(y - y2) = 0.
- Tangent at (x1, y1): replace x² by x x1, y² by y y1, 2x by (x + x1), 2y by (y + y1). Length of tangent from an outside point = √S1 (put the point into the circle equation).
- Line y = mx + c touches x² + y² = a² when c² = a² (1 + m²).
- Two circles with centre distance d: d > r1 + r2 gives 4 common tangents, d = r1 + r2 gives 3, between |r1 - r2| and r1 + r2 gives 2, d = |r1 - r2| gives 1, smaller gives 0.
- Radical axis of two circles: S1 - S2 = 0. Chord of contact from an outside point: T = 0.

**Conics at a glance** (standard forms, a > 0)

| Property                          | Parabola y² = 4ax                                           | Ellipse x²/a² + y²/b² = 1 (a > b) | Hyperbola x²/a² - y²/b² = 1 |
| --------------------------------- | ----------------------------------------------------------- | --------------------------------- | --------------------------- |
| Eccentricity e                    | 1                                                           | √(1 - b²/a²)                      | √(1 + b²/a²)                |
| Focus / foci                      | (a, 0)                                                      | (±ae, 0)                          | (±ae, 0)                    |
| Directrix                         | x = -a                                                      | x = ±a/e                          | x = ±a/e                    |
| Latus rectum length               | 4a                                                          | 2b²/a                             | 2b²/a                       |
| Parametric point                  | (at², 2at)                                                  | (a cosθ, b sinθ)                  | (a secθ, b tanθ)            |
| Tangent at (x1, y1)               | y y1 = 2a(x + x1)                                           | x x1/a² + y y1/b² = 1             | x x1/a² - y y1/b² = 1       |
| Tangent with slope m              | y = mx + a/m                                                | y = mx ± √(a²m² + b²)             | y = mx ± √(a²m² - b²)       |
| Tangency condition for y = mx + c | c = a/m                                                     | c² = a²m² + b²                    | c² = a²m² - b²              |
| Normal at (x1, y1)                | y - y1 = -(y1/2a)(x - x1); with slope m: y = mx - 2am - am³ | a²x/x1 - b²y/y1 = a² - b²         | a²x/x1 + b²y/y1 = a² + b²   |

- Parabola: focal distance of (x1, y1) is x1 + a. Tangent at parameter t is ty = x + at². For a focal chord, t1 t2 = -1.
- Ellipse: sum of focal distances is 2a. Hyperbola: difference of focal distances is 2a. Asymptotes of the hyperbola are y = ±(b/a)x.
- Rectangular hyperbola: a = b, e = √2, and xy = c² is its equation when the asymptotes are the axes.
- For the other orientation (x² = 4ay, or the major axis along y), swap the roles of x and y everywhere.

## Calculus

Limits and integration are where most marks are won or lost. Memorise the standard limits and the definite-integral properties; they turn long problems into two lines.

**Standard limits** (x → 0 unless stated)

```math
\frac{\sin x}{x} \to 1,\quad \frac{\tan x}{x} \to 1,\quad \frac{1 - \cos x}{x^2} \to \frac{1}{2},\quad \frac{e^x - 1}{x} \to 1,\quad \frac{\ln(1+x)}{x} \to 1
```

```math
\frac{a^x - 1}{x} \to \ln a,\quad (1+x)^{1/x} \to e,\quad \left(1 + \frac{k}{x}\right)^x \to e^k\ (x \to \infty),\quad \frac{x^n - a^n}{x - a} \to n a^{n-1}\ (x \to a)
```

- 0/0 or ∞/∞: apply L'Hôpital's rule (differentiate top and bottom) or factor and cancel.
- x → ∞ for a ratio of polynomials: compare the highest powers. Equal degrees give the ratio of leading coefficients, a lower degree on top gives 0.
- 1^∞ form: lim f^g = e^(lim g (f - 1)).
- Left and right limits: write |x| as -x for x < 0 and x for x > 0, and compute each side.
- Continuity at a: left limit = right limit = f(a).
- IVT: if f is continuous on \[a, b\] and f(a), f(b) have opposite signs, f has a root in (a, b). Use it to locate roots, not to find them.
- Rolle's theorem: f continuous on \[a, b\], differentiable on (a, b), f(a) = f(b) gives f'(c) = 0 for some c in (a, b).
- Mean Value Theorem: f'(c) = (f(b) - f(a)) / (b - a) for some c in (a, b).

**Derivatives**

| f(x)    | f'(x)        | f(x)    | f'(x)          |
| ------- | ------------ | ------- | -------------- |
| x^n     | n x^(n-1)    | sin⁻¹x  | 1 / √(1 - x²)  |
| e^x     | e^x          | cos⁻¹x  | -1 / √(1 - x²) |
| a^x     | a^x ln a     | tan⁻¹x  | 1 / (1 + x²)   |
| ln x    | 1 / x        | sec x   | sec x tan x    |
| log_a x | 1 / (x ln a) | cosec x | -cosec x cot x |
| sin x   | cos x        | tan x   | sec²x          |
| cos x   | -sin x       | cot x   | -cosec²x       |

- Product: (uv)' = u'v + uv'. Quotient: (u/v)' = (u'v - uv') / v². Chain: d/dx f(g(x)) = f'(g(x)) g'(x).
- For y = f(x)^g(x), take ln of both sides first (logarithmic differentiation).
- Parametric: dy/dx = (dy/dt) / (dx/dt). Implicit: differentiate both sides, treat y as a function of x.

**Applications of differentiation**

- Tangent at (x1, y1): y - y1 = m (x - x1) with m = dy/dx there. Normal slope = -1/m.
- Function increases where f' > 0 and decreases where f' < 0.
- Maxima and minima: solve f' = 0, then f'' < 0 gives a maximum and f'' > 0 a minimum. Check the endpoints for a closed interval.
- a sin x + b cos x ranges between -√(a² + b²) and √(a² + b²).
- Fixed sum, maximum product when the numbers are equal (AM ≥ GM). Fixed perimeter, a square has the greatest area among rectangles. Fixed area, a square has the smallest perimeter.

**Integration: standard forms**

| Integrand    | Result (+ C)     | Integrand      | Result (+ C)                          |
| ------------ | ---------------- | -------------- | ------------------------------------- |
| x^n (n ≠ -1) | x^(n+1) / (n+1)  | 1 / (a² + x²)  | (1/a) tan⁻¹(x/a)                      |
| 1 / x        | ln of absolute x | 1 / √(a² - x²) | sin⁻¹(x/a)                            |
| e^x          | e^x              | 1 / (x² - a²)  | (1/2a) ln of absolute (x - a)/(x + a) |
| a^x          | a^x / ln a       | 1 / (a² - x²)  | (1/2a) ln of absolute (a + x)/(a - x) |
| sec²x        | tan x            | 1 / √(x² ± a²) | ln of absolute (x + √(x² ± a²))       |
| sec x tan x  | sec x            | √(a² - x²)     | (x/2)√(a² - x²) + (a²/2) sin⁻¹(x/a)   |

- Also: ∫ sin x = -cos x, ∫ cos x = sin x, ∫ cosec²x = -cot x, ∫ tan x = ln of absolute sec x, ∫ cot x = ln of absolute sin x.
- ∫ f'(x) / f(x) dx = ln of absolute f(x). Spot the numerator being the derivative of the denominator.
- ∫ e^x \[f(x) + f'(x)\] dx = e^x f(x). This is the fastest route for many "by parts" questions.
- ∫ e^(ax) sin bx dx = e^(ax) (a sin bx - b cos bx) / (a² + b²). For cos bx use e^(ax) (a cos bx + b sin bx) / (a² + b²).
- By parts: ∫ u v dx = u ∫ v dx - ∫ (u' ∫ v dx) dx. Choose u by ILATE: Inverse trig, Log, Algebraic, Trig, Exponential.
- Substitution: let t be the inner function whose derivative also appears. Partial fractions: split proper rational functions first, and divide first if the degree on top is not lower.

**Definite integrals: properties that save time**

```math
\int_a^b f(x)\,dx = \int_a^b f(a + b - x)\,dx
```

```math
\int_{-a}^{a} f(x)\,dx = \begin{cases} 2\int_0^a f(x)\,dx & f \text{ even} \\ 0 & f \text{ odd} \end{cases}
```

- Add the original and the "a + b - x" version, then divide by 2. This solves integrals like ∫₀^(π/2) sin x / (sin x + cos x) dx = π/4 in one line.
- Periodic function with period T: ∫₀^(nT) f = n ∫₀^T f.
- ∫₀^(π/2) f(sin x) dx = ∫₀^(π/2) f(cos x) dx.
- ∫₀^π x f(sin x) dx = (π/2) ∫₀^π f(sin x) dx.
- ∫₀^(π/2) ln(sin x) dx = -(π/2) ln 2.
- Wallis for ∫₀^(π/2) sin^n x dx (same value for cos^n): multiply (n-1)/n × (n-3)/(n-2) × ... down to 1/2 or 2/3, and include an extra π/2 only when n is even. Example: n = 4 gives (3/4)(1/2)(π/2) = 3π/16.
- Leibniz: d/dx of ∫ from g(x) to h(x) of f(t) dt = f(h(x)) h'(x) - f(g(x)) g'(x).

**Area**

- Area under y = f(x) from a to b: ∫ |f(x)| dx. Between two curves: ∫ (upper - lower) dx over the interval, with limits at their intersections.
- Draw a rough sketch first; sign errors come from guessing which curve is on top.
- Ready results: circle πr², ellipse πab, parabola y² = 4ax cut by its latus rectum 8a²/3, region between y² = 4ax and x² = 4by is 16ab/3.

## Trigonometry

Four things carry this topic: multiple-angle identities, the principal-value ranges of inverse trig, general solutions, and the triangle formulas.

**Standard angle values**

| Angle | 0°  | 30°  | 45°  | 60°  | 90°         |
| ----- | --- | ---- | ---- | ---- | ----------- |
| sin   | 0   | 1/2  | 1/√2 | √3/2 | 1           |
| cos   | 1   | √3/2 | 1/√2 | 1/2  | 0           |
| tan   | 0   | 1/√3 | 1    | √3   | not defined |

Trick: sin of the five angles is √0/2, √1/2, √2/2, √3/2, √4/2. Cos is the same list reversed.

**Identities**

```math
\sin 2A = 2\sin A\cos A,\quad \cos 2A = \cos^2 A - \sin^2 A = 2\cos^2 A - 1 = 1 - 2\sin^2 A,\quad \tan 2A = \frac{2\tan A}{1 - \tan^2 A}
```

```math
\sin 3A = 3\sin A - 4\sin^3 A,\qquad \cos 3A = 4\cos^3 A - 3\cos A
```

```math
\sin C + \sin D = 2\sin\frac{C+D}{2}\cos\frac{C-D}{2},\qquad \cos C + \cos D = 2\cos\frac{C+D}{2}\cos\frac{C-D}{2}
```

- sin²A + cos²A = 1, 1 + tan²A = sec²A, 1 + cot²A = cosec²A.
- sin(A ± B) = sin A cos B ± cos A sin B. cos(A ± B) = cos A cos B ∓ sin A sin B. tan(A ± B) = (tan A ± tan B) / (1 ∓ tan A tan B).
- Half angle: sin²(A/2) = (1 - cos A) / 2 and cos²(A/2) = (1 + cos A) / 2.
- Useful values: sin 15° = (√6 - √2)/4, cos 15° = (√6 + √2)/4, tan 15° = 2 - √3, sin 18° = (√5 - 1)/4, cos 36° = (√5 + 1)/4.
- sin θ sin(60° - θ) sin(60° + θ) = (sin 3θ)/4, and cos 20° cos 40° cos 80° = 1/8.
- Chain of cosines: cos A cos 2A cos 4A = sin 8A / (8 sin A).
- If A + B + C = π: tan A + tan B + tan C = tan A tan B tan C, and cos A + cos B + cos C = 1 + 4 sin(A/2) sin(B/2) sin(C/2).

**Inverse trigonometric functions**

| Function  | Principal value range    |
| --------- | ------------------------ |
| sin⁻¹ x   | -π/2 to π/2              |
| cos⁻¹ x   | 0 to π                   |
| tan⁻¹ x   | -π/2 to π/2 (open)       |
| cot⁻¹ x   | 0 to π (open)            |
| sec⁻¹ x   | 0 to π, excluding π/2    |
| cosec⁻¹ x | -π/2 to π/2, excluding 0 |

- sin⁻¹ x + cos⁻¹ x = π/2 and tan⁻¹ x + cot⁻¹ x = π/2.
- sin⁻¹(-x) = -sin⁻¹ x, but cos⁻¹(-x) = π - cos⁻¹ x.
- tan⁻¹ x + tan⁻¹ y = tan⁻¹\[(x + y) / (1 - xy)\] when xy < 1. If xy > 1 with x, y > 0, add π.
- 2 tan⁻¹ x = sin⁻¹\[2x / (1 + x²)\] for |x| ≤ 1, and = cos⁻¹\[(1 - x²) / (1 + x²)\] for x ≥ 0.
- Common trap: sin(sin⁻¹ x) = x for |x| ≤ 1, but sin⁻¹(sin x) = x only when x lies in the principal range. Shift the angle into the range first.

**Trigonometric equations**

- sin θ = sin α gives θ = nπ + (-1)^n α. cos θ = cos α gives θ = 2nπ ± α. tan θ = tan α gives θ = nπ + α.
- sin²θ = sin²α, cos²θ = cos²α and tan²θ = tan²α all give θ = nπ ± α.
- a sin θ + b cos θ = c has a solution only if |c| ≤ √(a² + b²). Rewrite it as R sin(θ + φ) with R = √(a² + b²).
- When you square both sides or divide by a trig function, check the roots in the original equation.

**Triangles** (sides a, b, c opposite angles A, B, C; s = semi-perimeter; R = circumradius; r = inradius)

```math
\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = 2R,\qquad \cos A = \frac{b^2 + c^2 - a^2}{2bc}
```

```math
\Delta = \tfrac{1}{2}ab\sin C = \sqrt{s(s-a)(s-b)(s-c)},\qquad r = \frac{\Delta}{s},\qquad R = \frac{abc}{4\Delta}
```

- tan(A/2) = r / (s - a). sin(A/2) = √\[(s - b)(s - c) / (bc)\]. Projection rule: a = b cos C + c cos B.
- Median length: m_a² = (2b² + 2c² - a²) / 4.
- Right triangle: R = hypotenuse / 2 and r = (sum of legs - hypotenuse) / 2.
- Equilateral triangle of side a: area = (√3 / 4) a², R = a/√3, r = a / (2√3).
- Given two sides and a non-included angle, there may be 0, 1 or 2 triangles. Check with the sine rule.

**Heights and distances**

- Angles of elevation and depression to the same line are equal (alternate angles). Draw the figure and mark every right angle before writing equations.
- Two observation points on a line to the base, distance d apart, with elevations α (nearer) and β (farther): height h = d / (cot β - cot α).
- If the elevations at distances p and q from the base, on the same line, are complementary, the height is √(pq).
- Standard tan values to remember: tan 30° = 1/√3, tan 45° = 1, tan 60° = √3.

## Exam-time tricks

NIMCET maths is multiple choice, so the options are information. Use them before you grind through a full solution.

1. **Test the options.** For "which value satisfies..." or "the root is...", substitute the options, starting with the simplest number.
2. **Plug in special values.** For identities and general-form answers, try x = 0, 1 or -1, n = 1 or 2, or angles like 30° and 45°. Two substitutions usually eliminate three options.
3. **Check small cases for counting.** Verify a P&C or series formula at n = 1 and n = 2 before trusting it.
4. **Use symmetry.** An odd function over a symmetric interval integrates to 0. A symmetric expression in roots can be written with sum and product.
5. **Sanity-check the answer.** A probability lies in \[0, 1\], a variance is never negative, an area is positive, a count is a whole number, and a log argument is positive.
6. **Cap your time.** If you have no approach after about 30 seconds, mark the question and move on. Come back after the easy marks are safe.

**Common traps**

| Trap                                    | What to do                                                |
| --------------------------------------- | --------------------------------------------------------- |
| Mixing up nPr and nCr                   | Ask whether swapping two chosen items gives a new outcome |
| Forgetting the log domain               | Check each root against "argument > 0"                    |
| Squaring or dividing by a trig function | Test roots in the original equation                       |
| sin⁻¹(sin x) = x assumed                | Shift x into the principal range first                    |
| "At least one" computed directly        | Use 1 - P(none)                                           |
| Mean deviation about the wrong centre   | Read whether it asks about mean or median                 |
| Mixing up tangent and normal slopes     | Normal slope = -1 / tangent slope                         |
| Determinant of kA                       | Multiply by k^n, not k, for an n × n matrix               |
| Sign error in area between curves       | Sketch first and subtract lower from upper                |

**Memorise cold, so you never calculate them mid-exam:** squares up to 30, cubes up to 15, factorials up to 8, the nCr values up to 10C5, the standard angle table, and the standard limits and integrals above.

The marking scheme (including negative marking) and the exact paper length are fixed in the official NIMCET notification, so check it when it is published and adjust how much you guess. In your mocks, record the time you spend on maths separately from the other sections and adjust the split from your own data.
