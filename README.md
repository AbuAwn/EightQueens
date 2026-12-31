# [Eight Queens](https://en.wikipedia.org/wiki/Eight_queens_puzzle)
The Eight Queens problem is solved by graphing all fundamental solutions, where a fundamental solution represents all rotated and flipped versions of a placement of eight chess queens on an 8×8 chessboard.

This repository now includes **two implementations** of the exact same problem so you can compare them side by side:

- **Scala 2.13 + Processing** (original, at the repo root: [`src/main/scala/Main.scala`](src/main/scala/Main.scala))
- **Blood `v0.0.29` + native GPU UI** (in [`blood/`](blood/))

---

## Running the Scala version

To solve the problem, you must first install [sbt](https://www.scala-sbt.org/) and [scala](https://www.scala-lang.org/). Then, download the source files from GitHub using the following command:

`git clone https://github.com/AbuAwn/EightQueens.git`

Once the files are downloaded, you can run the program by executing the following command:

`sbt`

then

`run`

The program will print out a graph of all 92 possible solutions to the Eight Queens problem. Each board in the graph represents a fundamental solution, and each of the 8 possible ways to rotate or flip a fundamental solution is a variant of that solution.

Here is a breakdown of the terms used in the paragraph:

* Fundamental solution: A placement of eight chess queens on an 8×8 chessboard such that no two queens can attack each other.
* Rotated solution: A solution that is obtained by rotating the fundamental solution by 90, 180, or 270 degrees.
* Flipped solution: A solution that is obtained by flipping the fundamental solution horizontally or vertically.
* Variant: A rotated or flipped solution of a fundamental solution.

*Note*:

Eleven of twelve fundamental solutions generate 8 variants each (through rotation and reflection), but one of them is symmetric under 180° rotation and therefore only generates 4 variants. This gives a total of `11 x 8 + 1 x 4 = 92` distinct solutions.

![Alt text](8Queens.png)

---

## Running the Blood version

See [`blood/README.md`](blood/README.md) for details. With [Blood](https://github.com/anomalyco/blood) `v0.0.29+` installed:

```sh
cd blood
blood check
blood lint
blood test
blood run
```

Features in the Blood variant:
- Pure-Blood backtracking solver (`blood/queens.blood`) finding all 92 solutions and reducing them to the 12 fundamental ones (`11 × 8 + 1 × 4 = 92`).
- Native GPU desktop UI (`ui`, `ui.app`, `motion`) styled after the official Blood UI examples: dark obsidian theme, squircle cards, crimson accent, animated progress bar, and vector Gouraud-shaded queen crowns (zero external image assets).
- Interactive 4×3 overview grid + inspector with algebraic coordinates (`a–h`, `1–8`), hover ray isolation, `Orbit: X/8` uniqueness strip, rotations (`0°/90°/180°/270°`), horizontal flip, crimson/ivory queens toggle, and live `valid` verification.
- Interactive cursor-reactive blood drops (14 spring-coupled hanging drips + droplet trails and click splashes, toggleable via **Blood drops**).

---

## Scala vs. Blood: A Didactic Comparison

Using the **same mathematical problem** in both languages makes the trade-offs between a mature functional/JVM language (Scala) and an ownership-checked native systems language (Blood) concrete and easy to read.

### 1. Big-picture comparison

| Concept | Scala 2.13 + Processing | Blood `v0.0.29` | What it teaches you |
|---|---|---|---|
| **Execution model** | JVM bytecode (`sbt` + `core.jar`, `1.0 MB`) | Native machine code via LLVM (`1.7 MB` single binary) | Scala trades startup/runtime weight for portability and a massive JVM ecosystem; Blood compiles straight to a self-contained binary. |
| **Memory management** | Tracing garbage collector (JVM) | Compile-time ownership (`@derive(Copy)`, borrow / `mut` / `move`), no GC | In Scala you write values freely and let the GC reclaim short-lived lists. In Blood you think explicitly about value copies, borrows, and moves. |
| **Data representation** | `List[Int]` (linked list of boxed heap nodes) | `struct Board { cols: [u8; 8] }` (8 bytes inline, `Copy`) | Fixed-size value structs avoid pointer chasing and heap allocation completely. |
| **Algorithm** | Generates all `8! = 40,320` permutations and filters | Backtracking with `used_row`, `used_d1`, `used_d2` occupancy arrays | Expressive declarative pipelines are concise for small `N`; pruning with mutable arrays avoids checking invalid prefixes. |
| **Mutability syntax** | `val` (immutable) vs `var` (mutable) | `let` (mutable by default locally); explicit `mut` on params/calls | Blood makes *aliasing/mutation across function calls* visible at the call site (`f(mut x)`). |
| **Integer overflow** | Wraps silently (`Int`/`Long` on JVM) | Checked by default (traps); opt in with `@overflow(wrap)` | In Blood, `blood lint` even caught the unchecked `u64` multiply in our PRNG (`next_rand`) before runtime. |
| **Graphics & UI** | Processing immediate-mode `draw()` with `noLoop()` + 3 raster images (`reina.png`, `cuadrado-*.jpg`) | Retained-mode Elm-style `State`/`Msg` GPU UI (`ui` + Metal on macOS), pure vector geometry | Zero external image assets; UI reacts to state updates, hover, and spring physics. |
| **Verification** | No built-in tests in this repo | 7 built-in tests (`blood test`), `blood check`, `blood lint` (0 findings) | Tests sit right next to the code and even verify GPU canvas limits (`c.dropped() == 0`). |
| **Code size (this repo)** | `Main.scala`: 84 lines (80 non-empty/non-comment) | `queens.blood`: 245 lines (solver + formatters + 4 tests)<br>`main.blood`: 1,051 lines (GPU UI + physics + 3 tests) | Scala wins on brevity for quick sketches; Blood invests more explicit structure for performance, safety, and full interactive UI. |
| **Ecosystem maturity** | Mature, production-proven | Early pre-alpha (`0.0.x`, breaking changes before 1.0) | Use Scala for production JVM apps today; explore Blood to learn modern ownership, effects, and native tooling. |

---

### 2. Code walkthrough: Same task, two mindsets

#### A. Checking if a board is a valid solution

**Scala (`src/main/scala/Main.scala`) — declarative collection pipeline:**
```scala
def esSolucion(solucion: List[Int]): Boolean = {
  def n = solucion.length
  val columnas = (1 to n).toList
  val seRepiteHorizontal  = solucion == solucion.distinct
  def proyectaDiagonales1 = solucion.zip(columnas).map(e => e._1 - e._2)
  val seRepiteDiagonales1 = proyectaDiagonales1 == proyectaDiagonales1.distinct
  def proyectaDiagonales2 = solucion.zip(columnas).map(e => e._1 + e._2)
  val seRepiteDiagonales2 = proyectaDiagonales2 == proyectaDiagonales2.distinct
  seRepiteHorizontal && seRepiteDiagonales1 && seRepiteDiagonales2
}
```
- **Why it's great:** Reads almost like the mathematical definition of the puzzle—two queens share a diagonal iff `row - col` or `row + col` collides.
- **Hidden cost:** Allocates several temporary `List`s (`columnas`, `zip`, `map`, `distinct`) on every single call.

**Blood (`blood/queens.blood`) — zero-allocation pairwise check:**
```rust
pub fn is_solution(b: Board) -> bool {
    for i in 0..8u64 {
        let ri = b.cols[i].to_i64()
        if ri < 1 || ri > 8 {
            return false
        }
        for j in (i + 1)..8u64 {
            let rj = b.cols[j].to_i64()
            if ri == rj {
                return false
            }
            let dc = j.to_i64() - i.to_i64()
            let dr = rj - ri
            if dr == dc || dr == -dc {
                return false
            }
        }
    }
    true
}
```
- **Why it's great:** Zero heap allocations, exits immediately on the first conflict, validates bounds (`1..=8`), and uses explicit integer conversions (`to_i64()`) with no silent coercion.
- **Trade-off:** More verbose than `.distinct`, because you describe the exact loop instead of relying on collection combinators.

---

#### B. Rotating a board by 90°

**Scala (`src/main/scala/Main.scala`) — transform, swap, and sort:**
```scala
def rota(p: List[Int], n: Int = 1): List[Int] = {
  val ind = List(1, 2, 3, 4, 5, 6, 7, 8)
  var pR = p
  def rotar = pR.map(9 - _).zip(ind).map(_.swap).sortBy(_._2).map(_._1)
  for (i <- 1 to n)
    pR = rotar
  pR
}
```

**Blood (`blood/queens.blood`) — direct index placement:**
```rust
pub fn rotate_90(b: Board) -> Board {
    let out: [u8; 8] = [0u8, 0u8, 0u8, 0u8, 0u8, 0u8, 0u8, 0u8]
    for i in 0..8u64 {
        let new_col = (8u8 - b.cols[i]).to_u64()
        out[new_col] = (i + 1u64).to_u8()
    }
    Board { cols: out }
}
```
- **Key lesson:** Both compute the exact same mathematical mapping (`new_col = 8 - row`, `out[new_col] = col`). Scala re-sorts a list of pairs (`O(n log n)` + allocations), while Blood writes each queen straight into its destination slot in a fixed 8-byte stack array (`O(n)`, zero allocations).

---

#### C. Searching for all 92 solutions

- **Scala (`Main.scala`):**
  ```scala
  var fundamentales = fund(col.permutations.filter(esSolucion(_)).toList)
  ```
  *One line!* It generates all `8! = 40,320` permutations and filters them with `esSolucion`. That's brilliantly concise for a classroom/demo `N = 8` problem.
- **Blood (`queens.blood`):**
  Uses `solve_backtrack` with three fixed-size boolean arrays (`used_row`, `used_d1`, `used_d2`), pruning invalid branches immediately instead of generating dead-end permutations. It also replaces a manual `dup = false; break` loop with Blood's idiomatic `let dup = for ... { ... break true } else { false }` (suggested by `blood lint`!).

---

#### D. Real bugs caught by refactoring & tooling

Moving this project from Scala to Blood surfaced three genuinely instructive lessons:
1. **Duplicate grid row in `Main.scala`:**
   Line 73 computes `(0 to 3).map((_, 0)) ++ (0 to 3).map((_, 1)) ++ (0 to 3).map((_, 2)) ++ (0 to 3).map((_, 2))`, drawing 16 boards (overlapping row `2` twice). In `blood/main.blood`, nested `0..3` × `0..4` loops draw the exact 12 fundamental boards.
2. **GPU triangle budget (`CTX_TRIS = 128`):**
   In the first Blood draft, drawing the 64 board squares inside the same canvas consumed `64 × 2 = 128` triangles—silently dropping every queen triangle! Splitting squares into native `v.rect` quads (`0` triangles) left all 128 triangles for the 8 Gouraud-shaded queens (`56 / 128`), and we locked that guarantee in with unit tests asserting `c.dropped() == 0`.
3. **Explicit integer overflow (`@overflow(wrap)`):**
   When writing the tiny LCG PRNG for blood droplet splashes (`next_rand`), `blood lint` flagged `unchecked_hash_mul` because unchecked `u64` multiplication traps in Blood instead of wrapping silently like on the JVM. Adding `@overflow(wrap)` makes the intentional wrap explicit.

---

### 3. When would you choose each?

- **Choose Scala** when you want concise high-level functional pipelines, fast prototyping, a rich JVM ecosystem (Spark, Akka, libraries, IDEs), and production stability.
- **Choose Blood** when you want native speed with no garbage collector, explicit ownership/effects/overflow semantics, built-in testing + linting, and zero-dependency binaries (keeping in mind it is still early pre-alpha).

## License

MIT
