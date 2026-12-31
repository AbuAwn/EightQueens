# Eight Queens (Blood Edition)

A native GPU-accelerated remake of [AbuAwn/EightQueens](https://github.com/AbuAwn/EightQueens) built in **[Blood](https://github.com/anomalyco/blood)** (`v0.0.29`), styled after the official Blood UI examples (`ui`, `ui.app`, `motion`).

## Features

- **Pure-Blood solver (`queens.blood`):** Finds all **92 valid solutions** via backtracking and deduplicates them under rotations (90°/180°/270°) and horizontal reflection into the **12 fundamental solutions** (`11 × 8 + 1 × 4 = 92`).
- **4×3 overview grid:** Displays all 12 fundamental solutions simultaneously with compact permutations (`15863724`) and highlights the unique 180°-symmetric solution (`180° · 4`).
- **Interactive inspector:**
  - Enlarged board with algebraic coordinates (`a–h`, `1–8`), live validity badge, and hover ray isolation for any queen.
  - Rotation selector (`0°`, `90°`, `180°`, `270°`), horizontal flip, attack rays toggle, and **Crimson / Ivory** queen themes.
  - `Orbit: X/8` uniqueness strip distinguishing unique vs. duplicate dihedral variants.
- **Interactive blood drops:** 14 spring-coupled hanging drips along the header bar that stretch and sway toward the cursor, plus velocity-stretched droplet trails and click splashes (toggleable via **Blood drops**).

## Scala (Processing) vs. Blood

Side-by-side comparison based on the original `src/main/scala/Main.scala` and this Blood implementation:

| Aspect | Scala 2.13 + Processing | Blood `v0.0.29` |
|---|---|---|
| **Runtime & output** | JVM + `sbt` + `core.jar` (1.0 MB) | Single native binary (`1.7 MB`, no GC, no VM) |
| **Memory safety** | Garbage collector (JVM) | Compile-time ownership (`@derive(Copy)`, `mut`/`move`), zero GC |
| **Search algorithm** | Scans all `8! = 40,320` permutations (`col.permutations.filter`) | Backtracking with row/diagonal occupancy arrays (`queens.blood`) |
| **Board representation** | `List[Int]` (heap-allocated linked lists, 1-indexed) | Fixed-size value struct `Board { cols: [u8; 8] }` (8 bytes, `Copy`) |
| **Graphics & assets** | Processing raster canvas + 3 external bitmaps (`reina.png`, `cuadrado-*.jpg`) | Native GPU vector rendering (`ui` + Metal on macOS), zero image assets |
| **Interactivity** | Static single-frame render (`noLoop()`) | Retained-mode Elm-style `State`/`Msg` UI, hover ray isolation, dihedral inspector, spring-animated blood drops |
| **Board grid fix** | Draws row `y = 2` twice (16 boards drawn) | Draws exact `3 × 4 = 12` boards |
| **Tests & static checks** | No built-in tests | 7 built-in tests (`blood test`), incremental `blood check`, `blood lint` (0 findings), including GPU canvas budget assertions (`c.dropped() == 0`) |
| **Lines of code** | `Main.scala`: 84 lines (80 non-empty/non-comment) | `queens.blood`: 245 lines (solver + helpers + 4 tests) · `main.blood`: 1,051 lines (native UI + physics + 3 tests) |
| **Integer overflow** | Wraps silently on JVM | Checked by default; explicit `@overflow(wrap)` required on PRNG bit-mixing |
| **Maturity** | Production-grade ecosystem | Early pre-alpha (`0.0.x`, breaking changes expected before 1.0) |

### Code comparison: rotation (`90°`)

**Scala (`Main.scala`):**
```scala
def rota(p: List[Int], n: Int = 1): List[Int] = {
  val ind = List(1, 2, 3, 4, 5, 6, 7, 8)
  var pR = p
  def rotar = pR.map(9 - _).zip(ind).map(_.swap).sortBy(_._2).map(_._1)
  for (i <- 1 to n) pR = rotar
  pR
}
```

**Blood (`queens.blood`):**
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

Scala's version reads cleanly as a functional pipeline, while Blood's operates directly on an 8-byte stack array with zero heap allocations and compile-time bounds/overflow safety.

## Requirements

- [Blood](https://github.com/anomalyco/blood) `v0.0.29+`
- macOS 15+ (Apple Silicon) with Xcode Command Line Tools (or Linux with Clang 19+ and `wgpu-native` — see Blood's `pkg/ui` requirements)

## Usage

```sh
blood check
blood lint
blood test
blood run
```

To build a standalone native binary:

```sh
blood build -o eight-queens
./eight-queens
```

## License

MIT
