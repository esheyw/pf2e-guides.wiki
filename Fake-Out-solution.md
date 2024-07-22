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

Next we need to replace the placeholder in Effect 1 with the UUID of Effect 2. To get the UUID, just left-click(v12+) or right-click(v11 or earlier) the book icon in the effect's header bar:

![](https://i.imgur.com/hoSFZjq.png)

and it'll be put into your clipboard. Then open Effect 1, go down to the EphemeralEffect RE, and replace `<PLACEHOLDER>` by pasting:

![](https://i.imgur.com/w3UBkhg.png)

Now we need to tie these together with a macro. Copy the UUID of Effect 1, you'll need to paste it into the following:
```js
if (!actor) return ui.notifications.error("Please select your token or assign yourself a character with a token on the current scene.");
if (game.users.targets.size === 0) return ui.notifications.error("Fake Out requires a target")

const selfEffectBase = fromUuidSync("EFFECT 1 UUID HERE");
const [selfEffect] = await actor.createEmbdeddedDocuments("Item", [selfEffectBase])

/*
 * actions[0] is top action in your list. This will, in most cases, be the ranged weapon you want to strike with.
 * If you want to be more specific, actions.find(a => a.slug === "weapon-slug") should be sufficient unless you're
 * holding more of one of the same weapon, in which case you can use actions.find(a => a.label === "Displayed Label")
 * just be aware that that will change with the item name, including when you change runes.
 */
const strikeAction = actor.system.actions[0] 
// variants[0] is MAP 0, which should always be correct for a reaction. Change to 1 or 2 if that's not true in your case for some reason.
await strikeAction.variants[0].roll({ consumeAmmo: false });
await selfEffect.delete();
```


