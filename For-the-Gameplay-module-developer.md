For your gameplay module you have decided to add in Factions. You've enabled a bunch of factionIntegration modules as well. This page will tell you how to specify the particular Factions to be created and how to specify which faction a character belongs to.

### Faction creation
For each faction create a prefab like so:
```json
{
  "faction": {
    "name": "Dwarves"
  }
}
```
Faction names have to be unique. Do not use characters `&` and `>` in the faction names for reasons that will be explained in the next section. Factions can be created at runtime using the `createFaction` method of the FactionSystem.

### Faction configuration
Instead of having the policies of the factions all start with the same default values, you can specify the policy values that you want in a prefab to introduce some interesting variation. For example:
```json
{
  "factionDatabase": {},
  "internalTradePolicy": {
    "policyMap": {
      "Elves": {
        "discount": 0.7
      },
      "Dwarves": {
        "discount": 0.8
      }
    }
  },
  "externalTradePolicy": {
    "policyMap": {
      "Dwarves&Elves": {
        "tradeAllowed": false
      }
    }
  }
}
```
For `TwoWayPolicy`s separate the two faction names with an `&` as shown and for `OneWayPolicy`s separate them with an '>' which also indicates the direction. The `factionDatabase:{}` is used internally and the component should not be used in your code. Only one prefab must contain `factionDatabase:{}`, else the prefabs will be ignored.
### Faction Membership
This is specified by the `FactionMemberComponent`. Simply add the component to an entity to make it belong to a faction. Changing `factionMemberComponent.name` will change the faction the entity belongs to.