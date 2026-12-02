# Submit the plugin to the Claude directory

This page is a short form of Anthropic's [Submit a plugin](https://claude.com/docs/plugins/submit) and [Pre-submission checklist](https://claude.com/docs/plugins/pre-submission-checklist) pages, as read on 2026-12-01. If this page and Anthropic's pages are different, Anthropic's pages are correct.

If the plugin uses a remote MCP server that you operate, submit that server as an MCP connector too. A connector that is already approved is sufficient.

## Before you start

- The plugin is in a GitHub repository. The repository can be private while you validate and submit, but it must be public before the listing goes live.
- Your GitHub account is connected to your Claude organization, and it can push to the repository.
- You have a Claude plan and role that can submit. On Team or Enterprise, you must be an Owner.
- The plugin obeys the [Anthropic Software Directory Terms](https://support.claude.com/en/articles/13145338-anthropic-software-directory-terms) and the [Anthropic Software Directory Policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy).
- Local validation passes (see [Checklist](#checklist)):

  ```
  claude plugin validate --profile directory --strict plugins/<your-plugin>
  ```

## Submit

1. Open the developer portal at [claude.ai/directory/manage](https://claude.ai/directory/manage). Select **Submit new**, then **Plugin bundle**.
2. **Source.** Enter the repository (`owner/repo`), the plugin path (`plugins/<your-plugin>`) and the branch (`main`, or leave it empty for the default branch). Select **Validate**. Fix each **Blocking** finding, push, and validate again. Validation applies to one commit.
3. **Listing details.** The portal reads the name and the short description from `plugin.json` and the README. To change them, edit the files, push and validate again. Choose the category from the portal's list that matches what your users do (for example, **Travel**). People also find plugins by search, so the description and `keywords` in `plugin.json` are important too.
4. **Data handling.** Answer four questions: Does the plugin read or store personal data? Does it send data to services other than its declared connectors? How long do you keep data? Is it for people under 18?
5. **Compliance.** Enter a contact email and select all four acknowledgements.
6. **Review and submit.** Under "How new versions reach the directory", select **GitHub push webhook** (you need admin access to the repository) or **Scheduled check only**. Select **Submit for review**.

After you submit, the directory scans the newest commit on the tracked branch: validation again, plus a security scan. The **Versions** tab shows the result for each commit: it passes, it is **Held for a reviewer**, or it **Doesn't pass**.

- **Publish.** By default, an Anthropic reviewer publishes each version. You can change this on the **Overview** tab.
- **Release a new version.** Raise `version` in `plugin.json` and merge to the tracked branch. To check now, select **Check for new commits**.
- **Fix a failed version.** If the submission was rejected, read **Requested changes**, push a fix, then select **Resubmit for review**. If it was not rejected, push the fix and select **Check for new commits**.
- **Limits.** Up to 10 submissions for each organization in 24 hours. One submission for each repository and folder. You cannot change the repository or folder after you submit.

## Checklist

**Bold** items stop a submission. Other items are warnings, or a reviewer must look at them, which makes the review slower. This template already does each item.

### Repository and layout

- [ ] **The plugin folder has `.claude-plugin/plugin.json`.**
- [ ] **Everything that the plugin uses is in the plugin folder.** No path goes up with `..`.
- [ ] **No `.DS_Store`, `Thumbs.db`, `desktop.ini` or `__MACOSX`.** `.gitignore` excludes them.
- [ ] **Regular files only:** no symlinks, submodules or Git LFS pointers.
- [ ] **File names are valid on Windows and macOS:** no colons, and no names that differ only by case.
- [ ] **The repository is smaller than 50 MiB (archived), and each file in the plugin folder is smaller than 5 MiB.**
- [ ] Each file that is not an image or font is smaller than 256 KiB. The plugin has 512 files or fewer.
- [ ] Files are text, SVG, PNG, JPEG, GIF, WebP or fonts only. No `.ico`, `.pdf`, `.zip` or executables.

### Manifest and name

- [ ] **`name` is lowercase letters, digits and hyphens, 64 characters or fewer.**
- [ ] **The name is distinct.** It is not `claude`, `anthropic`, `official`, `plugin`, `mcp` or `test`, and it does not start with `claude-`. Use your brand name.
- [ ] **No other organization uses the name.** Your brand name is the best choice.
- [ ] **`displayName` and `author.name` use one writing system,** with no hidden or look-alike characters.
- [ ] `description`, `author` and `version` are set.
- [ ] `icon`, `homepage`, `documentationUrl`, `supportUrl`, `privacyPolicyUrl` and `termsOfServiceUrl` are set. The directory reads these fields for the listing. Each URL starts with `https://`.

### README and license

- [ ] **The plugin folder has a `README.md` of 40 words or more** (words in code blocks do not count).
- [ ] **`plugin.json` has `license`** (an SPDX identifier such as `MIT`), or the plugin folder has a `LICENSE` file. This template uses the field.

### MCP server

- [ ] **`.mcp.json` is valid JSON.**
- [ ] **A remote server has `type` `http` (or `sse`) and a `url` that starts with `https://`.**
- [ ] **No credentials are in any file.** If the server needs a key, declare it in `userConfig` with `"sensitive": true` and use `${user_config.KEY}`.
- [ ] No `.mcpb` or `.dxt` bundles. No unpinned `npx` or `uvx` commands. A remote server avoids all of these.

### Skills

- [ ] **Each skill is at `skills/<name>/SKILL.md`, with valid YAML front matter.**
- [ ] **The `description` in the front matter is one line of text.**

### Security scan

- [ ] The README tells users each place that the plugin sends data to. The scan fails a plugin that sends data to a destination that it does not disclose.
- [ ] All code is readable source. No compiled, packed or minified code.

### Test

- [ ] `claude plugin validate --profile directory --strict plugins/<your-plugin>` passes.
- [ ] `claude plugin validate --strict .` passes (this checks the marketplace).
- [ ] Load the plugin with `claude --plugin-dir plugins/<your-plugin>`. Try each example prompt from the README. Make sure that Claude calls the tools and follows the skill.

## Help

- Submission statuses: [claude.com/docs/directory/submission-status](https://claude.com/docs/directory/submission-status#plugin-bundle-statuses)
- Manifest fields: [code.claude.com/docs/en/plugins/manifest-reference](https://code.claude.com/docs/en/plugins/manifest-reference)
- Marketplace fields: [code.claude.com/docs/en/plugins/marketplace-reference](https://code.claude.com/docs/en/plugins/marketplace-reference)
- Directory email: directory@anthropic.com
