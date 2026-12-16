---
title: 'TMM_Library'
description: 'My own C++ library that I can use in other projects (Windows only)'
pubDate: 'Nov 01 2025'
heroImage: '../../assets/TMM_Library/logo.png'
---

# TMM_Library

## Introduction

In this project, the objective was to create a **library** that I can use as a base to **refer** to when I need something in a new **C++ project** [^1]. As a central point, it helps me save time while allowing me to discover ways of doing various things.

## Table of Contents

1. TMM_Debugger
2. TMM_Container
3. TMM_Functional
4. TMM_Threading
5. TMM_Maths
6. TMM_Files
7. TMM_AI
8. TMM_UI

### TMM_Debugger

The first thing I thought about when starting this project is that I needed a **strong** and **reliable** system for **debugging** information from any project to any destination. So I made this simple-to-use **TMM_Debugger**, which works like **std::cout** but can also output to a *log file* or to the *Windows debugger*. 

### TMM_Container

The second most used things in any project are **containers**, also known as **data structures**. Here I made various containers, each with **their own pros and cons**. They will help me **optimize** their use in bigger projects.

### TMM_Functional 

This third one is inspired by the Standard Library and is a pair of classes that respectively represent a **function** and a **method**. They are really **user-friendly** and can be extremely useful when needed.

### TMM_Threading 

This collection follows a lecture on **multithreading** and is a wrapper around the **thread** functions of the WINAPI, with some additional classes to use **parallelism** on any resource.

### TMM_Maths
This collection contains the building blocks for linear algebra, such as 2, 3 and 4-dimensional vectors. I intend to add matrices. I also implemented a simple architecture to use SIMD with the vectors, which greatly improves performance in release builds, notably for matrix multiplication.

### TMM_Files
This collection is my implementation of file manipulation. It allows simple and clear read/write instructions for any type of file.

### TMM_AI
This collection contains automated responses and behaviors. For now, I have only implemented a State Machine, but I plan on creating my own generative AI and diving deep into how it works.

### TMM_UI
This collection is a fast, easy and reliable UI library. I intend to implement it with different graphics libraries. For now, I have only used SFML. It is meant to be used in other projects where you don't want to think about implementing a graphical interface.

[^1]: For every C++ project, I use CMake and Visual Studio.