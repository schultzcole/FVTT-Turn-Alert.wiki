*Written for Turn Alert version 1.4.0*

The two main API access points into the Turn Alert system are the `TurnAlert` and `TurnAlertConfig` classes. `TurnAlert` provides static methods for creating (`TurnAlert#create`), updating (`TurnAlert#update`), and deleting (`TurnAlert#delete`) alerts, while `TurnAlertConfig` is used to create and update alerts via a UI.

## Alert Data Schema

All turn alerts are defined by a plain old javascript object, which, when active, are stored in a combat's flags (`combat.data.flags.turnAlert.alerts`). The default data structure is as follows:

```js
{
    id: null,
    name: null,
    combatId: game.combat.data._id,
    createdRound: game.combat.data.round,
    round: 0,
    roundAbsolute: false,
    turnId: null,
    endOfTurn: false,
    repeating: null,
    label: null,
    message: null,
    recipientIds: [],
    macro: null,
    args: [],
    userId: game.userId,
}
```

### Property Descriptions

- **`id`:** the ID of the alert is set automatically when creating a new Turn Alert. When updating an alert, the id of the passed in alert object is used to determine which alert to update. You should never need to set this manually (in fact, if you do set it manually when creating a new alert, it will be overwritten).  
  - *Default is `null`, but will be set automatically in `TurnAlert#create`*
- **`name`:** a name by which this alert can be identified programmatically. You can use this for whatever you want really, but typically it should be a name unique to the effect that the alert corresponds to.
  - *Default is `null`*
- **`combatId`:** the ID of the combat to which this alert will be added.
  - *Default is `game.combat.data._id`*
- **`createdRound`:** the round number in which the alert was created. Used to determine trigger turn when `roundAbsolute` is false.
  - *Default is `game.combat.data.round`*
- **`round`:** the round number that the alert will trigger on. Behavior of this property depends on `roundAbsolute`. When `roundAbsolute` is `true`, the alert will trigger on the round number in `round`. When `roundAbsolute` is `false`, the alert will trigger `round` rounds after `createdRound`.
  - *Default is `0`*
- **`roundAbsolute`:** determines behavior of the `round` property. When `false`, the `round` property is considered to be relative to the `createdRound`. When `true`, the `round` property is considered to be absolute (or relative to round 0 of the combat if you prefer to think of it that way).
  - *Default is `false`*
- **`turnId`:** the ID of the turn/combatant that the alert will trigger on. Turn Alert uses turn ID rather than turn number because combatants can be added or removed from the combat, or turns could be reordered if initiative changes, invalidating previous turn numbers. When this is `null`, the alert will trigger at the top of the round.
  - *Default is `null`*
- **`endOfTurn`:** indicates whether the alert will trigger at the start or end of the given turn. If `false`, the alert will trigger when the combatant's turn begins. If `true`, the alert will trigger when the next turn begins.
  - *Default is `false`*
- **`repeating`:** an object that defines the repeat behavior of the alert. When `null`, the alert will not repeat. The repeat object has its own schema that looks like so:
  ```js
  {
      frequency: 1,
      expire: null,
      expireAbsolute: false,
  }
  ```
  - **`frequency`:** the number of rounds until the next repeat trigger. `1` means every round, `2` means every other round, etc. Weird things will happen if you make this less than 1.
    - *Default is `1`*
  - **`expire`:** the turn on which the repeating alert will expire. When `null`, the alert will never expire. Behavior of this property depends on `expireAbsolute`. When `expireAbsolute` is `true`, the alert will expire on the round number in `expire`. When `expireAbsolute` is `false`, the alert will expire `expire` rounds after the initial trigger round (as determined by `round` and `roundAbsolute`).
    - *Default is `null`*
  - **`expireAbsolute`:** determines behavior of the `expire` property. When `false`, the `expire` property is considered to be relative to the first round on which this alert triggered. When `true`, the `expire` property is considered to be absolute (or relative to round 0 of the combat if you prefer to think of it that way).
    - *Default is `false`*
  - *`repeating` defaults to `null`*
- **`label`:** the string that will be shown for this alert in the Combat Alerts window.
  - *Default is `null`*
- **`message`:** the chat message that will be displayed when the alert triggers. When `null` or empty, no chat message will be displayed. HTML and inline rolls in this field will be rendered correctly when the chat message is created.
  - *Default is `null`*
- **`recipientIds`:** an array of user IDs to which the alert `message` will be whispered. If the array is empty, it will be a public message.
  - *Default is `[]`*
- **`macro`:** the ID or name of the macro to execute when the alert triggers. When determining the macro to execute, Turn Alert first checks if this string matches any known Macro IDs (`game.macros.get(alert.macro)`), then checks by Name (`game.macros.getName(alert.macro)`). If `macro` is not `null` or empty, but does not match any known macro ID or Name, an `Error` will be thrown when the alert is triggered. The `TurnAlertConfig` UI will display a warning if the macro ID/Name could not be found, but `TurnAlert#create` and `TurnAlert#update` assume you know what you're doing.
  - *Default is `null`*
