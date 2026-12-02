# Example Brand for Claude

Example Brand helps you find a cooking class and book it. Ask Claude a question like "Find a beginner pasta class in Chicago this Saturday" or "What baking classes for two are under $80 next week?" Claude searches Example Brand's live class schedule and shows the classes that match, with the date, place, price per person and seats left. When you pick a class, Claude gives you a link to book it on example.com.

## What is in this plugin

- **MCP server:** one remote server, `https://mcp.example.com/mcp`, which Example Brand operates. It has two read-only tools: `search_classes` and `get_booking_link`.
- **Skill:** `find-a-cooking-class` tells Claude how to use the tools well: one search with every filter, a short list of the best matches, and a booking link when you pick a class.

## Example prompts

- "Find a beginner pasta class in Chicago this Saturday."
- "What baking classes for two are under $80 next week?"
- "I need a team-building cooking class for 12 people in San Francisco in March."
- "Book the 7 pm sushi class for two."

## Install

In Claude, find **Example Brand** in the plugin directory and select **Install**.

In Claude Code:

```
/plugin marketplace add example-org/example-brand-claude-plugin
/plugin install example-brand@example-brand
```

## Support

[Docs](https://www.example.com/claude) · [Support](https://www.example.com/support) · [Privacy](https://www.example.com/privacy) · [Terms](https://www.example.com/terms)

## Your data

The plugin sends your search details (such as cuisine, city, dates and group size) to Example Brand's server, and to no other place. Example Brand never gets your name, email or conversation. See the [privacy policy](https://www.example.com/privacy).

License: MIT
