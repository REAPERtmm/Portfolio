---
title: 'Python-Games'
description: 'Multiple games made with Python'
pubDate: 'Dec 3 2023'
heroImage: '../../assets/Python-Games/Logo.webp'
---

# Python-Games

## Introduction

As I write this, it has been 2 years since the last push of this **project**, so I don't remember every detail. The context is a project during *my first year of study*. In this project we were supposed to learn **Python**, but as I had already been coding in Python for 2 years at that time, I started creating mini-games as fast as I could. The duration of the project was **2 weeks** and I managed to create **5 mini-projects**: 

- More or Less
- Rock-Paper-Scissors
- Tic-Tac-Toe
- Wordle
- Simulation of the stock market

---

## Project 1: More or Less

This first project is a simple **game** that follows a few rules: 

- Choose a **minimum** and a **maximum** for a *random* number to be generated.
- Set a **number of tries**.
- **Try to guess** the number and the game will tell you if the objective is **more or less**.

If you guess the correct number in fewer than the chosen number of tries, you win!

Before looking at what the game looks like, it is **important** to note that any **invalid input** will be **ignored** and will result in **retrying** to ask the same input. **Valid input** contains only **0123456789**.

>![Invalid Argument](../../assets/Python-Games/Game1-Invalid-Argument.png)

In my **Editor**[^0], a game will look like this:

First, I take **two inputs** for the **minimum** and the **maximum** between which a random number will be generated.

>![Part 1](../../assets/Python-Games/Game1-Screen1.png)

Next, you will be **asked** for a **number** of tries: the *higher*, the *easier*. Here I chose to find a number between 0 and 100 in 10 tries. I started by guessing 50 (choosing the median is a good start to eliminate half of the possibilities). Now I know that the answer is **between 50 and 100**.  

>![Part 2](../../assets/Python-Games/Game1-Screen2.png)

Later, the game told me that the answer was **less** than my guess, so the answer is between 75 and 87.  

>![Part 3](../../assets/Python-Games/Game1-Screen3.png)

Finally, I tried different numbers until I guessed the **correct answer**, here it was 86 !

>![Part 4](../../assets/Python-Games/Game1-Screen4.png)

Alternatively, if I had **failed** to find the correct number in 10 tries, this is what I would have gotten.

>![Part 5](../../assets/Python-Games/Game1-Screen5.png)

## Project 2: Rock-Paper-Scissors

Next is a pretty **common game** that everyone played as a child, **Rock-Paper-Scissors** !

>![Rock-Paper-Scissors](../../assets/Python-Games/Game2-Screen1.png)

The **computer** chooses at **random**, so this is a basic project that can be **enhanced**.

## Project 3: Tic-Tac-Toe

Everybody knows **Tic-Tac-Toe**, this is a training project that allow you to play tic-tac-toe **with someone**, or **against the computer**. If you play against the computer and it can **win** in 1 move, it will do it; on the contrary, if it is about to **lose** in 1 move, it will try to prevent that.

>![Tic-Tac-Toe](../../assets/Python-Games/Game3-Screen1.png)

## Project 4: Wordle 

This project is **more advanced** than the other 4. Here I made a real **Wordle** clone with **5 letters**. I gathered a big list of legal 5-letter words (*in French*) and built an **interface** to play the game.

>![Wordle](../../assets/Python-Games/Game4-Screen1.png)

There are 3 main components. First, the *'Lancer'* **button** to start a normal game. 

>![Wordle](../../assets/Python-Games/Game4-Screen2.png)

You arrive in this **window**, which allows **typing** 5 letters, **removing** them, **rewriting** them, and pressing Enter to **check** the word (if the input is illegal, nothing will happen). Then, **red** letters are *not in the word*, **yellow** ones are *misplaced* and **green** ones are *correct and well placed*. You have up to **7 tries**. 

You may also have noticed the *'AI'* **button**: it can be used to **automatically** find the *best word* at any moment. This is an **algorithm** that **I developed** and that gets pretty good results. This is where the *'AUTO'* **button** comes in handy: it is used to *simulate hundreds of games* to see how well my AI performs.

>![Wordle](../../assets/Python-Games/Game4-Screen3.png)

In **462** games, it lost only **13** times, which represents **2.81%** of the games! Additionally, you can see a beautiful **Gaussian distribution** of the number of tries, centered around 4 to 5 tries.

## Project 5: Simulation of the stock market

This is a little project with an **interface** that I made *quickly*; we used it to **bet on a curve**. In reality, the curves are **completely random**: they simply choose between -1 and +1 at each frame and add it to their current height, which creates this **nice effect**.

![Project5: stock market](../../assets/Python-Games/Game5-Screen1.png)

Here it was *Tiago*, with the *green curve*, who was leading. There is also a **timer** that closes the simulation when it ends and *tells us who came first*. It is a **fun** way to pick someone at random, and it creates some **suspense**.

---

## Conclusion

These **5 projects** were a *base* from which I have only *grown* in **methodology** and **quality**. They are *not perfect* at all, but they are where I **come from**, and they remind me how much I have **evolved**.

[^0]: I use PyCharm as my main editor for all my Python projects.