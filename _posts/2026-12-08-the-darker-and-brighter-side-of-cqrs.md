---
layout: post
title: "The Darker and Brighter Side of CQRS"
date: 2026-12-08 09:00:00 +0400
published: true
categories: dotnet
description: "Why reading data and changing it sometimes deserve different models."
excerpt: "I contribute to Darker and Brighter, and you can use CQRS without installing either one. To understand why, it helps to go back to Eiffel."
---

Before CQRS, there was Command-Query Separation, or CQS. Bertrand Meyer described this idea in his work on Eiffel and in his book *Object-Oriented Software Construction*, first published in 1988. His rule was simple. When I ask an object for information, I should be able to trust that asking leaves its state alone. [Meyer's edition notes](https://bertrandmeyer.com/oosc2/)

Meyer used a stack as an example. One operation lets me see the top item and leaves it in place. That's a *query*. Another removes the top item and returns nothing. That's a *command*. Both operations belong to the same object. [Martin Fowler on CQS and the stack example](https://martinfowler.com/bliki/CommandQuerySeparation.html)

Greg Young took that idea further. He was already describing separate models for reads and writes at QCon in 2008. He gave the pattern the name Command Query Responsibility Segregation, or CQRS. If you want his own written explanation, open his 2010 *CQRS Documents* at page 17. He starts with one customer service that does everything from changing a customer's details to listing preferred customers. Then he splits it. CQRS is an architectural pattern with two models. The *write model* decides whether a change is allowed and applies it. The *read model* gives callers the data they need in a form they can use. Each model can change independently as long as they still agree on what the data means. [Young's QCon interview](https://www.infoq.com/news/2009/01/greg-young-ddd/) · [CQRS Documents, page 17](https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf#page=17)

Here's where the title comes from. I contribute to Darker and Brighter. Darker can send a query to its handler, and Brighter can send a command to its handler. (Both libraries do much more than handle queries and commands. 🌚 Darker supports query pipelines, and Brighter can publish events and run work through message queues.) I like both libraries, and you can implement CQRS without installing either one. A regular method call works fine. The important question is what happens *after* the call reaches its destination. [Darker and Brighter](https://www.goparamore.io/)

This is what bothers me about some .NET tutorials. You create a `Commands` folder and a `Queries` folder, add a handler for each request, wire them up with MediatR, and the example ends there. I can see why someone walks away thinking that's CQRS. But suppose both handlers still load the same object, and that object still has to serve every screen and enforce every business rule. What did we separate? We changed how a request gets to the code. We still have one model doing both jobs.

Think about picking a seat for a concert. When I open the seat map, I want to see the whole room. I want the price and availability of every seat in my section. When I click “Reserve A10,” the system has a much smaller question to answer. Can I reserve *this seat* right now? The write model needs to stop two people from getting A10. It can do that without knowing anything about how to draw the balcony. The read model can give me a map without knowing how to reserve a seat.

Udi Dahan made a point in 2009 that I think about whenever someone says the screen must show the current state. Say my page reads A10 directly from the booking database. The seat really is free. While I'm looking for my card, you book it. My page is already out of date, even though we have one database and the query was correct. When I click “Reserve,” the write side has to check availability and claim the seat in one operation. The map can tell me which seat to try. Only a successful reservation can promise it to me. [Udi Dahan's *Clarified CQRS*](https://udidahan.com/2009/12/09/clarified-cqrs/)

Reads and writes are asymmetric in two ways here. They need different information, and they happen at different rates. Thousands of people might look at a concert while only a few reserve a seat. Preparing the map once and serving it many times can save real work. A write-heavy system has a different problem. Imagine scanners recording tickets at the doors while one person watches an attendance dashboard. Each scan needs a quick decision about whether that ticket has already been used. Counting arrivals by entrance can happen separately. A high read or write count alone wouldn't make me choose CQRS. I'd want to know what gets easier when I give the two jobs different models.

So how does the map learn that someone reserved A10? Both models can live in one application and share a database. The write model records the reservation. When someone opens the map, a SQL query joins the seats and bookings and returns a row for each seat, with its section, price and availability. Once the booking is committed, a fresh query sees A10 as reserved. The read model here is the map those rows describe. There is no second copy to update.

When we design one model for both jobs, we often start with “How do we save a booking?” We give seats, sections, prices and bookings their own tables because we need to update each of them separately. Then we build the map and join those tables back together. A few joins may be all we need. But if every person who opens the map makes the database do the same expensive work, I'd look at what the screen actually needs. For each seat, a price and an availability flag might be enough.

One answer is a *materialized view*. It stores the result of that query, so thousands of people can read the prepared seat map. How fresh those rows are depends on how we refresh the view. If we refresh it once a minute, someone can still see A10 as free until the next refresh.

We could also keep the map in a separate read database so we can give it more capacity on busy days. One way to keep it up to date is to save a `SeatReserved` event in the same transaction as the booking. After that transaction commits, a background worker reads the event and marks A10 as reserved in the map. Building a read model from changes like this is called a *projection*. If tickets are already on sale when we add this database, we first build the map from the seats and bookings as they stood at one point in time. Before we send readers to it, the worker also needs to apply the changes made since that point. [CQRS storage options](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)

<figure style="margin: 1.5rem 0; text-align: center;">
  <img src="{{ '/assets/cqrs-seat-map.svg' | relative_url }}" width="600" style="max-width: 100%; height: auto;" alt="Reserve A10 goes to the write model, which saves the booking and a SeatReserved event. A worker applies the event to the read database. Seat-map queries use the read model to look up that saved map.">
  <figcaption>With a separate read database, A10 appears reserved on the map after the worker processes the booking event.</figcaption>
</figure>

With a background worker, the map can already be out of date when I open it. I might book A10, refresh the page, and still see my seat marked as free. I'd show the confirmation from the successful booking so I know I have the seat. The team also needs a way to notice when the worker falls behind and to retry failed updates safely.

Even with one database, there are two models to maintain. Suppose we let someone hold A10 for five minutes while they pay. The booking code has to decide who can buy the seat during those five minutes and when someone else can have it. The map has to show the hold and when it expires. If we test only the booking rule, we can get it right and still show people a seat they can't buy.

For a page where someone edits a list of venues, I'd happily keep one model. The form shows a name and an address, and the user edits those same fields. For seat reservations, I can explain exactly why I'd split the models. I want to change how we show ten thousand seats without having to touch the rule that keeps two people from buying the same one. Once I know that, I'm happy to talk about whether Darker or Brighter would help. That's a much easier conversation to have after we've decided what we're building.
