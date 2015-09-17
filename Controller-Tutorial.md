# Example Controller
This mini-guide will outline the creation of an example controller, step by step.

## Controller Class and Definition
First, create your controller class. This class will be instantiated once by the CodeFray Engine. Your controller's `onRound(Golem g)` method will be invoked once per golem, per round.

For instance, imagine that there were 5 golems on your team. Every round, the golems are updated randomly. The calls to your `onRound` method might look like the following, if you made your onRound print the id of the `Golem` parameter:
```
Round 1:
  onRound called, with golem{id=0}
  onRound called, with golem{id=4}
  onRound called, with golem{id=2}
  onRound called, with golem{id=3}
  onRound called, with golem{id=1}
Round 2:
  onRound called, with golem{id=2}
  onRound called, with golem{id=3}
  onRound called, with golem{id=0}
  onRound called, with golem{id=1}
  onRound called, with golem{id=4}
```
The same golem will not be passed to `onRound` more or less than once per round. It is your responsibility to keep track of the current round, as there is no indication of when rounds start or end.

Let's start the controller! Create the class for your controller. It should be in a package that describes the controller. You should use a reverse domain. For example, if your code is hosted on BitBucket, your username is bungaloboi, and your controller is called WackyCheeseController, you would place your controller class (WackyCheeseController.class) within the package `com.bitbucket.bungaloboi.wackycheese`. Consequently, the `id` for your controller, which will be addressed later, should be a variation of that package. In this example, the `id` should be `com.bitbucket.bungaloboi.WackyCheese`. Its not very different, and it doesn't have to be.

Create the class, and make sure it implements `GolemController`:
```java
package com.bitbucket.lrg10002.mycontroller;

//imports assumed

public class MyController implements GolemController {

	public void onRound(Golem g) {

	}

}
```

Next, you _must_ add the `ControllerDef` annotation to your class. Annotations are placed before a method, class, or state variable declaration, and are _not_ terminated by a semicolon. They are preceded by `@`. Replace the strings in the definition with ones that supply your information. For a detailed chart, [look here](https://github.com/lg198/CodeFrayAPI/wiki/Create-A-Controller#create-the-controller).

```java
package com.bitbucket.lrg10002.mycontroller;

@ControllerDef(
        id = "com.bitbucket.lrg10002.MyController",
        name = "My First Controller",
        version = "1.0",
        devId = "layneg")
public class MyController implements GolemController {

	public void onRound(Golem g) {

	}

}
```

To find your devId, check Slack :+1:.

## Initialize that Sucker!
There's some stuff you might want to do before you instruct your golems to do anything. For instance, maybe you would want to know which team you are on... and it might be handy to store the opposing team too!

If CodeFray was a board game, these are things that you, the player, would know prior to starting. However, in CodeFray, there is no way to run code before the game starts. However, you can run code before you do anything with your first golem of the game. Its a no-brainer:

```java
//all examples are assumed to be placed directly within the controller class body, unless otherwise noted

	public boolean initialized = false;

	public void onRound(Golem g) {
		if (!initialized) {
			//let's do stuff!
			initialized = true;
		}
	}
```

This is a really simple concept: the first time `onRound` is invoked, `initialized` will be false. We then do whatever we need before we make any moves, then set `initialized` to true so that we will never execute the code within the if statement again.

What will we do during initialization? Well, it helps to have two variables of type `Team`, one for your team and the other for the team of the opponent. That way, you know who's blue and who's red without having to deduce it every time you need the information.

```java
        public boolean initialized = false;

	public Team thisTeam, otherTeam;

	public void onRound(Golem g) {
		if (!initialized) {
			
			thisTeam = g.getTeam();
			otherTeam = myTeam == Team.RED ? Team.BLUE : Team.RED;

			initialized = true;
		}
	}
```

We assign `myTeam` to the team of the first golem that is passed through the `onRound` method (we know its the first because this is the first time the method is being invoked). It is obviously your team. Next, we use a fancy bit of logic to assign the opposite team to `otherTeam`. Since there are only two teams, if your team is red, then the other team must be blue. Similarly, if your team is not red, it must be blue, and thus the other team must be red. That line is equivalent to the following:

```java
if (myTeam == Team.RED)
    otherTeam = Team.BLUE;
else
    otherTeam = Team.RED;
```

## Who's Who?
Now that we are initialized, we need to control our golems. How will we do that, however, if we have no way of keeping track of what each golem is supposed to be doing? We need to check what kind of golem is being passed, and then act upon it.

You must have a strategy to begin programming the golems. Let's assume a simple strategy: 
  - If the golem is a runner, it should be going straight for the other flag. Once it reaches the flag, it should hightail it back to the win location
  - If the golem is an assault golem, it should wander randomly, searching for the other team's golems
  - If the golem is a defender, it should position itself near the flag and attempt to shoot any golems that approach

Obviously, this strategy can be expanded on greatly. For one, the amount of damage dealt on a golem depends on the distance between the shooter and the victim. Also, this leaves a lot of improvement as far as navigating the game board and detecting walls. However, it is a simple example that can be reflected in one class.

To start, let's check if the golem is a runner. If it is, let's attempt to move the golem closer to the opposing team's flag:

```java

```
