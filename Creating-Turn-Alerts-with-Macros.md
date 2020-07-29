A collection of helpful snippets and macros. Full working example macros can be found at [the bottom](#example-macros).

## Toolbox

The toolbox is a list of snippets that you can plug and play to build a creation macro from scratch, or drop into an existing macro to alter its behavior.

### Combat ID

When creating a turn alert, you must provide the ID of the combat that the alert will be added to. In the majority of cases, this will be the currently active combat. You can easily get the current combat id with the following snippet:

```js
const combatId = game.combat.data._id;
```

### Turn ID

A turn alert also requires the id of the turn that it will be added to, or `null` to add the alert to the top of the round. There can be a variety of ways of getting the ID for the turn you want specifically.

#### Current Turn

```js
const turnId = game.combat.combatant._id;
```

#### Specific Turn Number

```js
const turnIndex = 2; // 0-based index of the turn you want to add the alert to.
const turnId = game.combat.turns[turnIndex]._id;
```

#### Specific Combatant (By Name)

Please note that this snippet might not behave exactly as you want when multiple combatants have the name you are looking for. It will always get the ID of the first combatant in the turn order that has the given name.

```js
const combatantName = "My Favorite Actor"; // Note that this is the *token name* not the *actor name*.
const turnId = game.combat.turns.find(turn => turn.token.name === combatantName)._id; // Note that this will not handle duplicates
```

#### Specific Combatant (By Token)

Useful for applying an alert on the turn of the currently selected token.

```js
// assuming `token` is defined.
const turnId = game.combat.turns.find(turn => turn.tokenId === token.data._id)._id;
```

### Round Number

For the most part, round number is very straight forward. However you may wish to achieve some more advanced behavior

#### Next Round

This will trigger on the combatant's next turn in the *next* round (regardless of whether the token has acted yet in this round).

```js
const roundNumber = 1;
const roundAbsolute = false;
```

#### Combatant's Next Turn

Useful when applying an effect to a combatant and you want it to trigger on the token's next turn, even if their turn hasn't occurred yet in the current round.

##### When the combatant's turn index is known
```js
// assuming combatantTurnIndex is defined.
const currentTurnIndex = game.combat.data.turn;
const roundNumber = currentTurnIndex < combatantTurnIndex ? 0 : 1; // if we are currently before the combatant's turn, this round, otherwise next round.
const roundAbsolute = true;
```

##### When the combatant's turn ID is known
```js
// assuming turnId is defined.
const currentTurnIndex = game.combat.data.turn;
const combatantTurnIndex = game.combat.turns.findIndex(turn => turn._id === turnId);
const roundNumber = currentTurnIndex < combatantTurnIndex ? 0 : 1;
const roundAbsolute = true;
```

##### When the alert triggers at the end of the combatant's turn
```js
// assuming combatantTurnIndex is defined.
const currentTurnIndex = game.combat.data.turn;
const roundNumber = currentTurnIndex <= combatantTurnIndex ? 0 : 1; // if we are currently before or on the combatant's turn, this round, otherwise next round.
const roundAbsolute = true;
```

## Example Macros

### Basic Examples

#### Message on the next round

Create a new turn alert on the current combatant's turn that triggers at the start of the next turn with the message "Shield".

```js
const combatData = game.combat.data;
const alertData = {
    combatId: combatData._id, // add the alert to the current combat
    createdRound: combatData.round, // the alert was created on the current round of combat
    round: 1, // this, combined with "roundAbsolute: false", indicates that the alert will trigger one round from the current round.
    roundAbsolute: false, // indicates that the "round" field is relative to the "createdRound"
    turnId: game.combat.combatant._id, // the alert will trigger on the turn it was created on
    message: "Shield", // the chat message that will be displayed when the alert is triggered
    userId: game.userId // indicate the user that originally created the alert
}

TurnAlert.create(alertData);
```

#### Macro on the next round

Create a new turn alert on the current combatant's turn that triggers at the start of the next turn that executes a macro called "My Macro".

```js
const combatData = game.combat.data;
const alertData = {
    combatId: combatData._id, // add the alert to the current combat
    createdRound: combatData.round, // the alert was created on the current round of combat
    round: 1, // this, combined with "roundAbsolute: false", indicates that the alert will trigger one round from the current round.
    roundAbsolute: false, // indicates that the "round" field is relative to the "createdRound"
    turnId: game.combat.combatant._id, // the alert will trigger on the turn it was created on
    macro: "My Macro", // the name of the macro to run. this can also be the macro id if you have it (id is more reliable, just in case there are multiple macros with the same name)
    userId: game.userId // indicate the user that originally created the alert
}

TurnAlert.create(alertData);
```

#### Alert on a specific round of combat

Create a new turn alert that triggers on a specific round of combat at the top of the round.

```js
const combatData = game.combat.data;
const alertData = {
    combatId: combatData._id, // add the alert to the current combat
    round: 10, // this, combined with "roundAbsolute: true", indicates that the alert will trigger on round 10.
    roundAbsolute: true, // indicates that the "round" field is absolute
    turnId: null, // the alert will trigger at the top of the round
    message: "Round 10!", // the message
    userId: game.userId // indicate the user that originally created the alert
}

TurnAlert.create(alertData);
```

#### Alert at the end of the turn

Create a new turn alert that will trigger at the end of the turn on the next round.

```js
const combatData = game.combat.data;
const alertData = {
    combatId: combatData._id, // add the alert to the current combat
    createdRound: combatData.round, // the alert was created on the current round of combat
    round: 1, // this, combined with "roundAbsolute: false", indicates that the alert will trigger one round from the current round.
    roundAbsolute: false, // indicates that the "round" field is relative to the "createdRound"
    turnId: game.combat.combatant._id, // the alert will trigger on the turn it was created on
    endOfTurn: true, // the alert will trigger at the end of the turn, rather than the start
    message: "Shield", // the chat message that will be displayed when the alert is triggered
    userId: game.userId // indicate the user that originally created the alert
}

TurnAlert.create(alertData);
```

### Repeating Alerts

#### Create an alert that begins repeating immediately

### Advanced Topics

#### Configure alert prior to saving

This example is the same as the [basic message example above](#message-on-the-next-round), except that it opens the Turn Alert Configuration dialog for editing rather than just creating the alert.

```js
const combatData = game.combat.data;
const alertData = {
    combatId: combatData._id, // add the alert to the current combat
    createdRound: combatData.round, // the alert was created on the current round of combat
    round: 1, // this, combined with "roundAbsolute: false", indicates that the alert will trigger one round from the current round.
    roundAbsolute: false, // indicates that the "round" field is relative to the "createdRound"
    turnId: game.combat.combatant._id, // the alert will trigger on the turn it was created on
    message: "Shield", // the chat message that will be displayed when the alert is triggered
    userId: game.userId // indicate the user that originally created the alert
}

new TurnAlertConfig(alertData).render(true);
```