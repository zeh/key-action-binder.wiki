KeyActionBinder aims to provide universal game input control for both keyboard and game controllers in JavaScript. It works independently of the game engine, the browser, or the hardware platform it is running in.

While the browser already provides all the means for using keyboard and game input (via the [KeyboardEvent](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/KeyboardEvent) and [Gamepad](https://developer.mozilla.org/en-US/docs/Web/Guide/API/Gamepad) APIs), KeyActionBinder tries to abstract those classes behind a straightforward, higher-level, consistent interface.

KeyActionBinder is based on [the KeyActionBinder ActionScript library](https://github.com/zeh/key-action-binder).

## Goals

 * Having a clear, easy to use interface.
 * Minimizing the amount of support logic needed in a game loop.
 * Providing support for typical game functionality such as button press time tolerance, dead zone protection, and others.
 * Requiring no device or control references to store.
 * Working around browser limitations where appropriate (and possible).
 * Self-containment and independence from any other system, framework, or game engine.
 * Auto-management of gamepad order for sensible party/multi-player support.

To learn how to use KeyActionBinder, head over to the [Basic Setup](Basic Setup) page.