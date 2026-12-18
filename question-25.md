---
layout: blog-post
title: "Question 25 and the missing squares"
description: "How many edges can you draw before a four-cycle spoils the fun?"
date: 2026-12-17 15:30:00 +0500
permalink: /blogs/question-25/
blog: true
show_hero: false
---

I put this at the very end of my discrete math final. You get 30 vertices and as many edges as you can manage. The graph must be planar and bipartite, and you’re forbidden to make a cycle of length four. Use Euler’s formula to give an upper bound. Several students solved it perfectly, which surprised me. After 24 questions, I’d have been tempted to draw a nice hexagon and call it a day.

Here’s my solution. Take a plane drawing of the graph, with the usual assumption that the graph is simple. If it has several components, join them with bridges through the outer face, flipping the colors of a component if needed. This adds edges without making any cycles, so a bound for the connected drawing covers the original. A tree has only 29 edges. Otherwise, the boundary of every face, including the outside one, contains a cycle. Bipartite graphs have only even cycles, and four is off the menu, so each face boundary takes at least six edge steps.

Now walk around all the faces. Every edge gets counted twice, even a bridge, where you walk out and back. Writing *E* for edges and *F* for faces gives **6F ≤ 2E**. Euler gives **30 − E + F = 2**, so **F = E − 28**. Put the two lines together: **6(E − 28) ≤ 2E**, hence **E ≤ 42**. A very roundabout way to get the answer to life, the universe, and Question 25.
