# Software

A software that does nothing, written in Rust. An existential statement against software bloat.

It just exists, and I think it's better to name it 'just-exist'.

---


## About this project


This is a philosophical response to the phenomenon of "over-functionality" and "excessive bloating" in contemporary industrial software.

Nowadays, an app may possess these functions simultaneously: video player, e-commerce platform, social network, live streaming tool, game center... It tries to become everything, but it is no longer "itself".

Functional overlays and interdependencies, when users open an app, it feels like stepping into an unknown universe.

And this software chooses: **Do nothing**.

It does not interact, store, or connect to the internet. It only does one thing: exist. You run it, it exists for a moment, and then disappears. It leaves no trace, consumes no resources, and conveys no meaning.

Its sole behavior is to exist as a compiled, executable entity. Running it will expose you to an absolute "silence" - not an absence, but a deliberate, pure state of being.


## Design philosophy

> "Existence precedes essence." - Jean-Paul Sartre

This software has no inherent purpose. It wasn't designed to solve any specific problem, lacks functionality, doesn't have a user persona, and doesn't have a business model. 

It exists first, and then - nothing happens.

It's not a tool. It's a conceptual work crafted from code.

- **Function as Noise**: In an era of excess functionality, blankness itself serves as a powerful statement.
- **Being precedes essence**: The essence of software should not be defined by imposed functions. It exists first, and its meaning is determined by you, the person who runs it.
- **Ultimate efficiency**: The project is written in Rust, pursuing zero-cost abstraction and minimizing runtime. A software that "does nothing" should achieve absolute perfection in performance.

## Technical Implementation

- **Language**: Rust (no std dependency, minimal runtime)
- **Build**: static linking, no external dependencies
- **Target Platform**: Linux, Windows (x86_64)
- **Binary size**: 305KiB (Linux), 254KiB (Windows)

## Run it

1. Download the executable file from the [Releases](https://codeberg.org/chillparty/software/releases) page.
2. Run it in the terminal:

```bash
# Linux 
./software


# Windows (cmd or PowerShell)
.\software.exe
```

3. Observe everything that happens.

After running, the program will exit silently, leaving no logs, caches, or traces behind. It proves its existence and then gracefully disappears.

## Main repository and discussion


The main repository of this project is located at [Codeberg](https://codeberg.org/chillparty/software). It serves as the core venue for philosophical speculation and technical discussion within the project.

This repository on GitHub is only for introduction. Welcome to visit the main repository and participate in conversations about software and existentialism..


---

*This project is a conceptual work and also a joke - a serious joke.*

## Licence
MIT
