First, include one of the [build files](https://github.com/zeh/key-action-binder.ts/tree/master/build) inside your project. While this code is written in TypeScript, the final build of the library is in JavaScript.

	<script src="key-action-binder.min.js"></script>

Then, anywhere in your game's setup block, create a `KeyActionBinder` instance.

	var binder = new KeyActionBinder();

This is the only instance you need to have available, as it will be used when creating and evaluating the status of your input devices. You can create as many instances as you need, although it's unlikely you will need more than one of these at any time.

The next step will be [creating some bindings](Using action bindings) linking actions to your input devices. 