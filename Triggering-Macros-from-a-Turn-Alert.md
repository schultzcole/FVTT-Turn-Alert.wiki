A Turn Alert can execute a macro when it is triggered. This *does not* use the built in `Macro#execute` method to execute the macro. When executing a macro from an alert, the context constants `token`, `speaker`, and `actor` have different meaning in that they all refer to the combatant that the alert is attached to. So using `token` in a macro executed by an alert will not refer to the selected token, it will refer to the token whose turn the alert is on.

Note that the `character` constant is unchanged, it will still refer to the user's claimed character.

## Compatibility

Please note that macros triggered from an alert are *not* currently compatible with the "advanced macros" feature from The Furnace. This is because Turn Alert uses a non-standard execute method in order to change the contextual constants used for the macro. I will investigate compatibility, but I make no promises.

If your macro uses `return` or `await`, that will not work out of the box, however you can easily work around this issue by wrapping your macro code in a function:

```js
async function main() {
    // your macro code here. It can use both "return" and "await"
}
main();
```