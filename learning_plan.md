# First-Principles Rust Learning Plan: An Output-Driven, No-AI Curriculum

Learning Rust from first principles requires abandoning isolated syntax exercises and standalone `hello_world` scripts in favor of real software that compiles, runs, and produces observable output. As documented in the *Rust Learning Roadmap: 8-Week Plan to a Tested CLI*, learners frequently bounce between video tutorials the moment they hit an ownership error because they never keep a single codebase alive long enough for the compiler's feedback to become meaningful. By structuring your study around five progressive, project-based phases—each anchored to a tangible, testable deliverable and backed by the most cited Rust engineering references—you force every abstract rule about lifetimes, memory layout, and concurrency to prove itself in working code.

---

## 1. Ground Rules: Learn Without AI

> **CRITICAL RULE — NO AI ASSISTANCE:** You must complete every coding exercise, debugging session, and architectural refactoring in this plan **entirely on your own, without the help of AI** (no LLM code generation, no AI autocomplete, and no asking an AI to fix compiler errors for you).

Rust's steep learning curve is not an obstacle to bypass; it is the mechanism that builds systems-level intuition. As *The Secrets of Rust: Tools*, *The Rust Programming Language*, and *Learning Rust With Entirely Too Many Linked Lists* emphasize, the Rust compiler (`rustc`), `clippy`, and the `miri` interpreter are your primary teachers. When you outsource a borrow-checker error or a lifetime mismatch to an AI, you short-circuit the exact mental-model formation that makes Rust valuable.

To enforce genuine mastery, adhere to four non-negotiable habits throughout all five phases:

1. **Reconstruct from a blank editor:** Every week, close all books, notes, and reference code, and rebuild your core functions from scratch in an empty file. Progress is measured by what you can explain, test, and write unaided—not by how many chapters you have read.
2. **Never fix move errors with `.clone()` by reflex:** When the compiler rejects a moved value, treat it as a signal to redesign your ownership or borrowing boundary (for example, switching a parameter from `Vec<String>` to `&[String]`), just as *Rust in Action* demonstrates with its CubeSat ground-station model and *Rust Learning Roadmap* mandates in Weeks 1 and 2.
3. **Read compiler diagnostics and `clippy` in full:** *Learn Rust in a Month of Lunches* likens `rustc` to a strict but helpful partner; read the entire error span, note, and suggestion before touching your code.
4. **Verify `unsafe` and concurrency with deterministic tools:** Never eyeball raw pointers or atomics. Use `cargo test`, `miri` (for Stacked Borrows and undefined behavior), and `loom` or ThreadSanitizer to prove your code is sound.

---

## 2. Environment Setup and Weekly Practice Rhythm

Before writing your first line of project code, configure a disciplined toolchain and a sustainable weekly schedule so that difficult compiler sessions never derail your momentum.

### Toolchain Setup

According to *The Rust Programming Language*, your environment should be managed through `rustup` rather than invoking `rustc` directly, targeting Rust 1.98.0 or later with `edition = "2024"` in `Cargo.toml`. Installing via `rustup` also provides offline access to the official book via `rustup doc --book`. Throughout your daily coding loop, rely on Cargo's core commands:

```bash
cargo check    # Fast compile-time verification without producing an executable
cargo test     # Run unit and integration tests
cargo clippy   # Catch non-idiomatic patterns and subtle bugs
cargo run      # Build and execute the binary
```

### The 420-Minute Weekly Loop

Drawn from the *Rust Learning Roadmap: 8-Week Plan to a Tested CLI*, this 7-hour-per-week cadence intentionally leaves Wednesday and Friday free as buffer days.

| Day | Duration | Focus | Activity |
| :--- | :--- | :--- | :--- |
| **Monday** | 60 min | Concept Study | Read the week's foundational chapter and study the mental model. |
| **Tuesday** | 75 min | Guided Coding | Implement the week's milestone inside your evolving repository. |
| **Wednesday** | — | Buffer Day | Rest or catch up if Monday or Tuesday ran long. |
| **Thursday** | 75 min | Independent Reconstruction | Close all references and rebuild the core logic from a blank editor. |
| **Friday** | — | Buffer Day | Rest or let concepts settle before the weekend build. |
| **Saturday** | 150 min | Project Work | Expand the codebase, wire up CLI flags or I/O, and refactor. |
| **Sunday** | 60 min | Tests & Notes | Write `#[test]` assertions for expected outputs and document lessons learned. |