- **`args`:** an array of arguments that will be available to the `macro` defined above. These arguments can be accessed as `args` in the macro.
  - Some additional details on usage can be found [here](https://github.com/schultzcole/FVTT-Turn-Alert/wiki/Triggering-Macros-from-a-Turn-Alert#arguments).
  - *Default is `[]`*
- **`userId`:** the ID of the user that created this alert. The alert message and macro will be executed by this user when the alert is triggered.
  - *Default is `game.userId`*

## `TurnAlert` Public API

The `TurnAlert` class has the following static methods intended for public use: `create`, `update`, `delete`, `getAlertById`, `getAlertByName`, `getAlerts`, and `find`.

### `create`

*Added in Turn Alert 1.0.0*

```js
static async create(data)
```

The `create` method creates a brand new alert on a particular combat. It takes in a object which matches the schema defined above. If a particular property of the schema is not defined, the default value is added. On creation, an ID will be generated for the alert, even if an ID is already provided in the given data.

This method is asynchronous, as it must update the given combat on the server. If the user running the method is not capable of updating the combat (i.e. is a player), the alert data will be sent in a packet via sockets to the GM, where the alert will be created.

#### Errors

This method will throw an error if `combatId` does not match a known combat instance, if `turnId` is not defined, or if `turnId` is not null and the ID does not correspond with any combatants in the given combat.

### `update`

*Added in Turn Alert 1.0.0*

```js
static async update(data)
```

The `update` method updates a pre-existing alert. It takes in an object which matches the schema defined above. If a particular property of the schema is not defined, the value in the existing alert is used.

This method is asynchronous, as it must update the given combat on the server. If the user running the method is not capable of updating the combat (i.e. is a player), the alert data will be sent in a packet via sockets to the GM, where the alert will be updated.

#### Errors

This method will throw an error if `id` is not defined or does not match an alert on the given combat, or if `combatId` does not match a known combat instance. It does not validate `turnId`.

### `delete`

*Added in Turn Alert 1.0.0*

```js
static async delete(combatId, alertId)
```

The `delete` method removes a given alert from a given combat.

This method is asynchronous, as it must update the given combat on the server. If the user running the method is not capable of updating the combat (i.e. is a player), the `combatId` and `alertId` will be sent in a packet via sockets to the GM, where the alert will be deleted.

#### Errors

This method will throw an error if `combatId` does not match a known combat instance, or if `alertId` does not match an alert on the given combat.

### `getAlertById`

*Added in Turn Alert 1.3.0*

```js
static getAlertById(alertId, combatId)
```

Gets the alert data for the given alert and combat IDs. Combat ID is optional; if it is left `undefined` or `null`, it will assume the current combat. Returns `undefined` if `alertId` does not match any alerts on the given combat.

#### Errors

This method will throw an error if `combatId` does not match a known combat instance.

### `getAlertByName`

*Added in Turn Alert 1.4.0*

```js
static getAlertByName(alertName, combatId)
```

Gets the first alert with a name that matches `alertName`. Combat ID is optional; if it is left `undefined` or `null`, it will assume the current combat. Returns `undefined` if `alertId` does not match any alerts on the given combat.

#### Errors

This method will throw an error if `combatId` does not match a known combat instance.

### `getAlerts`

*Added in Turn Alert 1.3.0*

```js
static getAlertById(combatId)
```

Returns an array of all alerts on the given combat. Combat ID is optional; if it is left `undefined` or `null`, it will assume the current combat.

#### Errors

This method will throw an error if `combatId` does not match a known combat instance.

### `find`

*Added in Turn Alert 1.3.0*

```js
static find(predicate, combatId)
```

Returns the first alert on the given combat that matches the given predicate function. Combat ID is optional; if it is left undefined or null, it will assume the current combat.

Exactly identical to

```js
TurnAlert.getAlerts(combatId).find(predicate);
```

#### Errors

This method will throw an error if `combatId` does not match a known combat instance.

## `TurnAlertConfig` Public API

Essentially the only methods on `TurnAlertConfig` that you need to be worried about are the constructor and `render`. `TurnAlertConfig` is a `FormApplication`, so basically anything that will work for a `FormApplication` will work for `TurnAlertConfig`.

The `TurnAlertConfig` constructor takes in a turn alert object that matches the schema above, exactly like `TurnAlert#create`, except that if an `id` is defined, it will update the given alert, rather than creating a new one.

The constructor will throw an error if the `combatId` provided in the turn alert data does not match any known combat instance.

Basic usage should look like so:

```js
new TurnAlertConfig(alertData).render(true);
```