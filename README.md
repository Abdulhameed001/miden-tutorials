## Getting Started (Beginner Friendly Guide)

This section provides a simple step-by-step guide for newcomers who want to explore
Miden tutorials or run the examples in this repository. No prior experience with Rust,
blockchain systems, or Miden is required.

---

### 🚀 1. Prerequisites

Before running examples or viewing documentation, install:

#### **Required**
- **Rust** (latest stable): https://www.rust-lang.org/tools/install
- **Git**: https://git-scm.com/downloads

#### **Optional but recommended**
- **Rust nightly** (some advanced examples may use nightly features)  
  Install via:  
  ```
  rustup toolchain install nightly
  ```
- **Cargo tools** for better Rust development:
  ```
  cargo install cargo-watch
  ```

---

### 📦 2. Clone the repository

```
git clone https://github.com/0xMiden/miden-tutorials
cd miden-tutorials
```

---

### 📘 3. How to View Tutorials

The latest tutorials can be viewed online:

👉 https://0xmiden.github.io/miden-docs/

If you prefer to read them locally, run:

```
cargo doc --open
```

This generates documentation and automatically opens it in your browser.

---

### ▶️ 4. Running a Simple Example (Rust)

Many examples are located inside the `rust-client` tutorials.

Example: build the "custom note" example:

```
cd rust-client/custom-note-example
cargo run
```

If everything is set up correctly, you should see output showing that the
example executed successfully.

---

### 🧪 5. Testing Examples (Optional)

To run all tests in this repository:

```
cargo test
```

---

### 🤝 6. Contributing to Tutorials

If you want to contribute (fix a typo, simplify a tutorial, add a missing step):

1. Fork this repository
2. Create a new branch for your change
3. Edit the file or tutorial you want to improve
4. Commit the changes
5. Open a Pull Request

Small improvements (typos, formatting, adding comments, clarifying steps)
are highly appreciated!

---

### 💬 Need Help?

Join the Miden community:

- Discord: https://discord.gg/miden
- Documentation: https://0xmiden.github.io/miden-docs/

Feel free to ask questions — everyone is welcome!

# miden-tutorials

The goal of this repository is to provide clear and practical examples for interacting with the **Miden Rollup**. These examples are designed to ensure a smooth onboarding experience for developers exploring Miden's capabilities.

This repository is organized into several parts:

1. **docs**, contains the README files for the tutorials and guides.
2. **masm**, contains the Miden assembly notes, accounts, and scripts used in the examples.
3. **rust-client**, contains examples for interacting with the Miden Rollup using **Rust**.
4. **web-client**, contains examples for interacting with the Miden Rollup in the browser.

## Documentation

The documentation (tutorials) in the `docs` folder is built using Docusaurus and is automatically absorbed into the main [miden-docs](https://github.com/0xMiden/miden-docs) repository for the main documentation website. Changes to the `next` branch trigger an automated deployment workflow. The docs folder requires npm packages to be installed before building.

The documentation folder is also a standalone Rust repository. The purpose of this is to be able to run `cargo doc test`, to test the Rust code inside of the tutorial markdowns.