If you miss a weekday session, use Sunday for the essential exercise and drop optional extensions. If your total logged time falls below **300 minutes** in a week, repeat the milestone rather than cramming two weeks together.

---

## 3. Curriculum Overview Across Five Phases

Rather than separating theory from practice, each phase pairs a concrete project with authoritative reference texts. As you progress, the abstractions peel away—moving from tested user-space CLI tools to raw pointers, multithreaded servers, and finally bare-metal hardware.

| Phase | Focus Area | Primary Sources | Supporting References | Visible, Testable Output |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | Ownership, Borrowing, Traits, Iterators & Tested CLIs | *Rust Learning Roadmap (8-Week Plan)*, *The Secrets of Rust: Tools* | *The Rust Programming Language 3E* (Ch. 1–13), *Learn Rust in a Month of Lunches* | Tested synchronous CLI (`plan report`), async link checker (`roadcheck`), and `cargo slim --dry-run` plugin |
| **Phase 2** | Memory Layout, Smart Pointers, `miri` & Systems Primitives | *Rust in Action* (Ch. 2, 4–7), *Too Many Linked Lists*, *Crust of Rust: Smart Pointers* | *Programming Rust* (Ch. 4–5), *Rust Language Cheat Sheet* | Terminal Mandelbrot fractal, `grep-lite`, CPU emulator, key-value DB, and `miri`-verified linked lists |
| **Phase 3** | Parallelism, Networking, Atomics & Memory Ordering | *Programming Rust* (Ch. 2, 19), *Rust in Action* (Ch. 8–10), *Crust of Rust: Atomics* | *The Rust Programming Language* (Ch. 16–17 & Web Server), *Rust for Rustaceans* (Ch. 8, 10) | Parallel `mandel.png` plotter, multithreaded HTTP server, NTP client, and Loom-tested spin lock |
| **Phase 4** | `no_std`, `unsafe` Contracts & Bare-Metal Kernel | *Writing an OS in Rust*, *Comprehensive Rust* (Bare-Metal & Everyday Unsafe) | *Rust in Action* (Ch. 11), *Rust for Rustaceans* (Ch. 9, 12) | Bootable `cargo bootimage` kernel printing to VGA, catching CPU faults, and running async tasks |
| **Phase 5** | Capstone Systems Build & Idiomatic Polish | *15 Rust Projects To Sharpen Your Skills*, *Rust for Rustaceans* (Ch. 3, 6, 7) | *Project Euler* & *Kattis* (optional algorithmic side-drills) | Playable NES emulator ROM, from-scratch HTML/CSS browser engine, or tree-walk interpreter |

---

## 4. Phase 1: Tested CLI Tools and Ownership Boundaries

Phase 1 keeps a single Cargo repository alive for eight weeks while layering in the engineering discipline from *The Secrets of Rust: Tools*: designing around "magic functions," testing I/O cleanly with `BufRead` and `Cursor`, parsing arguments with `clap`, propagating errors with `anyhow::Result`, and validating binaries end-to-end with `assert_cmd` and `predicates`.

### Detailed Week 1–2 Checklist: Making Ownership and Borrowing Visible

