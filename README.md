# Recourse plugin for Cursor

Build software training courses and interactive simulations in [Recourse](https://www.recoursehq.com) directly from Cursor.

This plugin connects Cursor to Recourse's hosted MCP server (`https://api.recoursehq.com/mcp`) and includes a skill for planning storyboards, editing courses through drafts, building click-through simulations, publishing learner share links, and exporting SCORM 1.2 packages.

## Install

### Option 1: Install from Cursor Marketplace or cursor.directory

Search for **Recourse** in Cursor's Customize / Marketplace panel and click **Install**, then sign in with your Recourse account when prompted.

### Option 2: One-click MCP install link

Open this link to add the Recourse remote MCP server in Cursor:

[Add Recourse to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=recourse&config=eyJ1cmwiOiJodHRwczovL2FwaS5yZWNvdXJzZWhxLmNvbS9tY3AiLCJhdXRoIjp7IkNMSUVOVF9JRCI6IkdxcFhyY1hHOWhIeHRxbmxPSjVhVGtQTFQ0MVJjVnJNIiwic2NvcGVzIjpbIm9wZW5pZCIsIm9mZmxpbmVfYWNjZXNzIl19fQ%3D%3D)

### Option 3: Manual `mcp.json`

Add the following to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "recourse": {
      "url": "https://api.recoursehq.com/mcp",
      "auth": {
        "CLIENT_ID": "GqpXrcXG9hHxtqnlOJ5aTkPLT41RcVrM",
        "scopes": [
          "openid",
          "offline_access"
        ]
      }
    }
  }
}
```

When Cursor connects, sign in with your Recourse account via OAuth. Recourse only accesses the workspaces your account belongs to.

## What you can do

- **Plan and generate courses**: Draft a course storyboard from a topic, codebase workflow, or uploaded videos and documents, review the outline, and generate the full course.
- **Edit courses safely**: Open an in-memory draft, add quizzes, rewrite sections, or reorder lessons, and commit the result as a single revision (with full revision history and revert support).
- **Build interactive software simulations**: Turn screen recordings into click-by-click simulations with Demo, Try, and Assess modes, and edit steps or narration directly from chat.
- **Manage translations and brand kits**: Create and update localized versions of courses and simulations, and apply workspace brand kits.
- **Publish and export**: Publish learner share links, read learner completion results and scores, export SCORM 1.2 packages for your LMS, or export step-by-step PDF and Word guides.

## Example prompts

- `List my Recourse courses and tell me which ones are published.`
- `Plan a 5-minute onboarding course in Recourse teaching new reps how to log a call in our CRM.`
- `Add a 3-question multiple-choice quiz to the end of my "Submitting an expense report" course.`
- `Export my latest course as a SCORM 1.2 package.`

## Links

- Website: [recoursehq.com](https://www.recoursehq.com)
- Connector documentation: [recoursehq.com/docs/connector](https://www.recoursehq.com/docs/connector)
- Privacy policy: [recoursehq.com/privacy/connectors](https://www.recoursehq.com/privacy/connectors)
- Terms of service: [recoursehq.com/terms](https://www.recoursehq.com/terms)
- Support: [hello@recoursehq.com](mailto:hello@recoursehq.com)

## License

MIT
