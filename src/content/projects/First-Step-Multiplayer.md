---
title: 'Multiplayer'
description: 'My first steps into multiplayer in pure C++'
pubDate: 'Jan 30 2025'
heroImage: '../../assets/First-Step-Multiplayer/logo.png'
---

# My First Steps into Multiplayer

For this *college C++ project*, done **in pairs**, we learned how to implement the building blocks of a networked game that uses the **UDP protocol** to communicate. For this, I used the *[WINAPI](https://learn.microsoft.com/fr-fr/windows/win32/api/winsock2/)*, which provides sockets and basic functions to send UDP requests.

## What is UDP ?

![TCP-UDP](../../assets/First-Step-Multiplayer/TCP-UDP.jpg)

As you can see in the *diagram*, UDP, unlike TCP, is straightforward. You **send a request** and the **recipient sends back** everything you need, **BUT** the data can *arrive unordered or even with missing parts*. On the other hand, UDP is **way faster than TCP**, which has to wait for synchronization.

## My Project

In our project, we were able to **connect 2 players**: they **see each other** and can keep track of each other on a **mini-map** in the top left corner.

![View1](../../assets/First-Step-Multiplayer/View1.png)

## How we achieved this

The architecture we used to manage packets transiting between the server and the client is as follows. 

*First, who updates the final data?*
It is the **server that receives inputs** from clients and **updates** the corresponding positions. The **client then receives the updated** data and **displays** it on screen.

*How do we create a packet system that is simple to update and easy to understand?*
We used **NAME - FUNCTION** pairs to **bind** each packet type to the function that handles it. This way, you initialize the bindings once at startup and never think about them again. It also groups everything in one place.

![Packet Binding (Server)](../../assets/First-Step-Multiplayer/Package_Binding_Server.png)

Here you can clearly read that when you receive a ```CONNECT``` packet, you have to register the sender. Behind the scenes, you just have to edit the corresponding function ```Net_RegisterOnConnect``` to change the behavior of that event. 

![Packet Binding (Client)](../../assets/First-Step-Multiplayer/Package_Binding_Client.png)

These are the corresponding lines for the client.