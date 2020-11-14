## Bugs to fix
- [X] Connection between GraphNodes
  * ```connection_type``` could be getting the wrong variable to compare with.
  * No, it's gotten from the wrong side.
- [X] Connecting algorithm failed to check whether there's already the connection.
- [X] Include property change signal

## Features to Add
- [ ] Graph disconnection
- [ ] Toolbar
- [ ] Right-click adds new state
- [ ] When State connects to empty, add new Transition
  - [ ] Vice Versa

## Misc
- [ ] Update export hints for FSM Node's list of States and Transitions
  - [ ] Awaiting approval for Pull Request ["Enable script class resource exports."](https://github.com/godotengine/godot/pull/32018) to be merged.