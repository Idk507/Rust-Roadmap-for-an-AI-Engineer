# 🦀 Rust Roadmap for an AI Engineer (coming from Python)

> Track progress by checking boxes (`- [x]`) and committing to this repo as you go.
> Estimated total time: **10–14 weeks** at ~1–2 hrs/day. Adjust freely.

---

## How to use this file
- Check off items as `- [x]` when done.
- Each phase ends with a **checkpoint project** — don't move on until you can build it without copy-pasting.
- Keep a `/notes` folder and a `/projects` folder in this repo as you go.

---

## Phase 0 — Setup (Day 1)

- [ ] Install Rust via `rustup` (https://rustup.rs)
- [ ] Install `rust-analyzer` extension (VS Code) or configure your editor
- [ ] Run `cargo --version`, `rustc --version`
- [ ] Learn `cargo new`, `cargo run`, `cargo build`, `cargo check`, `cargo fmt`, `cargo clippy`
- [ ] Skim the official docs map: https://www.rust-lang.org/learn
- [ ] Bookmark **The Rust Book** (https://doc.rust-lang.org/book/) — your primary text
- [ ] Bookmark **Rustlings** (https://github.com/rust-lang/rustlings) — hands-on exercises

**Mindset note (Python → Rust):** Rust trades Python's runtime flexibility for compile-time guarantees. Expect the compiler to feel strict at first — it's doing the work a Python linter, type checker, and garbage collector would normally do for you, all at once, before your code even runs.

---

## Phase 1 — Core Language Fundamentals (Weeks 1–2)

Work through **The Rust Book, Ch. 1–10** + parallel **Rustlings** exercises.

- [ ] Variables, mutability (`let`, `let mut`, shadowing)
- [ ] Scalar & compound types (integers, floats, tuples, arrays)
- [ ] Functions, expressions vs statements
- [ ] Control flow: `if`, `loop`, `while`, `for`
- [ ] **Ownership** (the big one — spend extra time here)
- [ ] **Borrowing & references** (`&`, `&mut`)
- [ ] **Slices** (`&str`, `&[T]`)
- [ ] Structs + methods (`impl` blocks)
- [ ] Enums + `match` (compare to Python's lack of real enums / pattern matching)
- [ ] `Option<T>` and `Result<T, E>` — Rust's replacement for `None`/exceptions
- [ ] Error handling: `?` operator, `unwrap`, `expect`, custom errors
- [ ] Modules, crates, `use`, project structure (`mod.rs` vs `lib.rs`/`main.rs`)
- [ ] Common collections: `Vec<T>`, `HashMap<K, V>`, `String` vs `&str`

**Python comparison cheat-sheet to write yourself:**
- [ ] `list` → `Vec<T>`
- [ ] `dict` → `HashMap<K, V>`
- [ ] `None` → `Option<T>`
- [ ] `try/except` → `Result<T, E>` + `?`
- [ ] duck typing → traits (later)

### ✅ Checkpoint Project 1
- [ ] **CLI Word Frequency Counter** — read a text file, count word frequencies, print top N. Forces you to use ownership, `HashMap`, `String`, error handling, and file I/O.

---

## Phase 2 — Intermediate Rust (Weeks 3–4)

Continue **The Rust Book, Ch. 10–13, 17–18**.

- [ ] **Traits** (Rust's interfaces — compare to Python ABCs/protocols)
- [ ] Generics (`fn largest<T: PartialOrd>(...)`)
- [ ] Trait objects (`dyn Trait`) vs generics (static vs dynamic dispatch)
- [ ] Lifetimes (`'a`) — why the compiler needs them, basic annotation
- [ ] Closures & `Fn`, `FnMut`, `FnOnce`
- [ ] Iterators — `map`, `filter`, `fold`, `collect`, lazy evaluation
- [ ] Smart pointers: `Box<T>`, `Rc<T>`, `RefCell<T>` (interior mutability)
- [ ] `derive` macros: `Debug`, `Clone`, `PartialEq`, `Serialize`/`Deserialize` (serde)
- [ ] Testing in Rust: `#[test]`, `cargo test`, integration tests
- [ ] Cargo workspaces (multi-crate projects)
- [ ] Publishing/using crates from crates.io

### ✅ Checkpoint Project 2
- [ ] **JSON-based Todo CLI App** using `serde` + `clap` for argument parsing, with tests. Practices traits, error handling, generics, and the crate ecosystem.

---

## Phase 3 — Systems & Memory Concepts (Week 5)

This is where Rust really diverges from Python — go slow.

- [ ] Stack vs heap deep dive
- [ ] `Copy` vs `Clone` vs `Move` semantics
- [ ] How ownership prevents data races (read: "Fearless Concurrency" chapter)
- [ ] Unsafe Rust basics — what it is, when it's needed, why it's rare (Ch. 19)
- [ ] `Arc<T>` and `Mutex<T>` for shared state across threads
- [ ] Read: **"Rust for Rustaceans"** (Jon Gjengset) — optional but excellent, or at least his YouTube videos

### ✅ Checkpoint Project 3
- [ ] **Multi-threaded file/directory scanner** — recursively scan a directory, compute file hashes in parallel using threads + `Arc<Mutex<_>>` or channels (`mpsc`).

---

## Phase 4 — Async Rust (Week 6)

Relevant for building AI services/APIs in Rust.

- [ ] `async`/`await` fundamentals
- [ ] `tokio` runtime basics (`#[tokio::main]`, spawning tasks)
- [ ] `Future` trait conceptually (don't over-engineer understanding yet)
- [ ] Channels: `tokio::sync::mpsc`, `oneshot`
- [ ] Basic async HTTP requests with `reqwest`
- [ ] Compare mental model to Python's `asyncio`

### ✅ Checkpoint Project 4
- [ ] **Async web scraper** — fetch N URLs concurrently with `tokio` + `reqwest`, aggregate results, handle timeouts/errors gracefully.

---

## Phase 5 — Rust for AI/ML Engineering (Weeks 7–9)

This is the part tailored to you as an **AI Engineer**. Rust's role in AI today is mostly: fast inference, tokenization, data pipelines, serving infra, and WASM-based ML — not training research models (that's still Python/PyTorch/JAX territory).

- [ ] Explore **`ndarray`** — NumPy-equivalent for Rust (arrays, broadcasting, linear algebra)
- [ ] Explore **`polars`** — blazing-fast DataFrame library (Pandas equivalent, has a Python binding too — great bridge)
- [ ] Explore **`candle`** (by Hugging Face) — a minimalist ML framework in Rust; run inference on real models
- [ ] Explore **`tokenizers`** (Hugging Face, written in Rust) — understand why HF chose Rust here (speed)
- [ ] Explore **`burn`** — a deep learning framework in Rust (training + inference)
- [ ] Explore **`ort`** — ONNX Runtime bindings for Rust (deploy models trained in PyTorch)
- [ ] Build a simple **HTTP inference server**: `axum` or `actix-web` serving a model via `candle` or `ort`
- [ ] Learn **PyO3** — write Rust extensions callable from Python (huge for AI Engineers: speed up Python hot paths)
- [ ] Learn `maturin` — packaging Rust as installable Python wheels
- [ ] (Optional) Explore Rust + WASM (`wasm-pack`) for browser-side ML inference

### ✅ Checkpoint Project 5 (Capstone)
- [ ] **Rust-accelerated inference microservice**: Load a small ONNX or `candle`-compatible model, expose a `/predict` REST endpoint via `axum`, benchmark latency vs an equivalent Python (FastAPI + PyTorch) service. Write up the comparison in `README.md`.

### ✅ Checkpoint Project 6 (Bonus — ties Python + Rust together)
- [ ] **PyO3 speed-up module**: Take a slow Python function (e.g., a tokenizer, a distance metric, a data preprocessing loop) from a real project, rewrite the hot path in Rust, expose it via PyO3/maturin, benchmark the speedup.

---

## Phase 6 — Production-Grade Rust (Weeks 10–12, ongoing)

- [ ] Idiomatic error handling at scale: `thiserror`, `anyhow`
- [ ] Logging & tracing: `tracing` crate
- [ ] Config management: `config`, `dotenvy`
- [ ] Building CLIs properly: `clap` derive macros
- [ ] Dockerizing a Rust service (multi-stage builds for small images)
- [ ] Basic CI: GitHub Actions running `cargo test`, `cargo clippy`, `cargo fmt --check`
- [ ] Read some real-world idiomatic Rust codebases (e.g., `ripgrep`, `tokio`, `candle` source)
- [ ] Contribute a small PR to an open-source Rust ML crate (docs fix, small bug, etc.)

---

## Ongoing Practice
- [ ] Solve 2–3 problems/week on **Exercism Rust track** or **LeetCode (Rust)**
- [ ] Weekly: read one chapter of "Rust for Rustaceans" or one crate's docs
- [ ] Keep a `/notes/weekN.md` journal of what confused you and how you resolved it

---

## Core Resources
| Resource | Type | Use for |
|---|---|---|
| [The Rust Book](https://doc.rust-lang.org/book/) | Free book | Primary text, Phases 1–3 |
| [Rustlings](https://github.com/rust-lang/rustlings) | Exercises | Alongside the Book |
| [Rust by Example](https://doc.rust-lang.org/rust-by-example/) | Reference | Quick lookup |
| [Comprehensive Rust (Google)](https://google.github.io/comprehensive-rust/) | Course | Great for Python devs, has a "Rust for Python devs" angle |
| Jon Gjengset — YouTube / "Rust for Rustaceans" | Video/Book | Phase 3–6, deep dives |
| [tokio docs](https://tokio.rs/) | Docs | Phase 4 |
| [Hugging Face Candle repo](https://github.com/huggingface/candle) | Codebase | Phase 5 |
| [PyO3 User Guide](https://pyo3.rs/) | Docs | Phase 5 |
| [Are We Learning Yet?](https://www.arewelearningyet.com/) | Ecosystem tracker | Phase 5, staying current on Rust ML |

---

## Suggested repo structure
```
rust-learning/
├── rust-roadmap.md        <- this file
├── notes/
│   ├── week1.md
│   └── ...
└── projects/
    ├── 01-word-freq-cli/
    ├── 02-todo-cli/
    ├── 03-file-scanner/
    ├── 04-async-scraper/
    ├── 05-inference-service/
    └── 06-pyo3-speedup/
```

---

### Progress Tracker
- [ ] Phase 0 — Setup
- [ ] Phase 1 — Core Fundamentals
- [ ] Phase 2 — Intermediate Rust
- [ ] Phase 3 — Systems & Memory
- [ ] Phase 4 — Async Rust
- [ ] Phase 5 — Rust for AI/ML
- [ ] Phase 6 — Production-Grade Rust
