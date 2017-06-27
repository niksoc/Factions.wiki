This page will help you integrate an existing content module with factions, ie  to make existing logic be influenced by the factions of the characters.

We will follow a running example: a [Trade module](https://github.com/niksoc/Trade/).
So there's an existing (basic) Trade module that allows transactions between a buyer and seller. A buyer can view the catalogue of the seller and can purchase items. Now we want to integrate Trade with Factions. Let's say we want some factions to not allow trade with certain other factions, or/and we want the sellers to give a discount to members of their faction.
### Creation of a module
We first create a new module with dependencies including both the Factions module and the Trade module and call it the [TradeFactionIntegration](https://github.com/niksoc/TradeFactionIntegration) module (the completed version of which you can find via the link). 
### Creation of Policies
We create the policies which will contain all the data needed by the logic. In our case, we need two:
* one to hold data regarding trade between members of two different factions. This will be a `TwoWayPolicy`. We will name this policy `ExternalTradePolicy` and it will contain a single boolean `tradeAllowed`.
* one to hold data regarding trade between members of the same faction. This will be an `InternalPolicy`. We will name this policy `InternalTradePolicy` and it will contain a single float value `discount`.

Policy classes have to follow this template, where PolicyType can be any of `InternalPolicy`, `OneWayPolicy` or `TwoWayPolicy`:
```java
@MappedContainer
public class MyPolicyName extends TwoWayPolicy {
    // fields. must contain only primitive fields
    @Override
    public List<FieldDescriptor> getFieldDescriptions() {
        // return field descriptions. This is used by the FactionsInfoScreen.
    }
}
```
Policies of TradeFactionIntegration can be found [here](https://github.com/niksoc/TradeFactionIntegration/tree/master/src/main/java/org/terasology/tradeFactionIntegration/policies).
### Creation of Policy Components
Each policy needs to have a policy component. These are needed by Factions internally and are not to be used in your code. They follow the template:
```java
public class MyPolicyNameComponent extends PolicyComponent<MyPolicyName> {
    private Map<String, MyPolicyName> policyMap = new HashMap<>();

    @Override
    public MyPolicyName newDefaultPolicy() {
        return new MyPolicyName();
    }

    @Override
    public Map<String, MyPolicyName> getPolicyMap() {
        return policyMap;
    }
}
```
The policyComponents for TradeFactionIntegration can be found [here](https://github.com/niksoc/TradeFactionIntegration/tree/master/src/main/java/org/terasology/tradeFactionIntegration/policyComponents).
> Implementation Note: Factions uses an entity as a database for persistence reasons. The entity uses the policy component to store the policy information. This is needed as the type of policy to be stored is not known to the Factions module.
### Creation of Policy prefabs
A prefab has to be created for each policy. This is used by the FactionsSystem to register the policy and also to gather metadata about the policy for the UI.
The template is:
```json
{
  "myPolicyName":{},
  "factionPolicy": {
    "name": "Display name of the policy",
    "category": "Which category the policy belongs to",
    "description": "A description of the policy"
  }
}
```
A concrete example from tradeFactionsIntegrations:
```json
{
  "externalTradePolicy":{},
  "factionPolicy": {
    "name": "External Trade",
    "category": "Trade",
    "description": "Inter-Faction trade relations"
  }
}
```
### Creation of System(s)
Now we can go ahead and write the logic for our desired features. These will be done by intercepting events sent/received by the Trade module.
The events used in the Trade module are - `TradeInitiatedEvent` (sent to initiate a trade between buyer and seller), `PriceDeterminerEvent` (sent to determine the price of an item) `TransactionRequestEvent` & `TransactionEvent`.
For our purposes, we choose to intercept the first two events and handle them like so:
* `TradeInitiatedEvent` - Apply the external policy, consuming the event if trade is not allowed
* `PriceDeterminerEvent` - Apply the internal policy, giving discount in price in same faction trade.

To obtain policy data, use the methods of the FactionSystem by injecting it into your system.
The API method names of the factionSystem are:
```
getFactions
saveInternalPolicy
getInternalPolicy
saveOneWayPolicy
getOneWayPolicy
saveTwoWayPolicy
getTwoWayPolicy
registerPolicyChangeSubscriber
```

The system can be found [here](https://github.com/niksoc/TradeFactionIntegration/blob/master/src/main/java/org/terasology/tradeFactionIntegration/TradeFactionIntegrationSystem.java).

We can also subscribe to changes in other policies by registering an `InternalPolicyChangeSubscriber` or an `ExternalPolicyChangeSubscriber`. Example: 
```java
public class TradeFactionIntegrationSystem extends BaseComponentSystem {
    @In
    FactionSystem factionSystem;

    @Override
    public void postBegin() {
        factionSystem.registerPolicyChangeSubscriber(FriendlinessPolicy.class, (newPolicy, faction) -> {
            // logic here
        });
    }
```