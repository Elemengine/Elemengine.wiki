# Prerequisites
There are a few strict prerequisites you must have before diving into ability development:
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
protected Fireblast() {
    super("Fireblast", "A simple firebending technique for throwing fireballs at your enemies.", "Simplicitee", "1.0", ElementRelation.single(Element.FIRE));
}
```

Our AbilityInfo class should implement at least one of the following interfaces:
* Bindable: triggers from normal actions (left click, sneak, etc) while on the hotbar slot it is bound to
* Combo: triggers from a sequence of specific actions done on specific bound abilities
* Passive: triggers automatically when the player joins

For our purposes, Fireblast will only be Bindable, so we'll implement the two methods Bindable needs, `createBindInstance(AbilityUser, Trigger, Event)` and `getBindUsage()`. The former method handles how to activate the ability when a trigger happens on the slot its bound to, while the latter gives a more detailed description of how to use the ability.

The `createBindInstance` method is a good place to check for start conditions like if the user has the ability on cooldown and if the trigger is one your ability should activate from. We want Fireblast to activate when the user left clicks while the ability is off cooldown, so we'll add that check in and detail it in our `getBindUsage` method:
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

For now we'll just put a message in the `onStart` method and add a cooldown for the ability, but still have it return false, and leave the other methods as their defaults:
```java
@Override
protected boolean onStart() {
    user.sendMessage("You activated Fireblast");
    user.addCooldown(this.getProvider(), 1000);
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
To make anything appear in the world, we need to work with locations. Almost all abilities are going to originate from the user, so we can use `AbilityUser#getLocation` or `AbilityUser#getEyeLocation` to get a location for our ability to start at. Now that we have a location, we'll want to play visual effects at/around the location to show our ability in the world. The most basic way to show an ability would be through particles, which is what we'll use in this tutorial. In order to spawn particles, we need a World object, and lucky for us our AbilityInstance has one (called `world`). Thus, in our `onUpdate` function, we can use the world to spawn particles at our ability's location. Here's what that would look like:
```java
//above the constructor
private Location loc;

//below the constructor
@Override
protected boolean onStart() {
    user.sendMessage("You activated Fireblast");
    user.addCooldown(this.getProvider(), 1000);
    loc = user.getEyeLocation();
    return true;
}

@Override
protected boolean onUpdate(double timeDelta) {
    world.spawnParticle(Particle.FLAME, loc, 3, 0.2f, 0.2f, 0.2f);
    return true;
}
```
Now if we built our ability and added it to our server, we would be able to see particles where our eyes were at whenever we click. Since our `onUpdate` only ever returns `true`, the ability will keep updating until the server reloads/restarts, and it will happen every time we click. We could also use our location to make other effects in the world, like spawning entities, manipulating blocks, or playing sounds. If we want our Fireblast to make noise while it updates, we could use a method like this in our `onUpdate` method:
```java
world.playSound(loc, Sound.BLOCK_FIRE_AMBIENT, SoundCategory.PLAYERS, 1.0f, 1.3f);
```
More complex uses of sounds, particles, and other worldly effects are left for later tutorials or as an exercise for the developer reading this.
# Vectors & Locomotion
Vectors are a heavily important concept for almost every ability, and I would highly recommend diving further into them to anyone who doesn't understand or has some confusion with them.

At their core, vectors are just arrows. They point in a direction and have a specific length, and this makes them very useful in moving abilities. Typically, we'll want to move our ability in some way that is related to the user, and the most basic way is to use the direction the user is facing as our direction of travel. 

We can use `AbilityUser#getDirection` (or `Location#getDirection` if you already got the user's location) to get what direction the user is facing. This will give us a unit vector (a vector with length of 1) describing that direction, which we can then add to our location variable in `onUpdate`. So now our `onStart` would look like this:
```java
//above the constructor
private Vector dir;

//below the constructor
@Override
protected boolean onStart() {
    user.sendMessage("You activated Fireblast");
    user.addCooldown(this.getProvider(), 1000);
    loc = user.getEyeLocation();
    dir = user.getDirection();
    return true;
}
```

If we just did `loc.add(dir)`, this would move our location one block each game tick, meaning it would move 20 blocks in one second. Luckily, our `onUpdate` method has the `timeDelta` parameter, which gives us the elapsed time (in seconds) since `onUpdate` was last called (this is generally 0.05, the same as one tick). We can multiply `timeDelta` by some speed to ensure our ability always moves at a consistent pace. Note that our speeds will be in `blocks/second` with this format.

Now, since we want to use our `dir` vector as a direction of travel, we don't want to be modifying it and making it longer as this will screw up our previous speed calculations. So instead of adding the vector directly to our location, we can get the components, multiply those by our distance traveled (our speed times the `timeDelta`), and add them to the location in that form. So our `onUpdate` method now looks like this:
```java
@Override
protected boolean onUpdate(double timeDelta) {
    //play our worldly effects first
    world.spawnParticle(Particle.FLAME, loc, 3, 0.2f, 0.2f, 0.2f);
    world.playSound(loc, Sound.BLOCK_FIRE_AMBIENT, SoundCategory.PLAYERS, 1.0f, 1.3f);
    
    //calculate the distance we are traveling in this update at 30 blocks/second
    double travel = 30.0 * timeDelta;
    
    //calculate each component of the direction at the above travel distance
    double dx = dir.getX() * travel;
    double dy = dir.getY() * travel;
    double dz = dir.getZ() * travel;
    
    //add the components to our location to move it along the direction at our desired speed.
    //doing it in this way allows us to move the location without modifying our direction
    loc.add(dx, dy, dz);
    
    return true;
}
```
If we were to build and upload our ability to the server now, it would move forwards at a speed of 30 blocks/second from the direction the user was facing when they clicked. It will continue in that direction indefinitely, until the server restarts/reloads, which isn't ideal if our ability ends up loading many chunks. In this case, we will want to put a cap on how far the ability can travel, what we'll call a max range, and stop our ability if the distance it has traveled exceeds that max range. We can do this by storing a range variable and incrementing it by the distance traveled in `onUpdate`, and checking against our max range in place of our `return true;`.
```java
//above the constructor
private double traveled = 0; //our ability starts out having not moved, so zero range traveled.

//below the constructor
@Override
protected boolean onUpdate(double timeDelta) {
    //play our worldly effects first
    world.spawnParticle(Particle.FLAME, loc, 3, 0.2f, 0.2f, 0.2f);
    world.playSound(loc, Sound.BLOCK_FIRE_AMBIENT, SoundCategory.PLAYERS, 1.0f, 1.3f);
    
    //calculate the distance we are traveling in this update at 30 blocks/second
    double travel = 30.0 * timeDelta;
    
    //calculate each component of the direction at the above travel distance
    double dx = dir.getX() * travel;
    double dy = dir.getY() * travel;
    double dz = dir.getZ() * travel;
    
    //add the components to our location to move it along the direction at our desired speed.
    //doing it in this way allows us to move the location without modifying our direction
    loc.add(dx, dy, dz);
    
    //increment our range by how much the ability traveled in this call
    traveled += travel;
    
    //only return true if our traveled distance is within the max range, 15 blocks in our case
    return traveled <= 15.0;
}
```
So, our ability will now only travel for 15 blocks before it stops updating. Now we've made an ability that moves through the world with visual/auditory effects, next we'll look at how to interact with blocks and entities that already exist in the world.
# Hitting Blocks & Entities
There are multiple ways our ability could interact with the world around it, but this tutorial will focus on using ray tracing to detect entities and blocks in the direction the ability is traveling.

A ray trace can be sent through the world using the `World#rayTrace` method like such:
```java
world.rayTrace(loc, dir, travel, FluidCollisionMode.ALWAYS, true, 0.4f, e -> !e.getUniqueId().equals(user.getUniqueID()));
```
The first three parameters are the starting location, tracing direction, and how far for the ray to check. The fourth parameter, `FluidCollisionMode.ALWAYS` tells the ray trace to collide with fluids always (other options are NEVER and SOURCE_ONLY). The fifth parameter is a boolean for whether to ignore passables (true) or not (false), and the sixth parameter is the width or size of the ray (only for hitting entities). The final parameter, `e -> !e.getUniqueId().equals(user.getUniqueID())`, is a predicate for filtering entities it can hit - in our case, any entity that isn't the user.

This method will return a `RayTraceResult`, which can be null if the ray didn't hit anything. So we'll need to store the result and check if anything was hit. Additionally we need to check if the ray hit an entity or block, we can also do this by checking each of those for null. While we're at it, we can also add effects for when an entity or block is hit. When hitting an entity, we'll want to deal damage if it is a living entity, and we'll spawn some smoke particles to show the hit. When hitting a block, we'll just spawn an explosion particle. Putting that all together:
```java
RayTraceResult ray = world.rayTrace(loc, dir, travel, FluidCollisionMode.ALWAYS, true, 0.4f, e -> !e.getUniqueId().equals(user.getUniqueID()));
if (ray != null) {
    if (ray.getHitEntity() instanceof LivingEntity lent) {
        Entities.damage(lent, 2.0, this, false);
        world.spawnParticle(Particle.SMOKE, loc, 8, 0.3f, 0.3f, 0.3f);
    } else if (ray.getHitBlock() != null) {
        world.spawnParticle(Particle.EXPLOSION, loc, 1);
    }
}
```
The damage line, `Entities.damage(lent, 2.0, this, false)` is a utility method provided by Elemengine to make damaging entities easier. Looking into this method more is left as an exercise for the reader.

Now we can put this code into the context of the ability updating, where we mostly just place it into the code before our ability moves forward. One small addition is adding a `return false;` at the bottom of the `ray != null` code block, so that our ability stops updating if it has hit something. Our `onUpdate` now looks like:
```java
@Override
protected boolean onUpdate(double timeDelta) {
    //play our worldly effects first
    world.spawnParticle(Particle.FLAME, loc, 3, 0.2f, 0.2f, 0.2f);
    world.playSound(loc, Sound.BLOCK_FIRE_AMBIENT, SoundCategory.PLAYERS, 1.0f, 1.3f);
    
    //calculate the distance we are traveling in this update at 30 blocks/second
    double travel = 30.0 * timeDelta;
    
    //check if our ability will hit anything when it moves forward
    RayTraceResult ray = world.rayTrace(loc, dir, travel, FluidCollisionMode.ALWAYS, true, 0.4f, e -> !e.getUniqueId().equals(user.getUniqueID()));
    if (ray != null) {
        if (ray.getHitEntity() instanceof LivingEntity lent) {
            Entities.damage(lent, 2.0, this, false);
            world.spawnParticle(Particle.SMOKE, loc, 8, 0.3f, 0.3f, 0.3f);
        } else if (ray.getHitBlock() != null) {
            world.spawnParticle(Particle.EXPLOSION, loc, 1);
        }
        
        return false;
    }
    
    //calculate each component of the direction at the above travel distance
    double dx = dir.getX() * travel;
    double dy = dir.getY() * travel;
    double dz = dir.getZ() * travel;
    
    //add the components to our location to move it along the direction at our desired speed
    //doing it in this way allows us to move the location without modifying our direction
    loc.add(dx, dy, dz);
    
    //increment our range by how much the ability traveled in this call
    traveled += travel;
    
    //only return true if our traveled distance is within the max range, 15 blocks in our case
    return traveled <= 15.0;
}
```
Now we have a working ability that moves through the world, interacts with blocks and entities, stops when out of range, and plays various effects.
# Configuration & Attributes
Now that we have our ability working as intended, we can work on adding configuration and compatibility with the attribute system.

Configuration in Elemengine is incredibly easy for abilities. The AbilityInfo class you make (Fireblast in our case) is a configurable object, meaning that any fields marked with the `@Configure` annotation will be configurable. For our Fireblast ability, we'll make the damage, range, speed, and cooldown configurable, so we'll add those fields into the Fireblast class with the annotation:
```java
@Configure double damage = 2.0;
@Configure double speed = 30.0;
@Configure double range = 15.0;
@Configure long cooldown = 2000;
```
You should notice that all of these are assigned values, and this is very important. When the configuration for your ability is being made, it will use the value assigned as a default for the config. They also do not have a visibility keyword (private or public) so that we can access the fields from our instance class.

Now that we have the configuration setup, we will also make the variables in our instance class. In our instance class, we will instead make fields with the `@Attribute` annotation. This annotation will allow systems to interact with and modify the values of our ability without needing to actually know anything about our ability. The `@Attribute` annotation takes a String as its value, which acts as an identifier for the attribute. We'll make all the same fields:
```java
@Attribute(DAMAGE) double damage;
@Attribute(SPEED) double speed;
@Attribute(RANGE) double range;
@Attribute(COOLDOWN) long cooldown;
```
AbilityInstances have common attribute names that can be used for consistency and ease of use. A full list can be found in the AbilityInstance class.

You may have noticed that these fields are not given values. We want to assign them in the constructor, copying over the fields from our AbilityInfo class. This makes our constructor look like:
```java
public FireblastInstance(Fireblast provider, AbilityUser user) {
    super(provider, user);
    this.damage = provider.damage;
    this.speed = provider.speed;
    this.range = provider.range;
    this.cooldown = provider.cooldown;
}
```
This makes our attribute values the same as our configured values! The final step is going through the class and replacing the hardcoded values with our fields. And thus, we have fully made a basic Fireblast ability! The final code for both classes is shown below. Readers are now encouraged to try out any ideas they may have come up with while following this tutorial, trying out more complex visuals, or attempting new types of abilities.

#### Fireblast.java
```java
public class Fireblast extends AbilityInfo implements Bindable {

    @Configure double damage = 2.0;
    @Configure double speed = 30.0;
    @Configure double range = 15.0;
    @Configure long cooldown = 2000;
    
    protected Fireblast() {
        super("Fireblast", "A simple firebending technique for throwing fireballs at your enemies.", "Simplicitee", "1.0", ElementRelation.single(Element.FIRE));
    }

    @Override
    public AbilityInstance<?> createBindInstance(AbilityUser user, Trigger trigger, Event event) {
        if (!user.hasCooldown(this) && trigger == Trigger.LEFT_CLICK) {
            return new FireblastInstance(this, user);
        }

        return null;
    }

    @Override
    public String getBindUsage() {
        return "Left click to throw a fireball where you're looking.";
    }

}
```

#### FireblastInstance.java
```java
public class FireblastInstance extends AbilityInstance<Fireblast> {
    
    @Attribute(DAMAGE) double damage;
    @Attribute(SPEED) double speed;
    @Attribute(RANGE) double range;
    @Attribute(COOLDOWN) long cooldown;
    
    private Location loc;
    private Vector dir;
    private double traveled = 0;

    public FireblastInstance(Fireblast provider, AbilityUser user) {
        super(provider, user);
        this.damage = provider.damage;
        this.speed = provider.speed;
        this.range = provider.range;
        this.cooldown = provider.cooldown;
    }

    @Override
    protected boolean onStart() {
        user.sendMessage("You activated Fireblast");
        user.addCooldown(provider, 1000);
        loc = user.getEyeLocation();
        dir = user.getDirection();
        return true;
    }
    
    @Override
    protected boolean onUpdate(double timeDelta) {
        //play our worldly effects first
        world.spawnParticle(Particle.FLAME, loc, 3, 0.2f, 0.2f, 0.2f);
        world.playSound(loc, Sound.BLOCK_FIRE_AMBIENT, SoundCategory.PLAYERS, 1.0f, 1.3f);
        
        //calculate the distance we are traveling in this update at 30 blocks/second
        double travel = 30.0 * timeDelta;
        
        //check if our ability will hit anything when it moves forward
        RayTraceResult ray = world.rayTrace(loc, dir, travel, FluidCollisionMode.ALWAYS, true, 0.4f, e -> !e.getUniqueId().equals(user.getUniqueID()));
        if (ray != null) {
            if (ray.getHitEntity() instanceof LivingEntity lent) {
                Entities.damage(lent, 2.0, this, false);
                world.spawnParticle(Particle.SMOKE, loc, 8, 0.3f, 0.3f, 0.3f);
            } else if (ray.getHitBlock() != null) {
                world.spawnParticle(Particle.EXPLOSION, loc, 1);
            }
            
            return false;
        }
        
        //calculate each component of the direction at the above travel distance
        double dx = dir.getX() * travel;
        double dy = dir.getY() * travel;
        double dz = dir.getZ() * travel;
        
        //add the components to our location to move it along the direction at our desired speed
        //doing it in this way allows us to move the location without modifying our direction
        loc.add(dx, dy, dz);
        
        //increment our range by how much the ability traveled in this call
        traveled += travel;
        
        //only return true if our traveled distance is within the max range, 15 blocks in our case
        return traveled <= 15.0;
    }
    
    @Override
    protected void onStop() {}

}
```