---
title: 'State Machine'
description: 'First application of a state machine'
pubDate: 'Mar 22 2025'
heroImage: '../../assets/State-Machine/logo.png'
---

# My First Application of a State Machine in an Arcade Game

In this **college C++ project**, we were asked to use a **state machine** in any game we could think of, in **teams of 3**, within **2 weeks**. We decided to take inspiration from *Dead Ops Arcade*, a top-down game where you shoot waves of enemies. We applied the state machine to the weapon (*Reload / Shoot / Idle*) and to the enemies (*Run / Attack / Idle*).

## Visuals 

![Gameplay](../../assets/State-Machine/Gameplay.png)

## What is a state machine?

A **state machine is a tool** often used to represent something that can be in one of several states, but only one at a time. For example, with the weapon: if you are reloading, you can't be shooting, so a state machine makes sense. In a C++ project, it is **separated into 4-5 classes**. First, **Action**, which represents some code to run while in a state. Next, **Condition**, which represents a test performed to try to change state. Then there is **Transition**, which stores multiple Conditions and the index of the behavior to go to if none of its tests fail. Finally, there is **Behaviour**, which stores Transitions and Actions, so that when you update a Behaviour, it either runs its Actions or transitions to another behavior. And of course, there is a "**State Machine**" class that wraps all the Behaviours. 

In summary: 
- State Machine
  - Behaviour(s)
    - Transition(s)
      - Condition(s) => Tests to switch between behaviors
    - Action(s) => Code performed
  
## Other interesting things (Wave Function Collapse)

In this project, I implemented **an algorithm** that I particularly like: **Wave Function Collapse**. It takes as **input** a **set of tiles** and **rules** to connect them, and **outputs** a **grid** with a **random placement** of the tiles that follows the rules. The principle is extremely simple but also very effective: at every step of the algorithm, each cell in the grid contains the tiles that can be placed there while respecting all the rules. 

The algorithm says: 
 - take the cell with the least entropy (*here, entropy is the number of possibilities*)
 - choose one of its possibilities at random
 - repeat

![Wave Function Collapse](../../assets/State-Machine/Wave-Function-Collapse.jpg)

It is most commonly used to **generate maps** procedurally. First, you can replace the yes / no rules with weights meaning "*it is likely that these two are next to each other*", where 0 means impossible and any positive float is a scalar for how likely it is; when you pick a tile at random, you simply take each weight into account. With this, you can generate coherent tilemaps. Moreover, when you generate a closed grid, it doesn't matter if you fix the outer border, so you can expand an already generated area by running the algorithm on another area, given its connections with the already generated one. Finally, for more complex behavior, you can check not only the 4 neighbors but 8, or even at a distance of 2, resulting in more complex rule sets. You can even use a hexagonal grid or a 3^rd^ dimension, it doesn't matter!
