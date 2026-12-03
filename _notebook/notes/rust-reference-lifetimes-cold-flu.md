---
title: Reference lifetimes spread like a cold flu
date: 2026-12-03
topic: Rust
summary: A cold flu analogy for how reference lifetimes spread through a program.
---

A value's reference control period spreads to other parts of the program like a cold flu, where the infected parts (refs, variable holding the refs, etc) keep the value frozen, until the infected parts reach the end of their lifetimes.

The cold flu spreads through reference creation, reference copying, lifetime variable assignments in the functions/structs/etc, and a place can be infected by cold flus from more than one values, like in the case for function `fn foo<'a>(x: &'a i32, y: &'a i32) -> &'a i32`, the x and y maybe infected flus from difference sources, but these two flus both spread to the returned reference, and continues to spread in the program afterwards, after the function returns.
