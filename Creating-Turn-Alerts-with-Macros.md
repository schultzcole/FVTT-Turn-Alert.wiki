*Written for Turn Alert version 1.1.1*

A collection of helpful snippets and macros. Full working example macros can be found at [the bottom](#example-macros).

## Toolbox

The toolbox is a list of snippets that you can plug and play to build a creation macro from scratch, or drop into an existing macro to alter its behavior.

### Turn ID

A turn alert requires the id of the turn that it will be added to, or `null` to add the alert to the top of the round. There can be a variety of ways of getting the ID for the turn you want specifically.

#### Current Turn

```js
const turnId = game.combat.combatant._id;
```

#### Specific Turn Number

```js
const turnIndex = 2; // 0-based index of the turn you want to add the alert to.
const turnId = game.combat.turns[turnIndex]._id;
```

#### Specific Combatant (By Actor Name)

Please note that this snippet might not behave exactly as you want when multiple combatants have the actor name you are looking for. It will always get the ID of the first combatant in the turn order that has the given name.

```js
const combatantName = "My Favorite Character";
const turnId = game.combat.turns.find(turn => turn.actor.data.name === combatantName)._id;
```

#### Specific Combatant (By Token Name)

Please note that this snippet might not behave exactly as you want when multiple combatants have the token name you are looking for. It will always get the ID of the first combatant in the turn order that has the given name.

```js
const combatantName = "My Fav Char";
const turnId = game.combat.turns.find(turn => turn.token.name === combatantName)._id;
```

#### Specific Combatant (By Token)

Useful for applying an alert on the turn of the currently selected token.

```js
// assuming `token` is defined.
const turnId = game.combat.turns.find(turn => turn.tokenId === token.data._id)._id;
```

#### Specific Character (By Actor ID)

Useful when a player will be running a macro to create an alert for a specific actor. You can set the actorId however you wish, however this specific example uses the user's "claimed" actor. Note that it will throw an error if the user has not "claimed" an actor (thus it will likely fail for GMs).

```js
const actorId = game.user.character.data._id;
const turnId = game.combat.turns.find(turn => turn.actor.data._id === actorId)._id;
```

### Round Number

For the most part, round number is very straight forward. However you may wish to achieve some more advanced behavior

#### Next Round

This will trigger on the combatant's next turn in the *next* round (regardless of whether the token has acted yet in this round).

```js
const roundNumber = 1;
const roundAbsolute = false;
```

#### Specific Round

Triggers on the round number specified, not relative to the created round.

```js
const roundNumber = 10;
const roundAbsolute = true;
```

#### Combatant's Next Turn

Useful when applying an effect to a combatant and you want it to trigger on the token's next turn, even if their turn hasn't occurred yet in the current round.

##### When the combatant's turn index is known
```js
// assuming combatantTurnIndex is defined.
const currentTurnIndex = game.combat.data.turn;
const roundNumber = currentTurnIndex < combatantTurnIndex ? 0 : 1; // if we are currently before the combatant's turn, this round, otherwise next round.
const roundAbsolute = false;
```

##### When the combatant's turn ID is known
```js
// assuming turnId is defined.
const currentTurnIndex = game.combat.data.turn;
const combatantTurnIndex = game.combat.turns.findIndex(turn => turn._id === turnId);
const roundNumber = currentTurnIndex < combatantTurnIndex ? 0 : 1;
const roundAbsolute = false;
```

##### When the alert triggers at the end of the combatant's turn
```js
// assuming combatantTurnIndex is defined.
const currentTurnIndex = game.combat.data.turn;
const roundNumber = currentTurnIndex <= combatantTurnIndex ? 0 : 1; // if we are currently before or on the combatant's turn, this round, otherwise next round.
const roundAbsolute = false;
```

## Example Macros

Each example has comments for parameters which are being newly introduced or used in a new way. Reference previous examples for a description of parameters without a comment.

### Basic Examples

#### Message on the next round

Create a new turn alert on the **current combatant's turn** that triggers at the **start of the turn** in the next round with given **message**.

```js
const alertData = {
    combatId: game.combat.data._id, // add the alert to the current combat
    createdRound: game.combat.data.round, // the alert was created on the current round of combat
    round: 1, // this, combined with "roundAbsolute: false", indicates that the alert will trigger one round from the current round.
    roundAbsolute: false, // indicates that the "round" field is relative to the "createdRound"
    turnId: game.combat.combatant._id, // the alert will trigger on the turn it was created on
    message: "The basic-est", // the chat message that will be displayed when the alert is triggered
    userId: game.userId, // indicate the user that originally created the alert
    recipientIds: [] // the message will be sent to all players
}

TurnAlert.create(alertData); // Create a new turn alert with no confirmation
```

#### Macro on the next round

Create a new turn alert on the **current combatant's turn** that triggers at the **start of the turn** in the next round that **executes a macro** called "My Macro".

```js
const alertData = {
    combatId: game.combat.data._id,
    createdRound: game.combat.data.round,
    round: 1,
    roundAbsolute: false,
    turnId: game.combat.combatant._id,
    macro: "My Macro", // the name of the macro to run. this can also be the macro id if you have it (id is more reliable, just in case there are multiple macros with the same name)
    userId: game.userId
}

TurnAlert.create(alertData);
```

#### Alert on a specific round of combat

Create a new turn alert that triggers on a **specific round of combat** at the **top of the round**.

```js
const alertData = {
    combatId: game.combat.data._id,
    round: 10, // this, combined with "roundAbsolute: true", indicates that the alert will trigger on round 10.
    roundAbsolute: true, // indicates that the "round" field is absolute
    turnId: null, // the alert will trigger at the top of the round
    message: "Round 10!",
    userId: game.userId,
    recipientIds: []
}

TurnAlert.create(alertData);
```

#### Alert at the end of the turn

Create a new turn alert that will trigger at the **end of the turn** on the next round.

```js
const alertData = {
    combatId: game.combat.data._id,
    createdRound: game.combat.data.round,
    round: 1,
    roundAbsolute: false,
    turnId: game.combat.combatant._id,
    endOfTurn: true, // the alert will trigger at the end of the turn, rather than the start
    message: "Occurs at the end of the turn!",
    userId: game.userId,
    recipientIds: []
}

TurnAlert.create(alertData);
```

### Repeating Alerts

#### Create an alert that begins repeating immediately

Begins repeating in the **next round of combat**, **repeats every round**, and **doesn't expire**.

```js
const alertData = {
    combatId: game.combat.data._id,
    createdRound: game.combat.data.round,
    round: 1,
    roundAbsolute: false,
    turnId: game.combat.combatant._id,
    repeating: {
        frequency: 1 // the alert will repeat every round
    },
    message: "Triggers every turn",
    userId: game.userId,
    recipientIds: []
}

TurnAlert.create(alertData);
```

#### Create an alert that begins repeating after a delay and expires

Begins repeating **5 rounds from now**, **repeats every round**, and **expires 5 rounds after beginning**.

```js
const alertData = {
    combatId: game.combat.data._id,
    createdRound: game.combat.data.round,
    round: 5,
    roundAbsolute: false,
    turnId: game.combat.combatant._id,
    repeating: {
        frequency: 1,
        expire: 5, // this, combined with "expireAbsolute: false" will cause the alert to expire 5 rounds after the initial trigger
        expireAbsolute: false // indicates that the expire round is relative to the initial trigger round
    },
    message: "Starts in 5 turns then repeats every turn for another 5 turns",
    userId: game.userId,
    recipientIds: []
}

TurnAlert.create(alertData);
```

### Advanced Topics

#### Configure alert prior to saving

This example is the same as the [basic message example above](#message-on-the-next-round), except that it opens the Turn Alert Configuration dialog for editing rather than just creating the alert.

```js
const alertData = {
    combatId: game.combat.data._id,
    createdRound: game.combat.data.round,
    round: 1,
    roundAbsolute: false,
    turnId: game.combat.combatant._id,
    message: "Super basic, but editable!",
    userId: game.userId,
    recipientIds: []
}

new TurnAlertConfig(alertData).render(true); // Open the Turn Alert Configuration dialog with the data rather than creating a new alert.
```