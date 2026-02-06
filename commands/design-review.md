---
name: design-review
description: Conduct a comprehensive design review of UI changes using the design-review agent
---

You need to conduct a comprehensive design review of the current UI changes using the design-review agent methodology.

## Steps

1. **Start Development Server**: First, check if the development server is running. If not, start it using `run_terminal_cmd`:
   ```bash
   npm run dev
   ```
   The server should be accessible at `http://localhost:8080` (Vite default) or the port configured in your project.

2. **Review Agent Configuration**: Read the design-review agent configuration at `/.cursor/agents/design-review-agent.md` to understand the methodology.

3. **Execute Design Review**: Follow the phases outlined in the agent configuration:
   - Phase 0: Preparation - Analyze changes and set up Playwright
   - Phase 1: Interaction and User Flow - Test all interactive states
   - Phase 2: Responsiveness Testing - Test across viewports (desktop, tablet, mobile)
   - Phase 3: Visual Polish - Assess layout, typography, colors
   - Phase 4: Accessibility (WCAG 2.1 AA) - Test keyboard navigation, focus states, contrast
   - Phase 5: Robustness Testing - Test edge cases, validation, error states
   - Phase 6: Code Health - Verify component reuse, design tokens
   - Phase 7: Content and Console - Review text and check for errors

4. **Use MCP Tools**: Utilize the Playwright MCP tools for browser automation:
   - `mcp_cursor-ide-browser_browser_navigate` - Navigate to pages
   - `mcp_cursor-ide-browser_browser_take_screenshot` - Capture screenshots
   - `mcp_cursor-ide-browser_browser_snapshot` - Get DOM snapshots
   - `mcp_cursor-ide-browser_browser_click/type/select_option` - Interact with elements
   - `mcp_cursor-ide-browser_browser_resize` - Test different viewports
   - `mcp_cursor-ide-browser_browser_console_messages` - Check for errors

5. **Generate Report**: Provide a structured markdown report with findings categorized as:
   - **Blockers**: Critical failures requiring immediate fix
   - **High-Priority**: Significant issues to fix before merge
   - **Medium-Priority**: Improvements for follow-up
   - **Nitpicks**: Minor aesthetic details

The final output should be a comprehensive markdown report following the structure defined in the agent configuration.