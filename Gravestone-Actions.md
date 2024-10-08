Learn how to create Gravestone Action !

First, Gravestone Action (GA) can be created only with code. Like an item, you need to create a custom class that extends `GravestoneAction` :

## Creation
```java
public class YourCustomAction extends GravestoneAction {

    public SetNightAction() {
    }

    @Override
    public void run(Player player, PlayerFightData fightData) {
        //Blablabla
    }
}
```
The code in the `run` method will be executed when a player will start a gravestone. Here, the day time will be set to night.

## Registry
To register an action, you need to create a DefferedRegister<GravestoneAction> and then register your GA like how you register an Item.

```java
    public static final DeferredRegister<GravestoneAction> GRAVESTONE_ACTION = DeferredRegister.create(GraveyardsRegistry.GRAVESTONE_ACTION, YourMod.MODID);

    public static final Supplier<GravestoneAction> YOUR_ACTION= GRAVESTONE_ACTION.register("your_action", YourCustomAction ::new);
```

And then in your main mod class : 

```java
        YourGravestoneRegistryClass.GRAVESTONE_ACTION.register(modEventBus);
```

## Default available Actions

| Location                        | Action                                                 |
| :------------------------------ | :----------------------------------------------------: |
| `graveyards:set_night`          | Set the night                                          |
|  `graveyards:strike_gravestone` | Strike a lightningbolt 3 blocks under the gravestone   | 
