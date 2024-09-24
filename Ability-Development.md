# Prerequisites
There are two strict prerequisites you must have before diving into ability development:
* Knowledge and experience with the Java programming language
* Ability to use a Java-compatible IDE
* Maven / Gradle knowledge and experience (enough to build a jar)

If you do not have either of these prerequisites, **stop here and take time to learn them**.

Other useful skills that aren't strictly needed to make an ability:
* Understanding of basic math, majorly algebra and trigonometry
* Experience with Spigot's API

These will be immensely helpful when making abilities, but the basics will be explained below.

# Introduction to Abilities
Abilities are the way players can use their element(s) to interact with the world around them. For development purposes, they are split into two parts:
* AbilityInfo, the class providing all the necessary info about ability type, descriptive info, and activation methods.
* AbilityInstance, the class providing instance-specific of the ability progressing in the world.

Through this tutorial, we'll be making a Fireblast ability, and our parts will be Fireblast and FireblastInstance.

We'll start with Fireblast, the class extending AbilityInfo. The only thing we'll need to implement for AbilityInfo is a default constructor (one without any parameters). In this constructor, we'll call the super constructor which is expecting our ability name, description, author, version, and ElementRelation. An element relation just describes what elements the ability is related to. For our ability, the constructor would look like this:
```java
public Fireblast() {
    super("Fireblast", "A simple firebending technique for throwing fireballs at your enemies.", "Simplicitee", "1.0", ElementRelation.single(Element.FIRE));
}
```

Our AbilityInfo class should implement at least one of the following interfaces:
* Bindable: triggers from normal actions (left click, sneak, etc) while on the hotbar slot it is bound to
* Combo: triggers from a sequence of specific actions done on specific bound abilities
* Passive: triggers automatically when the player joins

For our purposes, Fireblast will only be Bindable, so we'll implement the two methods Bindable needs, `createBindInstance(AbilityUser, Trigger, Event)` and `getBindUsage()`. The former method handles how to activate the ability when a trigger happens on the slot its bound to, while the latter gives a more detailed description of how to use the ability.

The `createBindInstance` method is a good place to check for start conditions like if the user has the ability on cooldown and if the trigger is one your ability should activate from. We want Fireblast to activate when the user left clicks while off cooldown, so we'll add that check in and detail it in our `getBindUsage` method:
```java
@Override
public AbilityInstance<?> createBindInstance(AbilityUser user, Trigger trigger, Event provider) {
    if (!user.hasCooldown(this) && trigger == Trigger.LEFT_CLICK) {
        return new FireblastInstance(this, user);
    }

    return null;
}

@Override
public String getBindUsage() {
    return "Left click to throw a fireball where you're looking.";
}  
```

That covers the basics of an AbilityInfo class. We'll revisit this class a bit later in the tutorial, but for now we can move onto FireblastInstance, our class that extends AbilityInstance.
# Ability Instances
The first thing to notice about AbilityInstance is that it is a generic type, meaning that when we extend it we will need to give it a type. This is going to be our AbilityInfo type, Fireblast in our case. Our FireblastInstance should look like this:
```java
public class FireblastInstance extends AbilityInstance<Fireblast> {}
```

From here, we'll need to implement a constructor for FireblastInstance, and we'll stick with the one our IDE should generate for us:
```java
public FireblastInstance(Fireball provider, AbilityUser user) {
    super(provider, user);
}
```

We'll come back to the constructor later, but for now we'll implement the other methods required by AbilityInstance: `onStart()`, `onUpdate(double)`, and `onStop()`. The way an AbilityInstance progresses through its lifetime is as follows:
1. AbilityInstance is constructed through an activation trigger
2. Attributes are modified
3. AbilityInstance is started (`onStart` is called)
4. AbilityInstance begins updating (`onUpdate` is called every game tick until it returns false)
5. AbilityInstance is stopped (`onStop` is called)

The `onStart` method returns a boolean for whether it was able to successfully start. This is useful for any starting conditions that rely upon ability values that would be modified through the Attribute system.

The `onUpdate` method returns a boolean for whether the instance should keep updating or not.

The `onStop` method is called when the ability stops updating and is useful for removing any model entities and such.

For now we'll just put a message in the `onStart` method but still have it return false, and leave the other methods as their defaults:
```java
@Override
protected boolean onStart() {
    user.sendMessage("You activated Fireblast");
    return false;
}

@Override
protected boolean onUpdate(double timeDelta) {
    return false;
}

@Override
protected void onStop() {}
```
Since we are returning false in `onStart`, our `onUpdate` and `onStop` will never be called. Now we could build our ability using Maven/Gradle, put it on a server, bind it, and left click to see our message in chat.
# Locations & Effects
To make anything appear in the world, we need to work with locations. Almost all abilities are going to originate from the user, so we can use `AbilityUser#getLocation` or `AbilityUser#getEyeLocation` to get a location for our ability to start at. Now that we have a location, we'll want to play visual effects at/around the location to show our ability in the world.

# Vectors & Locomotion

# Hitting Blocks & Entities

# Configuration