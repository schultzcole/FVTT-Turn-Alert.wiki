A listing of example macros showing how to create new Turn Alerts.

***

Create a new turn alert on the current combatant's turn that triggers at the start of the next turn with the message "Shield"
```js
const combatData = game.combat.data;
const alertData = {
    combatId: combatData._id, // add the alert to the current combat
    createdRound: combatData.round, // the alert was created on the current round of combat
    turnId: combatData.combatants[combatData.turn]._id, // the alert will trigger on the turn it was created on
    round: 1, // this, combined with "roundAbsolute: false", indicates that the alert will trigger one round from the current round.
    roundAbsolute: false, // indicates that the "round" field is relative to the "createdRound"
    message: "Shield", // the chat message that will be displayed when the alert is triggered
    userId: game.userId // indicate the user that originally created the alert
}

TurnAlert.create(alertData);
```

***

Create a new turn alert on the current combatant's turn that triggers at the start of the next turn that executes a macro called "My Macro"
```js
const combatData = game.combat.data;
const alertData = {
    combatId: combatData._id, // add the alert to the current combat
    createdRound: combatData.round, // the alert was created on the current round of combat
    turnId: combatData.combatants[combatData.turn]._id, // the alert will trigger on the turn it was created on
    round: 1, // this, combined with "roundAbsolute: false", indicates that the alert will trigger one round from the current round.
    roundAbsolute: false, // indicates that the "round" field is relative to the "createdRound"
    macro: "My Macro", // the name of the macro to run. this can also be the macro id if you have it (id is more reliable, just in case there are multiple macros with the same name)
    userId: game.userId // indicate the user that originally created the alert
}

TurnAlert.create(alertData);
```

***

Set some default preset settings, including setting the whisper recipient to be just the current user, then open the Turn Alert Configuration dialog to confirm, edit, and save the alert.
```js
const combatData = game.combat.data;
const alertData = {
    combatId: combatData._id, // add to the current combat
    createdRound: combatData.round, // set the round that the alert was created in
    round: 5, // set what round the alert will trigger on. This is the default, it can be changed in the config dialog
    roundAbsolute: false, // indicates that the "round" is relative to the "createdRound"
    turnId: combatData.combatants[combatData.turn]._id, // add to the current combatant's turn
    message: "Dragon Breath Weapon", // the message
    userId: game.userId, // indicates the user that created the alert
    recipientIds: [ game.userId ] // whisper the message to the current user only
};

new TurnAlertConfig(alertData).render(true);
```