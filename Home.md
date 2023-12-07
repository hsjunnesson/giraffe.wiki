# Overview

Welcome to the wiki page for this benchmark test, designed to evaluate and compare the performance of various scripting languages in a simulated game environment. This project is not a conventional video game but mirrors its fundamental structure, complete with an update loop, game logic, and rendering processes.

# The Simulation

At the heart of this experiment is a 2D top-down simulation that features the savannah - an ecosystem comprising multiple giraffes, a lion, obstacles like trees and a lake, and elements of survival and predator-prey interactions. The animals in this virtual world exhibit steering behaviors governed by a simple physics solver.

Giraffes will attempt to move towards the food. The lion starts the simulation asleep, but will soon wake up - chase the closest giraffe until it either catches it, or he runs out of energy, after which it will go back to sleep for a bit. Giraffes will try to flee for the lion, if it comes too close.

Animals attempt to move around obstacles - there are trees, and a big lake. Sometimes, their steering behaviors take them across the lake - but that slows them down significantly.

# Scripting languages put to the test

The core of this benchmark test lies in its implementation across various scripting languages, chosen for their similarities in features and design principles. These languages include:

- Lua 5.1
- LuaJIT
- LuaU
- Angelscript

Each of these languages share a lot of common features - garbage-collection, the easy of embedding and interacting safely with the host application, emphasizing data security over direct memory access.

A reference implementation in C++ was the start - it uses a [simple OpenGL based "game framework"](https://github.com/hsjunnesson/chocolate). Each sprite is a quad - rendering isn't the slow part. The benchmark focuses on a deliberately inefficient algorithm to magnify performance differences between the scripting languages. This is exemplified by the quadratic complexity in the separation behavior, where each giraffe calculates its distance from every other giraffe, significantly slowing down the simulation. The implementation is mostly in one file: [game_state_playing.cpp](https://github.com/hsjunnesson/giraffe/blob/main/src/game_state_playing.cpp)

I wrote Lua interface functions to expose the same function used by the C++ implementation to a Lua environment: [if_game.cpp](https://github.com/hsjunnesson/giraffe/blob/main/src/if_game.cpp) \
Lua 5.1, LuaU, and LuaJIT all use mostly the same functions here - there are some `#if defined(HAS_LUAX)` branches for specific features and functions I want to test in the different flavors of Lua.
I noticed that for LuaJIT, enabling just-in-time compilation really didn't have a large performance impact in this implementation. If anything, it made performance slightly worse. I created a variant of `main.lua` where I wrote a short vector library in Lua instead. Without JIT it was far worse - but wit it, it was much more performant. But more on the results and findings later.

I wrote a similar interface for Angelscript: [angelscript_game.cpp](https://github.com/hsjunnesson/giraffe/blob/main/src/angelscript_game.cpp)

# The benchmark process

The performance of each script was rigorously tested in a controlled environment (I just ran them all on my local machine and took notes).

I compiled the application in a Release configuration - full optimizations and inlining settings, spawned 1,000 giraffes in the simulation. I ran these tests through the [Superluminal profiler](https://superluminal.eu) and noted down how long the `update()` function ran for. Due to the quadratic complexity of the agent behaviors - it got quite slow with 1,000 giraffes.

# Results

These are the results!

Now keep in mind that this example is bad on purpose - there are many, many ways to improve performance here, like space partitioning, clustering, multithreading, reusing pools of vector instances, etc. It can be difficult to benchmark "real" code without making up a contrived example. I didn't want to benchmark an algorithm that runs in 2,4 ms in Lua 5.1 and 2,02 ms in LuaJIT, that doesn't magnify the scale enough to draw any conclusions from.

The idea with this example is to benchmark something that's fairly representative in how we program games using Stingray and Lua. We build engine-side functions, exposed to a Lua VM environment, there's a lot of chatter across the Lua stack, which leads to poor performance.

| Language | Update time in ms. |
| ------------- | ------------- |
| Lua 5.1  | 572 ms.|
| Angelscript | 419 ms. |
| LuaJIT | 306 ms. |
| LuaJIT with `jit.on()` using Lua vector math | 26 ms. |
| C++ | 1,5 ms. |

![image](https://github.com/hsjunnesson/giraffe/assets/68118/d49bb7c5-0892-40f3-a20a-1066c7f64fc5)

# Findings

I knew that C++ would be fastest, of course. I knew that Lua 5.1 would be slowest. I - however, wasn't prepared for how much slower Lua runs in this example, however contrived it may be. Lua doesn't have a marketing department - but it's still marketed as "the fasted embedded, interpreted script language." It's certainly a phrase I've retold. And it's easy to add "And LuaJIT, in particular, is on par with native C!" I mean why wouldn't it be? It just-in-time compiles Lua to native bytecode and if you benchmark a LuaJIT Fibonacci algorithm, you'll end up in the same ball park as C. But that's wholly divested from real, actual code.

I got some help from Henrik to check out the Angelscript version of the code - he replaced the vector math functions there with a native implementation, but since Angelscript doesn't come with JIT out of the box - it ran slower.