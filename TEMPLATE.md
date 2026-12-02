# Make your own Claude plugin from this template

This template turns an MCP server that you already run into a plugin for the Claude plugin directory. The plugin is a thin wrapper: it points Claude at your server and adds a skill that tells Claude how to use your tools well.

`plugins/example-brand` is a complete example for a made-up cooking-class brand. It passes `claude plugin validate --profile directory --strict`.

## What matters most

1. **A public repository in your company's GitHub organization.** Users and reviewers see who publishes the plugin. A repository in a personal or agency account looks like an impersonation, and the directory can hold it for review.
2. **`plugin.json`, completely filled in.** The directory reads the name, description and listing links from it. People find plugins with search, so `description` and `keywords` do the work. You also choose a category in the portal when you submit.
3. **A plugin README that says what data goes where.** The security scan fails a plugin that sends data to a destination that it does not disclose.
4. **A skill with a specific `description`.** Claude reads the description to decide when to use your tools. Name the tasks, the nouns and the occasions that your users say.
5. **`marketplace.json` with a `category` and `tags`.** Claude Code shows these when people add your repository as a marketplace (`/plugin marketplace add org/repo`).
6. **Validation passes,** locally and in the portal.

## Keywords that work

Write keywords in the words that your users type, not in your company's words. Use 40 to 100 short phrases. Use each group:

| Group | Example (cooking classes) |
| - | - |
| What it is, in singular and plural | cooking class, cooking classes, culinary classes |
| Tasks | find a cooking class, compare cooking classes, book a cooking class |
| Questions | cooking classes this weekend, cooking class near me |
| Who and why | date night, team building, birthday party, gift experience |
| Types and options | beginner, kids, private, online, vegan |
| Places that you cover | new york, chicago |
| Products or partners that you really carry | brand names only when you sell them |
| Your brand name | Example Brand |

Do not add competitor names, words that do not match what the tools do, or the words "Claude", "Anthropic", "official", "MCP" or "plugin".

## The prompt

1. Select **Use this template** on GitHub, or let the prompt do it with `gh`.
2. Open Claude Code in an empty folder.
3. Fill in the four lines at the top, then paste the prompt.

```text
Make a Claude plugin for our MCP server from the template, and get it ready to submit to the Claude plugin directory.

Template repository: try-gradient-ai/claude-plugin-template
Our GitHub organization: <your-org>
Our MCP server URL: <https://mcp.your-domain.com/mcp>
Our brand name: <Your Brand>

Do these steps in order. Ask me before you do anything that I cannot undo, and before you push.

1. Create a public repository from the template in our organization:
   gh repo create <your-org>/<brand>-claude-plugin --public --template <template> --clone
   If gh is not signed in to an account that can create repositories in our organization, stop and tell me.

2. Read our MCP server. With curl, POST a JSON-RPC "initialize" request to the server URL, then "notifications/initialized", then "tools/list". Send "Accept: application/json, text/event-stream", and send back the Mcp-Session-Id header if the server returns one.
   Write down each tool's name and what it does, whether it only reads, whether it needs sign-in, and the server instructions if there are any.

3. Ask me for what you cannot find on our website or in the tools. Ask in one message:
   - website, documentation page for Claude users, support page, privacy policy and terms URLs
   - a contact email for the directory
   - a square PNG icon, 512x512 pixels or larger
   - the data that the server receives, what it logs, and for how long
   - 4 example prompts that a real user would type

4. Rename plugins/example-brand to plugins/<brand-slug>. The slug is our brand name in lowercase with hyphens. Then replace all example content:
   - plugins/<slug>/.claude-plugin/plugin.json: name, displayName, version 1.0.0, description (one sentence, 200 characters or fewer, the task first, in the words of users), author, homepage, repository, license, icon, documentationUrl, supportUrl, privacyPolicyUrl, termsOfServiceUrl and keywords.
   - keywords: 40 to 100 phrases that our users type. Follow the "Keywords that work" table in TEMPLATE.md.
   - plugins/<slug>/.mcp.json: our server name and URL. Use type "http" for Streamable HTTP. Add userConfig only if the server needs a key.
   - plugins/<slug>/.claude-plugin/icon.png: our icon.
   - plugins/<slug>/skills/: one skill named for the main task (for example find-a-cruise). Its description says when to use it, with the nouns, tasks and occasions from the keywords. Its body gives the order of the tool calls, what to show the user, and the limits: what the tools cannot do, and "do not invent results".
   - plugins/<slug>/README.md: what it does with 2 example questions, what is in the plugin (server URL and each tool), example prompts, install, links, and a short "Your data" section at the end (what the plugin sends to our server and to no other place, and what we never get). Keep the structure of the example.
   - .claude-plugin/marketplace.json: name, owner, description, and one plugin entry with source, description, a category (one lowercase word, such as travel) and 6 to 10 tags.
   - README.md at the root: our names and URLs. Remove the "Template" note at the top.
   - license: keep "MIT" in plugin.json. Do not add a LICENSE file.
   - Delete TEMPLATE.md. Keep SUBMITTING.md.
   Then search the repository for "example" and make sure that nothing is left from the example.

5. Validate. Both commands must pass with no warnings:
   claude plugin validate --strict .
   claude plugin validate --profile directory --strict plugins/<slug>

6. Test. Run claude --plugin-dir plugins/<slug> and try each example prompt from the README. Make sure that Claude calls our tools and follows the skill. Tell me what you saw.

7. Show me the diff. When I say yes, commit and push to main.

8. Tell me what to do in the portal: the steps in SUBMITTING.md, with the plugin path and branch filled in, the portal category to choose, and draft answers to the data-handling questions from what I told you.
```
