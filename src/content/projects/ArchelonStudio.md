---

title: 'Archelon Studio – Game Design Tools'
description: 'Game Design tools developed during my internship at Archelon Studio'
pubDate: 'Sep 23 2026'
heroImage: '../../assets/Archelon-Studio/hero.png'
--------------------------------------------------

# Archelon Studio – Game Design Tools

## Introduction

From **June to August 2026**, I had the opportunity to complete an internship at **Archelon Studio**, where I worked on a **narrative-driven game** featuring an advanced fishing system.

During this internship, my main task was to develop several **Game Design tools** that would make it easier for the team to create, test, and iterate on different aspects of the game.

I developed **three main tools**:

* A **Quest Editor** for creating quests and customizing their objectives
* A **Fishing Board Editor** for designing the different fishing attempts
* A **Fish AI Editor** for designing and tuning the behavior of fish

These tools were designed to make complex systems easier to manipulate for Game Designers, without requiring them to directly modify the underlying code.

---

## The Project

The game is a **narrative-focused experience** that includes a relatively advanced fishing system.

Fishing is not simply a matter of casting a line and waiting for a fish to bite. The player interacts with a system involving different stages and behaviors, which required a significant amount of game design work.

One of the main challenges was therefore to provide the Game Designers with tools that allowed them to **configure and iterate on these systems quickly**.

> ###### Fishing Gameplay
> ![Fishing Gameplay](../../assets/ArchelonStudio/Fishing.png)

---

## Quest Editor

The first tool I developed was a **Quest Editor**.

Its purpose is to allow Game Designers to create and modify quests directly through an editor rather than having to manually configure them in code.

A quest can be composed of different **objectives**, with the tool allowing the designer to customize the objectives according to the needs of the quest.

This makes it possible to quickly create new quests and modify existing ones while keeping the implementation separate from the actual game logic.

> ###### Quest Tool
> ![Quest Tool](../../assets/ArchelonStudio/Quest.png)

### Why it was useful

Having a dedicated editor made quest iteration significantly easier.

Instead of requiring a programmer for every modification, a Game Designer can directly:

* Create a new quest
* Add or remove objectives
* Configure objective parameters
* Modify existing quests
* Iterate quickly during development

The tool therefore acts as a bridge between the **technical implementation** and the **Game Design workflow**.

---

## Fishing Board Editor

The second tool was created specifically for the fishing system.

I developed a **Fishing Board Editor** used to create the different boards representing a **fishing attempt**.

The board defines the structure of a fishing sequence and allows the Game Designer to configure what happens during the player's attempt.

> ###### Board Tool
> ![Board Tool](../../assets/ArchelonStudio/Board.png)

The goal was to make these fishing sequences **data-driven**, allowing designers to experiment with different configurations without having to modify the underlying implementation.

This was particularly useful because the fishing system was one of the more complex gameplay systems in the project.

---

## Fish AI Editor

The third tool was dedicated to the **AI of the fish**.

Fish behavior plays an important role in the fishing experience, so being able to easily configure their behavior was essential for balancing and iteration.

The editor allows the Game Designer to define and modify different aspects of the fish AI without directly interacting with the AI implementation.

> ###### Fish AI Tool
> ![Fish AI Tool](../../assets/ArchelonStudio/FishAi.png)

This approach makes it possible to create different fish behaviors while keeping the underlying AI system reusable.

For example, instead of implementing a completely new AI for every fish, designers can configure different behaviors using the same underlying system.

---

## Improving the Fishing System

During my internship, I also worked directly on **improving the fishing system itself**.

The tools were not developed independently from the gameplay. They were created alongside the system they were intended to control.

This meant that I had to understand how the fishing gameplay worked from both perspectives:

* The **technical side**, which handles the implementation
* The **Game Design side**, which determines how the system should behave

Working on both sides allowed me to identify where the existing workflow could be improved and create tools that better matched the actual needs of the project.

> ###### Fishing Before/After
> ![Fishing Before/After](../../assets/ArchelonStudio/FishingBeforeAfter.png)

---

## Working With Designers

One of the most interesting aspects of this internship was designing tools around the needs of **Game Designers**.

A technically functional tool is not necessarily a good Game Design tool. It also needs to be understandable, quick to use, and flexible enough to support iteration.

This required me to think about:

* How the information should be presented
* Which parameters should be exposed
* Which values should be configurable
* How to make complex systems easier to understand
* How to avoid unnecessary technical complexity for the user

The tools therefore became an important part of the development workflow rather than simply being technical utilities.

---

## Conclusion

My internship at **Archelon Studio** gave me the opportunity to work on a real game production and, more specifically, on the tools used by Game Designers to build and iterate on gameplay.

During these three months, I developed:

* A **Quest Editor**
* A **Fishing Board Editor**
* A **Fish AI Editor**
* Improvements to the existing **fishing system**

This experience allowed me to work at the intersection of **programming and Game Design**, while learning how development tools can significantly improve iteration speed and workflow.

More importantly, it taught me to design technical systems not only around what is possible to implement, but also around **how they will actually be used by other members of a development team**.
