To properly make a Fake Out strike in pf2e we're going to need two effects (one that goes on the actor using Fake Out, and one that the first effect will automatically apply to the target) and a macro. Effect 1 needs three [Rule Elements](https://github.com/foundryvtt/pf2e/wiki/Quickstart-guide-for-rule-elements) on it. Two to handle the 'did damage to enemy since the start of your last turn' +1:

```json
{
  "key": "RollOption",
  "toggleable": true,
  "option": "fake-out-previously-injured",
  "value": false,
  "domain": "attack-roll",
  "label": "Previously injured target this turn"
}
```
```json
{
  "key": "FlatModifier",
  "label": "Previously Injured",
  "selector": "attack-roll",
  "value": 1,
  "type": "circumstance",
  "predicate": [
    "fake-out-previously-injured"
  ]
}
```
And a third to apply Effect 2 to the target when we Strike: 
```json
{
  "key": "EphemeralEffect",
  "selectors": [
    "attack-roll"
  ],
  "uuid": "<PLACEHOLDER>"
}
```
keep that `<PLACEHOLDER>` in mind, we're going to edit it in a sec.

Creating the effect (you can just paste RE data in, the 'type' that it defaults to doesn't matter, just the `key` in the pasted data):

https://github.com/user-attachments/assets/9c659836-d5b4-44ce-89ac-a791570088f2

Then we make Effect 2, which needs two REs, the first blanks *all* bonuses to AC (except the one we're about to add), effectively setting it to the creature base of `10`:

```json
{
  "key": "AdjustModifier",
  "mode": "override",
  "selector": "ac",
  "value": 0,
  "predicate": [
    {
      "not": "modifier:slug:fake-out-dc"
    }
  ]
}
```
and the second which then adds `5` to AC bringing us up to the remaster base Aid DC of `15`. Change this value to taste.
```json
{
  "key": "FlatModifier",
  "label": "Fake Out DC",
  "selector": "ac",
  "value": 5,
  "slug": "fake-out-dc"
}
```

https://github.com/user-attachments/assets/e59f60ed-2311-4757-9ff9-132027eee1c2

