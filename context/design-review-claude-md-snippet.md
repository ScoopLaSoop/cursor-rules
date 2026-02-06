## Visual Development

### Design Principles
- Comprehensive design checklist in `/.cursor/context/design-principles.md`
- Brand style guide in `/.cursor/context/style-guide.md` (if available)
- When making visual (front-end, UI/UX) changes, always refer to these files for guidance

### Quick Visual Check
IMMEDIATELY after implementing any front-end change:
1. **Identify what changed** - Review the modified components/pages using `grep` or `read_file`
2. **Navigate to affected pages** - Use `mcp_cursor-ide-browser_browser_navigate` to visit each changed view
3. **Verify design compliance** - Compare against `/.cursor/context/design-principles.md` and any style guide
4. **Validate feature implementation** - Ensure the change fulfills the user's specific request
5. **Check acceptance criteria** - Review any provided context files or requirements
6. **Capture evidence** - Take full page screenshot at desktop viewport (1440px) of each changed view using `mcp_cursor-ide-browser_browser_take_screenshot`
7. **Check for errors** - Run `mcp_cursor-ide-browser_browser_console_messages` to check for console errors

This verification ensures changes meet design standards and user requirements.

### Comprehensive Design Review
Use the design-review agent located at `/.cursor/agents/design-review-agent.md` for thorough design validation when:
- Completing significant UI/UX features
- Before finalizing PRs with visual changes
- Needing comprehensive accessibility and responsiveness testing

To invoke the design review, use the command defined in `/.cursor/commands/design-review.md` or reference the agent directly.












