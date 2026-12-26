# First-Principles Rust Learning Plan: An Output-Driven, No-AI Curriculum (v2)

Learning Rust from first principles requires abandoning isolated syntax exercises and standalone `hello_world` scripts in favor of real software that compiles, runs, and produces observable output. As documented in the *Rust Learning Roadmap: 8-Week Plan to a Tested CLI*, learners frequently bounce between video tutorials the moment they hit an ownership error because they never keep a single codebase alive long enough for the compiler's feedback to become meaningful. This updated curriculum pairs every phase and project with **exact chapter-by-chapter references** across your entire library—so whenever you hit a wall on a specific mechanism, you know precisely which chapter of which book explains it in depth.

---

## 1. Ground Rules: Learn Without AI

> **CRITICAL RULE — NO AI ASSISTANCE:** Complete every coding exercise, debugging session, and architectural refactoring in this plan **entirely on your own, without the help of AI** (no LLM code generation, no AI autocomplete, and no asking an AI to fix compiler errors for you).

Rust's steep learning curve is not an obstacle to bypass; it is the mechanism that builds systems-level intuition. As *The Secrets of Rust: Tools*, *The Rust Programming Language (3E)*, and *Learning Rust With Entirely Too Many Linked Lists* emphasize, the Rust compiler (`rustc`), `clippy`, and the `miri` interpreter are your primary teachers. When you outsource a borrow-checker error or a lifetime mismatch to an AI, you short-circuit the exact mental-model formation that makes Rust valuable.

To enforce genuine mastery, adhere to four non-negotiable habits throughout all phases:

1. **Reconstruct from a blank editor:** Every week, close all books, notes, and reference code, and rebuild your core functions from scratch in an empty file. Progress is measured by what you can explain, test, and write unaided—not by how many chapters you have read.
2. **Never fix move errors with `.clone()` by reflex:** When the compiler rejects a moved value, treat it as a signal to redesign your ownership or borrowing boundary (for example, switching a parameter from `Vec<String>` to `&[String]`), just as *Rust in Action* (Chapter 4) demonstrates with its CubeSat ground-station model and the *Rust Learning Roadmap* mandates in Weeks 1 and 2.
3. **Read compiler diagnostics and `clippy` in full:** *Learn Rust in a Month of Lunches* (Chapter 1) likens `rustc` to a strict but helpful partner; read the entire error span, note, and suggestion before touching your code.
4. **Verify `unsafe` and concurrency with deterministic tools:** Never eyeball raw pointers or atomics. Use `cargo test`, `miri` (for Stacked Borrows and undefined behavior), and `loom` or ThreadSanitizer to prove your code is sound.

---

## 2. Phase 0 (Warm-Up) & Development Environment

Before starting the 8-week Phase 1 project, finish your foundational syntax and Cargo warm-up on **LabEx** (`labex.io/learn/rust`) so that basic types, control flow, and Cargo commands feel natural. Once basic syntax is automatic, transition immediately into a disciplined local toolchain and weekly schedule.

### Toolchain Setup

According to *The Rust Programming Language (3E)* (Chapter 1), manage your environment through `rustup` rather than invoking `rustc` directly, targeting Rust 1.98.0 or later with `edition = "2024"` in `Cargo.toml`. Installing via `rustup` also gives you offline access to the official book via `rustup doc --book`. Throughout your daily loop, rely on Cargo's core commands:

```bash
cargo check    # Fast compile-time verification without producing an executable
cargo test     # Run unit and integration tests
cargo clippy   # Catch non-idiomatic patterns and subtle bugs
cargo run      # Build and execute the binary
```

### The 420-Minute Weekly Loop

Drawn from the *Rust Learning Roadmap: 8-Week Plan to a Tested CLI*, this 7-hour-per-week cadence intentionally leaves Wednesday and Friday free as buffer days so a tough compiler session never derails your week.

| Day | Duration | Focus | Activity |
| :--- | :--- | :--- | :--- |
| **Monday** | 60 min | Concept Study | Read the week's assigned book chapters and study the mental model. |
| **Tuesday** | 75 min | Guided Coding | Implement the week's milestone inside your evolving repository. |
| **Wednesday** | — | Buffer Day | Rest or catch up if Monday or Tuesday ran long. |
| **Thursday** | 75 min | Independent Reconstruction | Close all references and rebuild the core logic from a blank editor. |
| **Friday** | — | Buffer Day | Rest or let concepts settle before the weekend build. |
| **Saturday** | 150 min | Project Work | Expand the codebase, wire up CLI flags or I/O, and refactor. |
| **Sunday** | 60 min | Tests & Notes | Write `#[test]` assertions for expected outputs and document lessons learned. |

