*Written for Turn Alert 1.3.0*

A Turn Alert can execute a macro when it is triggered. This *does not* use the built in `Macro#execute` method to execute the macro. When executing a macro from an alert, the context constants `token`, `speaker`, and `actor` have different meaning in that they all refer to the token, speaker, and actor of the combatant that the alert is attached to. So using `token` in a macro executed by an alert will not refer to the selected token, it will refer to the token whose turn the alert is on.

Note that `actor` refers to the "prototype" actor that the combatant is an instance of. This is consistent with core behavior for macros. If you want the specific actor instance (to update or otherwise), use `token.actor`.

Also note that the `character` constant is unchanged, it will still refer to the user's claimed character.

## Arguments

Arguments can be provided at the time that the alert is created that will be available for the triggered macro when it is executed.

The following is a simple example of how to use this feature:

### Creation

The following macro will create an alert which will provide arguments to the macro when it executes.

```js
const alertData = {
    round: 1,
    roundAbsolute: false,
    turnId: game.combat.combatant._id,
    macro: "Arguments Test",
    args: [ "Alice", "Bob", "Charlie" ],
};

TurnAlert.create(alertData);
```

### Execution

This is the "Arguments Test" macro that will be executed by the above alert.

```js
console.log(`Greetings to my three friends, ${args[0]}, ${args[1]}, and ${args[2]}.`); // prints "Greetings to my three friends, Alice, Bob, and Charlie."
```

Obviously this is an overly simplistic example, but you could add whatever data you would like, including the IDs of user's targeted tokens at the time the alert was created, options that can modify the behavior of the macro, etc.

At this time (and probably in perpetuity), macro arguments can only be used when the Turn Alert is created programmatically.

## Compatibility

Please note that macros triggered from an alert are *not* currently compatible with the "advanced macros" feature from The Furnace. This is because Turn Alert uses a non-standard execute method in order to change the contextual constants used for the macro. I will investigate compatibility, but I make no promises.

If your macro uses `return` or `await`, that will not work out of the box, however you can easily work around this issue by wrapping your macro code in a function:

```js
async function main() {
    // your macro code here. It can use both "return" and "await"
}
main();
```