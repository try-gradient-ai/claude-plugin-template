---
name: find-a-cooking-class
description: Find, compare and book cooking classes with the Example Brand tools. Use when someone wants a cooking, baking or culinary class by cuisine, city, date, skill level, group size or price, or wants a class as a date night, team event, party or gift.
---

# Find a cooking class

Use the `example-brand` MCP tools to turn what the person wants into real classes with prices.

## Steps

1. Work out what the person already said: cuisine, city, dates, skill level, group size and budget. Do not ask for more unless the search needs it.
2. Call `search_classes` once with every filter you have. Do not make one call for each filter.
3. Show the classes that fit best: name, date, time, place, price per person and seats left. Say what you searched for, and offer one way to widen or narrow the search.
4. When the person picks a class, ask how many people will go. Then call `get_booking_link` and share the link. The person books and pays on example.com.

## Limits

- The tools do not take payments or make bookings in the conversation.
- The tools cannot change or cancel an existing booking. Send the person to https://www.example.com/support for that.
- If a search returns nothing, say so and suggest a wider search. Do not invent classes, prices or seats.