If you miss a weekday session, use Sunday for the essential exercise and drop optional extensions. If your total logged time falls below **300 minutes** in a week, repeat the milestone rather than cramming two weeks together.

---

## 3. Master Book-to-Phase Reference Map

The table below maps every major project in the curriculum to the exact chapters in your attached books and courses that explain its underlying mechanics in depth.

| Phase | Core Project / Output | Primary Coding Guide | Deep-Dive Book & Chapter References |
| :--- | :--- | :--- | :--- |
| **Phase 0** | Basic syntax & Cargo warm-up | *LabEx - Learn Rust* | *The Rust Programming Language 3E* (Ch. 1–3); *Learn Rust in a Month of Lunches* (Ch. 1, 3) |
| **Phase 1** | Tested CLI (`plan report`), async `roadcheck`, and `cargo-slim` | *Rust Learning Roadmap (8-Week Plan)*; *The Secrets of Rust: Tools* (Ch. 1, 2, 7, 8) | *TRPL 3E* (Ch. 4–14); *Interactive Book* (Ch. 4 Aquascope); *Month of Lunches* (Ch. 2, 4–10, 14, 18–19); *Programming Rust* (Ch. 4–5, 7, 14–15, 18) |
| **Phase 2** | Mandelbrot ASCII, `grep-lite`, CubeSat, CPU Emulator, `ActionKV`, Six Linked Lists, `std` Smart Pointers | *Rust in Action* (Ch. 2, 4–7); *Too Many Linked Lists* (Ch. 2–7); *Crust of Rust: Smart Pointers* | *TRPL 3E* (Ch. 15, 20); *Month of Lunches* (Ch. 10, 11, 13, 16); *Programming Rust* (Ch. 4–5, 13 `Cow`, 16 `VecDeque`, 21); *Rust Language Cheat Sheet* |
| **Phase 3** | Parallel `mandel.png`, HTTP/NTP clients, Multithreaded Web Server, Atomic Spin Lock | *Programming Rust* (Ch. 2, 19); *Rust in Action* (Ch. 8–10); *TRPL 3E* (Ch. 21); *Crust of Rust: Atomics* | *TRPL 3E* (Ch. 16–17); *Rust for Rustaceans* (Ch. 8 `Future`/`Pin`, Ch. 10 Concurrency & Atomics); *Month of Lunches* (Ch. 11) |
| **Phase 4** | Bootable `no_std` OS Kernel (VGA, IDT, Paging, Heap, Async) | *Writing an OS in Rust* (Bare Bones, Interrupts, Memory, Multitasking); *Rust in Action* (Ch. 11–12) | *Comprehensive Rust* (Bare-Metal & Everyday Unsafe); *Rust for Rustaceans* (Ch. 9 `unsafe`/`GlobalAlloc`, Ch. 12 `no_std`); *TRPL 3E* (Ch. 20 `miri`) |
| **Phase 5** | Capstone: Browser Engine, NES Emulator, or Tree-Walk Interpreter | *15 Rust Projects To Sharpen Your Skills* | *Rust for Rustaceans* (Ch. 3 API Design, Ch. 4 Errors, Ch. 5 Project Structure, Ch. 6 Testing/Fuzzing, Ch. 7 Macros); *Programming Rust* (Ch. 20 Macros) |

---

## 4. Phase 1: Tested CLI Tools and Ownership Boundaries

Phase 1 keeps a single Cargo repository alive for eight weeks while layering in the software engineering workflow from *The Secrets of Rust: Tools*: designing around "magic functions," testing I/O cleanly with `impl BufRead` and `Cursor`, deriving argument parsers with `clap`, propagating errors with `anyhow::Result`, and validating binaries end-to-end with `assert_cmd`.

### Weeks 1–2: Making Ownership and Borrowing Visible

