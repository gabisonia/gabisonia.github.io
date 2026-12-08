---
layout: post
title: "Software Engineering in the AI Era"
date: 2026-12-07 09:00:00 +0400
categories: ai
description: "What it feels like to be a programmer when an agent writes most of the code."
excerpt: "These days I write about two or three lines of code by hand each week. I still call myself a programmer, but that word used to tell you a lot more about my day."
---

<figure style="margin: 1.5rem 0; text-align: center;">
  <img src="{{ '/assets/butter-robot.png' | relative_url }}" alt="The butter robot looks up." width="300" style="max-width: 100%; height: auto;">
  <figcaption>“What is my purpose?”</figcaption>
</figure>

These days I write about two or three lines of code by hand each week. I still call myself a programmer, but a year ago that word told you a lot more about how I spent my day. I think that's why the robot's question comes to mind. When something you spent years learning becomes something you rarely do, it can feel like you've lost part of your identity.

People say our job has always been to solve problems. I agree. I also liked writing code. I liked taking an idea I had in my head, writing it in a language I'd worked hard to learn, and seeing it run. Even when a feature took longer than I expected, I could look at the finished version and remember how I got there. Now I can explain the same idea in plain English and an agent can build it. The software does what I wanted. I helped build it, but sometimes I didn’t write a single line of the code. That still feels strange.

Debugging is where I notice it most. I used to set a breakpoint and follow the code until I found something that didn't make sense. Why is this value empty? I was sure I'd set it. Sometimes I'd spend an hour finding the one case I'd forgotten. It could be frustrating, but I enjoyed the moment I understood my mistake. Now I often give the agent a stack trace. If it has access to our logs through MCP, I can just describe the issue and ask it to check. I still enjoy a good debugging session. I just have fewer of them.

I understand why some programmers miss that work even as they choose to hand it over. I make that choice myself. When I have an idea for an app, I love how quickly I can get a working version and try it. I can spend the evening finding out whether the idea is any good. When someone asks how I feel about AI, that experience is as much a part of my answer as the debugging I miss.

What helps me feel involved is having a say in how we build something. Before I give a task to an agent, I like to write a few lines about the design. Which module should handle this? What should its API look like? I give the agent my first idea and ask it to find a problem with it. If I missed a case and we change the design, I'll remember why. A month later I can explain that decision to another engineer. When I hand over the whole task and skim the result, even a week later I can struggle to explain my own feature.

I think the confusion across the industry makes sense. We learned to judge our progress through things we could do ourselves. Finding a bug that would have taken me all day a few years earlier felt like progress. Today an agent might find it before I even open the debugger. The experience I gained still helps me judge its answer. What's harder to tell is how much of that skill I'll use in a few years, or how someone starting today will learn it. Nobody knows yet. The tools have changed enough in the past year to make me cautious about anyone's prediction, including my own.

For now, I still read the code. Names, patterns and how a module fits into the rest of the system matter to me. Maybe one day I'll be comfortable reviewing its public API and tests. I care more about understanding the feature and the decisions behind it than about who typed each line. I can also admit that typing some of those lines was a part of the job I liked.

I'm less worried about losing my job than about how much I'll enjoy the job it becomes. I already know one thing I miss and one thing I like better. The rest is hard to predict. We'll adapt as we go.