Pair your Monday study with Chapter 4 of *The Rust Programming Language* (ownership, borrowing, and slices) or Chapters 4–5 of *Programming Rust* (moves and reference safety). If you want visual reinforcement of stack and heap permissions, consult the Brown University interactive experimental edition (*What's Different About This Book?*), which adds **Aquascope** diagrams and embedded quizzes, and use *Learn Rust in a Month of Lunches* for quick mental-model refreshers. Complete these five milestones in order inside your repository:

1. **Create the owned backlog:** Initialize `backlog` using `vec!["borrow", "build", "ship"]` as a `Vec<String>`. String literals have type `&str` (immutable slices pointing into the binary), whereas `String` gives you heap-allocated, owned data whose lifetime Rust tracks.
2. **Borrow a read-only slice (`total_bytes`):** Write `fn total_bytes(words: &[String]) -> usize` and pass `&backlog` to it. Verify that it returns **15** (`6 + 5 + 4`) and that `backlog.len()` remains **3** afterward because the function borrowed a slice without taking ownership.
3. **Trigger and fix a move error without `.clone()`:** Write `fn consume(words: Vec<String>)`, pass `backlog` into it, and immediately call `println!("{}", backlog.len())`. Observe the compiler's move error, then repair `consume`'s parameter boundary to borrow `&[String]` instead—never reach for `.clone()` by reflex.
4. **Mutate via an exclusive borrow (`add_task`):** Write `add_task(&mut backlog, "test")`. Confirm that `backlog.len()` increases from **3 to 4** and that an immutable read becomes legal again immediately after the exclusive `&mut` borrow ends.
5. **Articulate the three ownership states:** In your Sunday notes, explain in your own words how Rust governs memory across **one owner**, **temporary shared access (`&T`)**, and **temporary exclusive access (`&mut T`)**.

To adopt the testing habit from *The Secrets of Rust: Tools* from day one, wrap Steps 2 and 4 in `#[test]` assertions inside `src/lib.rs` and run `cargo test`. When you begin reading task inputs, accept `impl BufRead` in your library functions so `main` can pass a `BufReader<File>` while your unit tests pass an in-memory `std::io::Cursor`—a pattern John Arundel highlights for eliminating paperwork in tests.

**Week 2 Exit Gate:** Do not advance to Week 3 until you can fix the moved vector without cloning and explain why the borrow-checker boundary works from a blank editor.

### Weeks 3–8: Evolving the CLI and Building `cargo-slim`

Once you clear the Week 2 gate, evolve the same codebase through the remaining milestones of the 8-week roadmap while applying the crate ecosystem from *The Secrets of Rust: Tools*:

* **Week 3 — Types, Traits & Recoverable Errors:** Upgrade the string backlog into typed `Task { title: String, minutes: u32 }` and `Plan { tasks: Vec<Task> }` structs, define a `Summary` trait, and handle malformed input with `Result` and `anyhow::Context`.
* **Week 4 — Closures & Iterator Pipelines:** Replace imperative `for` loops with composable iterator chains (`filter`, `map`, `collect`) to compute task summaries without intermediate mutable vectors.
* **Week 5 — Tested Synchronous CLI:** Split the project into `model.rs`, `parse.rs`, `report.rs`, and `main.rs`. Build a working command (`plan report tasks.csv --min 30`) backed by 4 unit tests and 2 integration tests using `assert_cmd` and `predicates`, printing formatted summaries to `stdout` and structured errors to `stderr` with exit code `2`.
* **Weeks 6–8 — Async Link Checker & Cargo Subcommand:** Evolve the CLI into an async concurrent link checker (`roadcheck urls.txt --concurrency 2 --format json`) using Tokio with a concurrency limit of 2, deterministic output ordering, a `Reporter` trait for text/JSON, and a fake fetcher returning fixed latencies (`ok` 200 in 40 ms, `slow` 200 in 120 ms, `missing` 404 in 80 ms, `broken` transport error) to assert `checked=4 success=2 http_error=1 transport_error=1`. As a companion build from *The Secrets of Rust: Tools*, create `cargo-slim` using `clap` (`#[command(bin_name = "cargo")]`), `walkdir`, and `std::process::Command` with a `--dry-run` flag, install it locally with `cargo install --path .`, and run `cargo slim --dry-run` to inspect cleanable build artifacts across your workspace.

---

## 5. Phase 2: Systems Foundations, Memory Layout, and Smart Pointers

With safe ownership boundaries and tested CLI tooling in place, Phase 2 grounds Rust's type system in bits, bytes, hardware representation, and raw pointers before you ever touch an operating system kernel.

### Part A: Tangible Systems Machines (*Rust in Action*)

Work through *Rust in Action* Chapters 2 and 4–7 linearly, building each standalone project to see how Rust models hardware and storage:

* **Chapter 2 — ASCII Mandelbrot Renderer & `grep-lite`:** Use `num::complex::Complex`, `regex`, `clap`, and `BufReader::lines()` to render a Mandelbrot fractal in your terminal and search text streams.
* **Chapter 4 — CubeSat Ground Station:** Model `CubeSat`, `GroundStation`, and `Mailbox` structs to practice resolving ownership and borrowing errors across interacting components without cloning—learning when to use ephemeral values versus mutable borrows.
* **Chapters 5–7 — CPU Emulator, Memory Scanner & Key-Value Database:** Build a working CPU emulator that decodes and executes opcodes, inspect stack/heap addresses and virtual memory, and implement a `hexdump` clone alongside a persistent file-backed database.

### Part B: Pointer-Heavy Data Structures & `std` Reimplementations

Because linked lists violate simple tree-shaped ownership, implementing them forces you to master aliasing and interior mutability. Use *Programming Rust* (Chapters 4–5) and the *Rust Language Cheat Sheet* as quick references while completing two linked exercises:

1. **Six Linked Lists (*Learning Rust With Entirely Too Many Linked Lists*):** Run `cargo new --lib lists` and implement all six progressive structures: a bad singly-linked stack, an ok singly-linked stack (`Box`, `Option`, `Drop`), a persistent singly-linked stack (`Rc`/`Arc`), a bad-but-safe doubly-linked deque (`RefCell`), an unsafe singly-linked queue (`*const`, `*mut`, `NonNull`), and an unsafe doubly-linked deque.
2. **Reimplement `std` Primitives (*Crust of Rust: Smart Pointers and Interior Mutability*):** Code along with Jon Gjengset to build simplified versions of `Cell`, `RefCell`, `Rc`, `UnsafeCell`, and `Cow` from scratch so `DerefMut` lifetimes and runtime borrow checking are completely transparent.

**Phase 2 Visible Output:** A terminal-rendered Mandelbrot fractal, a working CPU emulator executing opcodes, a persistent key-value database, and a passing test suite across all six linked lists and custom smart pointers **verified with `miri`** to prove your raw pointers satisfy Stacked Borrows with zero undefined behavior.

---

## 6. Phase 3: Parallelism, Networking, and Lock-Free Concurrency

Phase 3 transitions from single-threaded memory safety to multi-core execution, network protocols, and hardware memory ordering—demonstrating how Rust's ownership rules prevent data races at compile time.

### Part A: Parallel Image Rendering & Networked Servers

Combine the hands-on builds from *Programming Rust*, *Rust in Action*, and *The Rust Programming Language*:

* **Concurrent Mandelbrot PNG Plotter (*Programming Rust*, Ch. 2 & 19):** Use `num`, `image`, and `crossbeam::scope` to partition a pixel buffer into mutable bands (`&mut [u8]`) across OS threads. Because each closure takes ownership of its disjoint slice (`move ||`), the compiler statically guarantees zero data races without locks.
* **Layered HTTP & NTP Clients (*Rust in Action*, Ch. 8–9):** Reimplement HTTP multiple times while stripping away abstraction layers, and build a working Network Time Protocol (NTP) client to understand `TcpStream` and digital timekeeping.
* **Multithreaded Web Server & Task Queues (*The Rust Programming Language* & *Rust in Action* Ch. 10):** Build the multithreaded web server capstone from *The Rust Programming Language* using a thread pool, channels, and `Arc<Mutex<_>>` with graceful shutdown. Compare this with *Programming Rust*'s GCD web server (`localhost:3000/gcd`) and *Rust in Action* Chapter 10's channel-based `render-hex` threadpool (`svg` and `crossbeam` channels).

### Part B: Atomics, `Pin`, and Hardware Memory Ordering

To understand what happens beneath `Mutex` and `async`/`await`, pair Jon Gjengset's *Crust of Rust: Atomics and Memory Ordering* with *Rust for Rustaceans* Chapters 8 and 10:

1. **Build and Fix a Spin Lock:** Write a deliberately flawed naive spin lock to observe race conditions firsthand, then fix it using `compare_exchange`.
2. **Test Memory Orderings:** Experiment with `Ordering::Relaxed`, `Ordering::Acquire`/`Release`, and `Ordering::SeqCst` to see how CPU and compiler reordering affect cross-thread visibility.
3. **Desugar `Future` and `Pin`:** Study *Rust for Rustaceans* Chapter 8 to trace how `async` blocks become self-referential state machines pinned via `Box::pin` or stack pinning, and how `Waker` drives an executor.

**Phase 3 Visible Output:** A high-resolution `mandel.png` fractal generated across all CPU cores, a live multithreaded web server responding in your browser and shutting down cleanly, and a spin-lock test suite verified under **Loom** and ThreadSanitizer.

---

## 7. Phase 4: Bare-Metal `no_std`, `unsafe` Contracts, and OS Kernel

Phase 4 removes the safety net of the operating system and standard library (`#![no_std]`, `#![no_main]`), grounding every compile-time guarantee directly in CPU exceptions, physical memory, and hardware registers.

### Building and Auditing the Kernel

Follow Philipp Oppermann's *Writing an OS in Rust* alongside Chapter 11 ("Kernel" / FledgeOS) of *Rust in Action* and the Bare-Metal and Everyday Unsafe tracks of Google's *Comprehensive Rust*:

1. **Freestanding Binary & Safe VGA Driver:** Create a 64-bit x86 freestanding binary, configure `bootimage`, and encapsulate `unsafe` writes to the VGA text buffer (`0xb8000 as *mut u8` with `write_volatile`) inside a safe module implementing `core::fmt::Write`.
2. **Interrupts, Paging & Heap Allocation:** Set up an Interrupt Descriptor Table (IDT) and Interrupt Stack Table (IST) to catch CPU exceptions (such as breakpoint and double-fault exceptions) without triggering triple faults. Implement multilevel page tables for virtual memory, then implement the `unsafe trait GlobalAlloc` to build bump, linked-list, and fixed-size block allocators from scratch.
3. **Kernel `async`/`await` Executor:** Build a cooperative multitasking executor and an asynchronous keyboard task directly on bare metal, working with `Future`, `Pin`, and `Waker` without an external runtime.
4. **Audit Every `unsafe` Block:** Use *Comprehensive Rust*'s "Everyday Unsafe" (soundness vs. unsafety, checked/unchecked pairs, and `miri`) and *Rust for Rustaceans* Chapters 9 and 12 to document the exact safety invariants of every `unsafe` block and `unsafe trait` you write.

**Phase 4 Visible Output:** A bootable disk image (`cargo bootimage` running in QEMU) that prints formatted text to VGA memory, catches CPU faults cleanly, runs kernel unit/integration tests via a custom test framework, and executes asynchronous keyboard tasks.

---

## 8. Phase 5: Capstone Systems Build and Optional Algorithmic Side-Drills

In the final phase, synthesize parsing, memory layout, concurrency, and idiomatic API design by shipping one substantial systems project from *15 Rust Projects To Sharpen Your Skills*, polished with *Rust for Rustaceans* Chapters 3 (API design), 6 (testing, fuzzing, benchmarking), and 7 (declarative and procedural macros).

### Capstone Options (Choose One)

Each of the following capstone builds from *15 Rust Projects To Sharpen Your Skills* forces you to integrate multiple systems layers into a single self-contained program with unmistakable visual or interactive output:

* **Option A — Browser Engine:** Parse HTML and CSS from scratch and build a layout and rendering engine (no Chromium, Gecko, or WebKit). *Visible output:* A rendered webpage in a desktop window, expandable with HTTP loading and multi-threaded rendering.
* **Option B — NES Emulator:** Implement the 6502 CPU instruction set, iNES ROM loader (mapper 0 / NROM), and PPU graphics renderer with scrolling. *Visible output:* Booting and playing *Donkey Kong* first, followed by *Super Mario Bros.* on your own emulator.
* **Option C — Tree-Walk Interpreter:** Implement tokenization, abstract syntax trees (ASTs), and evaluation for a programming language from scratch. *Visible output:* Executing programs in your own language via a working CLI interpreter.

### Optional Side-Drills: *Project Euler* and *Kattis*

Both *Project Euler* (inductive mathematical programming puzzles) and *Kattis* (difficulty-ranked algorithmic challenges) are **optional side-drills** rather than core phases. Use them selectively during Phases 1 and 2 whenever you want focused practice with integer overflow, iterator performance, or algorithmic complexity without touching file I/O or system architecture.
