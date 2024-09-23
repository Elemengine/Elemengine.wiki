# Chapter 0 - Prerequisites
There are two strict prerequisites you must have before diving into ability development:
* Knowledge and experience with the Java programming language
* Ability to use a Java-compatible IDE

If you do not have either of these prerequisites, **stop here and take time to learn them**.

Other useful skills that aren't strictly needed to make an ability:
* Maven / Gradle knowledge and experience
* Understanding of basic math, majorly algebra and trigonometry
* Experience with Spigot's API

These will be immensely helpful when making abilities, but the basics will be explained below.

# Chapter 1 - Introduction to Abilities
Abilities are the way players can use their element(s) to interact with the world around them. For development purposes, they are split into two parts:
* AbilityInfo, the class providing all the necessary info about ability type, descriptive info, and activation methods.
* AbilityInstance, the class providing instance-specific of the ability progressing in the world.

Through this tutorial, we'll be making a Fireblast ability, and our parts will be Fireblast and FireblastInstance.

We'll start with Fireblast, the class extending AbilityInfo. First, we'll need to implement a default constructor (one without any parameters). In this constructor, we'll call the super constructor which is expecting our ability name, description, author, version, and ElementRelation. An element relation just describes what elements the ability is related to. For our ability, the constructor would look like this:
```java
public Fireblast() {
    super("Fireblast", "A simple firebending technique for throwing fireballs at your enemies.", "Simplicitee", "1.0", ElementRelation.single(Element.FIRE));
}
```

The AbilityInfo class should implement at least one of the following interfaces:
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
# Chapter 2 - Ability Instances


# Chapter 3 - Locations & Effects

# Chapter 4 - Vectors & Locomotion

# Chapter 5 - Hitting Blocks & Entities

# Chapter 6 - Configuration