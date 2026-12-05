# Dryad Engine

A 2D game engine in **Java** on top of SDL2, built around one idea: make a whole game **without taking your hands off the keyboard**. Instead of an editor full of panels, Dryad gives you a built-in shell for managing the project while the game runs beside it.

## What's in it

- **Two threads.** The engine runs a backend thread for the shell and a frontend thread for the game, so you can type commands while the game keeps running.
- **Built-in shell.** Commands for files (`file`), system commands (`sys`), thread inspection (`threads`), `echo` and `help`. Each command describes its own usage, and new ones are added by extending one class.
- **Scene graph.** Everything is a `Node` with children: rectangles, meshes, textures, and a camera that can follow and centre on any node.
- **Scripts.** Game logic lives in `Script` classes with a lifecycle (`plant()` to set up, then per-frame updates). `Platformer` and `Flyer` in `scripts/` are small working examples with gravity, jumping and a following camera.
- **Collision.** Rectangle colliders with a quadtree to skip pairs that can't touch, and listeners for collision events.
- **Its own test runner** with benchmarking (`src/main/java/test`), plus log files and a debug logger.

About 4,000 lines of Java, written without AI.

## Running it

Needs Java and Maven. From the project root:

- Linux: `data/bun/BuildAndRun.sh`
- Windows: the script in `data/batch`

It compiles the project and starts the engine with the example script.

## Status

No longer developed (last work: March 2025). It was my first serious attempt at an engine, and the ideas carried on into my later projects. Some parts never got past the plan, such as an own scripting language for the shell.

## License

Apache 2.0. See [LICENSE](LICENSE).