Before writing code on Monday, read **Chapter 4** ("Understanding Ownership") of *The Rust Programming Language (3E)* alongside **Chapters 4 and 5** ("Ownership" and "References") of *Programming Rust* for a rigorous treatment of moves, reference safety, and distinct lifetime parameters. Use the Brown University interactive edition (*What's Different About This Book?*) for its **Aquascope** stack/heap permission diagrams, and consult **Chapter 2** of *Learn Rust in a Month of Lunches* for clear analogies on the stack, heap, and `Copy` types.

Complete these five milestones in order inside your repository:

1. **Create the owned backlog:** Initialize `backlog` using `vec!["borrow", "build", "ship"]` as a `Vec<String>`. String literals have type `&str` (immutable slices pointing into the binary), whereas `String` gives you heap-allocated, owned data whose lifetime Rust tracks.
2. **Borrow a read-only slice (`total_bytes`):** Write `fn total_bytes(words: &[String]) -> usize` and pass `&backlog` to it. Verify that it returns **15** (`6 + 5 + 4`) and that `backlog.len()` remains **3** afterward because the function borrowed a slice without taking ownership.
3. **Trigger and fix a move error without `.clone()`:** Write `fn consume(words: Vec<String>)`, pass `backlog` into it, and immediately call `println!("{}", backlog.len())`. Observe the compiler's move error, then repair `consume`'s parameter boundary to borrow `&[String]` instead—never reach for `.clone()` by reflex.
4. **Mutate via an exclusive borrow (`add_task`):** Write `add_task(&mut backlog, "test")`. Confirm that `backlog.len()` increases from **3 to 4** and that an immutable read becomes legal again immediately after the exclusive `&mut` borrow ends.
5. **Articulate the three ownership states:** In your Sunday notes, explain in your own words how Rust governs memory across **one owner**, **temporary shared access (`&T`)**, and **temporary exclusive access (`&mut T`)**.

To adopt the testing habit from *The Secrets of Rust: Tools* (**Chapter 1** on Rust's test framework and **Chapter 2**, "Paperwork"), wrap Steps 2 and 4 in `#[test]` assertions inside `src/lib.rs` and run `cargo test`. When you begin reading task inputs, accept `impl BufRead` in your library functions so `main` can pass a `BufReader<File>` while your unit tests pass an in-memory `std::io::Cursor`—a pattern further detailed in *Programming Rust* **Chapter 18** ("Input and Output").

**Week 2 Exit Gate:** Do not advance to Week 3 until you can fix the moved vector without cloning and explain why the borrow-checker boundary works from a blank editor.

### Weeks 3–8: Typed Models, Iterators, Tested CLI, and `cargo-slim`

Once you clear the Week 2 gate, evolve the same codebase through the remaining milestones of the 8-week roadmap while pairing each step with its exact book chapters:

* **Week 3 — Structs, Traits & Error Handling:** Upgrade the string backlog into typed `Task { title: String, minutes: u32 }` and `Plan { tasks: Vec<Task> }` structs, define a `Summary` trait, and handle malformed input with `Result` and `anyhow::Context`. *Deep-dive references:* *TRPL 3E* **Chapters 5, 6, 9, and 10**; *Learn Rust in a Month of Lunches* **Chapters 4–7** (including the orphan rule and newtype pattern in Section 7.4); *The Secrets of Rust: Tools* **Chapter 7** (newtypes and tuple structs) and **Chapter 2** (`anyhow::Context`).
* **Week 4 — Closures & Iterator Pipelines:** Replace imperative `for` loops with composable iterator chains (`filter`, `map`, `collect`) to compute task summaries without intermediate mutable vectors. *Deep-dive references:* *TRPL 3E* **Chapter 13**; *Programming Rust* **Chapters 14 and 15** (closure memory layout, `Fn`/`FnMut`/`FnOnce`, and `Iterator` adapters); *Learn Rust in a Month of Lunches* **Chapters 8–9** (method chaining, `dbg!`, and `.inspect`).
* **Week 5 — Tested Synchronous CLI (`plan report`):** Split the project into `model.rs`, `parse.rs`, `report.rs`, and `main.rs`. Build `plan report tasks.csv --min 30` backed by **4 unit tests and 2 integration tests** using `assert_cmd`, printing formatted summaries to `stdout` and structured errors to `stderr` with exit code `2`. *Deep-dive references:* *TRPL 3E* **Chapters 7, 11, and 12** (modules, testing, and the `minigrep` CLI); *The Secrets of Rust: Tools* **Chapter 2** (`clap` `#[derive(Parser)]` and `assert_cmd` integration tests).
* **Weeks 6–8 — Async Link Checker (`roadcheck`) & `cargo-slim`:** Evolve the CLI into an async concurrent link checker (`roadcheck urls.txt --concurrency 2 --format json`) using Tokio with a concurrency limit of 2, deterministic output ordering, a `Reporter` trait for text/JSON, and a fake fetcher returning fixed latencies (`ok` 200 in 40 ms, `slow` 200 in 120 ms, `missing` 404 in 80 ms, `broken` transport error) to assert `checked=4 success=2 http_error=1 transport_error=1`. Then build **`cargo-slim`** as a companion Cargo subcommand (`#[command(bin_name = "cargo")]`, `WalkDir`, `std::process::Command`) with a `--dry-run` flag, install it locally with `cargo install --path .`, and run `cargo slim --dry-run`. *Deep-dive references:* *The Secrets of Rust: Tools* **Chapter 8** ("Commands" and the full `cargo-slim` walkthrough); *TRPL 3E* **Chapter 14** (Section 14.5 on extending Cargo with custom commands) and **Chapter 17** (async syntax); *Learn Rust in a Month of Lunches* **Chapters 18–19** (local Cargo workflows and `reqwest` async basics).

---

## 5. Phase 2: Systems Foundations, Memory Layout, and Smart Pointers

With safe ownership boundaries and tested CLI tooling in place, Phase 2 grounds Rust's type system in bits, bytes, hardware representation, and raw pointers before you ever touch an operating system kernel.

### Part A: Tangible Systems Machines (*Rust in Action*)

Work through *Rust in Action* **Chapters 2 and 4–7** linearly, building each standalone project to see how Rust models hardware and storage:

* **Chapter 2 ("Language foundations") — ASCII Mandelbrot Renderer & `grep-lite`:** Use `num::complex::Complex`, `regex`, `clap`, and `BufReader::lines()` to render a Mandelbrot fractal directly in your terminal and search text streams.
* **Chapter 4 ("Lifetimes, ownership, and borrowing") — CubeSat Ground Station:** Model `CubeSat`, `GroundStation`, and `Mailbox` structs to practice resolving ownership and borrowing errors across interacting components without cloning, and see when `Rc<RefCell<T>>` is warranted.
* **Chapter 5 ("Data in Depth") — Bespoke Number Formats & CPU Emulator:** Learn how digital computers approximate numbers and build a working CPU emulator that decodes and executes opcodes.
* **Chapter 6 ("Memory") — Memory Scanner & Generative Art:** Connect references and raw pointers to virtual memory, page tables, stack frames, and heap allocations by inspecting a running program's memory.
* **Chapter 7 ("Files and storage") — `hexdump` Clone & `ActionKV` Database:** Use `byteorder`, `crc`, and `serde` to build a `hexdump` utility and a persistent file-backed key-value database (`ActionKV`).

### Part B: Pointer-Heavy Data Structures & `std` Reimplementations

Because linked lists violate simple tree-shaped ownership, implementing them forces you to master aliasing, interior mutability, and raw pointers. Keep *Programming Rust* (**Chapters 4, 5, 13** on `Cow`/`ToOwned`, **Chapter 16** on `VecDeque` ring buffers, and **Chapter 21** on raw pointers), *TRPL 3E* (**Chapter 15** on `Box`, `Deref`, `Drop`, `Rc`, `RefCell`, and `Weak`), *Learn Rust in a Month of Lunches* (**Chapters 10, 11, 13, 16**), and the *Rust Language Cheat Sheet* open as references while completing two linked exercises:

1. **Six Linked Lists (*Learning Rust With Entirely Too Many Linked Lists*):** Run `cargo new --lib lists` and implement all six progressive structures chapter by chapter:
   - **Chapter 2 ("A Bad Stack"):** Layout, ownership, and custom `Drop` to avoid stack overflow.
   - **Chapter 3 ("An Ok Stack"):** `Option`, generics, `Peek`, `IntoIter`, `Iter`, and `IterMut`.
   - **Chapter 4 ("A Persistent Stack"):** Shared ownership with `Rc` and thread-safe `Arc`.
   - **Chapter 5 ("A Bad Safe Deque"):** Interior mutability with `RefCell`, `Ref`, and `RefMut`.
   - **Chapter 6 ("An Ok Unsafe Queue"):** Raw pointers (`*mut`), running **`miri`**, and satisfying **Stacked Borrows**.
   - **Chapter 7 ("A Production Unsafe Deque"):** `NonNull`, variance and subtyping, panic safety, `Send`/`Sync`, and cursors.
2. **Reimplement `std` Primitives (*Crust of Rust: Smart Pointers and Interior Mutability*):** Code along with Jon Gjengset to build simplified versions of `Cell`, `RefCell`, `Rc`, `UnsafeCell`, and `Cow` from scratch so `DerefMut` lifetimes and runtime borrow checking are completely transparent.

**Phase 2 Visible Output:** A terminal-rendered Mandelbrot fractal, a working CPU emulator executing opcodes, a persistent `ActionKV` database, and a passing test suite across all six linked lists and custom smart pointers **verified with `miri`** to prove your raw pointers satisfy Stacked Borrows with zero undefined behavior.

---

## 6. Phase 3: Parallelism, Networking, and Lock-Free Concurrency

Phase 3 transitions from single-threaded memory safety to multi-core execution, network protocols, and hardware memory ordering—demonstrating how Rust's ownership rules prevent data races at compile time.

### Part A: Parallel Image Rendering & Networked Servers

Combine the hands-on builds from *Programming Rust*, *Rust in Action*, and *The Rust Programming Language (3E)*:

* **Concurrent Mandelbrot PNG Plotter (*Programming Rust*, Chapter 2 & Chapter 19):** Use `num`, `image`, and `crossbeam::scope` to partition a pixel buffer into disjoint mutable bands (`&mut [u8]`) across OS threads. Because each closure takes ownership of its slice (`move ||`), the compiler statically guarantees zero data races without locks. *Deep-dive reference:* *Programming Rust* **Chapter 19** ("Concurrency") covers fork-join parallelism, channels, `Mutex<T>`, `Condvar`, and `Send`/`Sync` in full detail.
* **Layered HTTP & NTP Clients (*Rust in Action*, Chapters 8–9):** In **Chapter 8** ("Networking"), reimplement HTTP multiple times while stripping away abstraction layers down to raw TCP, and compare `Box<dyn Error>` against custom `UpstreamError` enums. In **Chapter 9** ("Time and timekeeping"), build a working NTP client to understand `TcpStream` and clock synchronization.
* **Multithreaded Web Server & Task Queues (*TRPL 3E*, Chapters 16 & 21; *Rust in Action*, Chapter 10):** Build the multithreaded web server capstone from *TRPL 3E* **Chapter 21** using a thread pool, channels, and `Arc<Mutex<_>>` with graceful shutdown, backed by **Chapter 16** ("Fearless Concurrency"). Compare this with *Programming Rust* **Chapter 2**'s GCD web server (`localhost:3000/gcd`) and *Rust in Action* **Chapter 10**'s channel-based `render-hex` threadpool (`svg` and `crossbeam` channels).

### Part B: Atomics, `Pin`, and Hardware Memory Ordering

To understand what happens beneath `Mutex` and `async`/`await`, pair Jon Gjengset's *Crust of Rust: Atomics and Memory Ordering* with *Rust for Rustaceans* **Chapters 8 and 10**:

1. **Build and Fix a Spin Lock:** Write a deliberately flawed naive spin lock to observe race conditions firsthand, then fix it using `compare_exchange`.
2. **Test Memory Orderings:** Experiment with `Ordering::Relaxed`, `Ordering::Acquire`/`Release`, and `Ordering::SeqCst` to see how CPU and compiler reordering affect cross-thread visibility, using *Rust for Rustaceans* **Chapter 10** ("Concurrency (and Parallelism)") for type-based `Send`/`Sync` contracts and memory-ordering diagrams.
3. **Desugar `Future` and `Pin`:** Study *Rust for Rustaceans* **Chapter 8** ("Asynchronous Programming") alongside *TRPL 3E* **Chapter 17** to trace how `async` blocks become self-referential state machines pinned via `Box::pin` or stack pinning (`Pin::new_unchecked`), and how `Waker` drives an executor.

**Phase 3 Visible Output:** A high-resolution `mandel.png` fractal generated across all CPU cores, a live multithreaded web server responding in your browser and shutting down cleanly, and a spin-lock test suite verified under **Loom** and ThreadSanitizer.

---

## 7. Phase 4: Bare-Metal `no_std`, `unsafe` Contracts, and OS Kernel

Phase 4 removes the safety net of the operating system and standard library (`#![no_std]`, `#![no_main]`), grounding every compile-time guarantee directly in CPU exceptions, physical memory, and hardware registers.

### Building and Auditing the Kernel

Follow Philipp Oppermann's *Writing an OS in Rust* alongside **Chapters 11 and 12** ("Kernel" / FledgeOS and "Signals, interrupts, and exceptions") of *Rust in Action* and the Bare-Metal and Everyday Unsafe tracks of Google's *Comprehensive Rust*:

1. **Freestanding Binary & Safe VGA Driver:** Work through *Writing an OS in Rust*'s **Bare Bones** posts (*A Freestanding Rust Binary*, *A Minimal Rust Kernel*, *VGA Text Mode*, and *Testing*) alongside *Rust in Action* **Chapter 11** (`FledgeOS`, `#![no_std]`, `#![no_mangle]`, `#[repr(u8)]`, and `cargo bootimage`). Encapsulate `unsafe` writes to the VGA text buffer inside a safe module implementing `core::fmt::Write`. For ARM/embedded perspectives, consult *Comprehensive Rust*'s **Bare-Metal** track (Sections 58–62 on raw MMIO, PACs, HALs, the type-state pattern, `safe-mmio`, and `zerocopy`).
2. **Interrupts, Paging & Heap Allocation:** Complete *Writing an OS in Rust*'s **Interrupts** posts (*CPU Exceptions*, *Double Faults*, *Hardware Interrupts*) to configure an Interrupt Descriptor Table (IDT) and Interrupt Stack Table (IST) that catch faults without triple-faulting. Then complete **Memory Management** (*Introduction to Paging*, *Paging Implementation*, *Heap Allocation*, *Allocator Designs*) to build multilevel page tables and implement `unsafe trait GlobalAlloc` across bump, linked-list, and fixed-size block allocators.
3. **Kernel `async`/`await` Executor:** Complete the **Multitasking** post (*Async/Await*) to build a cooperative multitasking executor and an asynchronous keyboard task directly on bare metal, working with `Future`, `Pin`, and `Waker` without an external runtime.
4. **Audit Every `unsafe` Block:** Use *Comprehensive Rust*'s **Everyday Unsafe** track (Sections 90–107 on `unsafe` paperwork, trait invariants, `from_raw_parts`, and `Miri`), *TRPL 3E* **Chapter 20** (`split_at_mut` and `miri`), and *Rust for Rustaceans* **Chapters 9 and 12** (`unsafe` contracts, `GlobalAlloc`, `core` vs. `alloc`, and custom target specs) to document the exact safety invariants of every `unsafe` block you write.

**Phase 4 Visible Output:** A bootable disk image (`cargo bootimage` running in QEMU) that prints formatted text to VGA memory, catches CPU faults cleanly, runs kernel unit/integration tests via a custom `no_std` test framework, and executes asynchronous keyboard tasks.

---

## 8. Phase 5: Capstone Systems Build and Optional Algorithmic Side-Drills

In the final phase, synthesize parsing, memory layout, concurrency, and idiomatic API design by shipping one substantial systems project from *15 Rust Projects To Sharpen Your Skills*, polished with *Rust for Rustaceans* **Chapters 3–7** (API design, enumerated vs. opaque error handling, Cargo features/versioning, fuzzing/benchmarking, and declarative/procedural macros) and *Programming Rust* **Chapter 20** (macros).

### Capstone Options (Choose One)

Each of the following capstone builds from *15 Rust Projects To Sharpen Your Skills* forces you to integrate multiple systems layers into a single self-contained program with unmistakable visual or interactive output:

* **Option A — Browser Engine:** Parse HTML and CSS from scratch and build a layout and rendering engine (no Chromium, Gecko, or WebKit). *Visible output:* A rendered webpage in a desktop window, expandable with HTTP loading and multi-threaded rendering.
* **Option B — NES Emulator:** Implement the 6502 CPU instruction set, iNES ROM loader (mapper 0 / NROM), and PPU graphics renderer with scrolling. *Visible output:* Booting and playing *Donkey Kong* first, followed by *Super Mario Bros.* on your own emulator.
* **Option C — Tree-Walk Interpreter:** Implement tokenization, abstract syntax trees (ASTs), and evaluation for a programming language from scratch. *Visible output:* Executing programs in your own language via a working CLI interpreter.

### Optional Side-Drills: *Project Euler* and *Kattis*

Both *Project Euler* (inductive mathematical programming puzzles) and *Kattis* (difficulty-ranked algorithmic challenges) are **optional side-drills** rather than core phases. Use them selectively during Phases 1 and 2 whenever you want focused practice with integer overflow, iterator performance, or algorithmic complexity without touching file I/O or system architecture.
