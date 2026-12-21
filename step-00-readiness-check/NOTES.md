# Step 00: Readiness Check Notes

## Tool versions

- node: v24.24.0 (updated from v24.18.0, because the step needs 24.22.1 or later)
- npm: 11.21.3
- git: 2.45.2.windows.1
- cf (npx cf --version): v1.2.0

## The seven checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Partly. Fork and clone are done. The commit, tag `step-00-done` and push are still to do after this file is saved. | Nothing needed  |
| 2. The terminal | Yes. Node, npm and git print versions, and I set and read back `STOCKROOM_ENV`. A new window did not have it, because a variable set in one window stays in that window. | Nothing needed |
| 3. Reading TypeScript | Yes | Nothing needed |
| 4. HTTP, JSON and APIs | Yes | Nothing needed |
| 5. SQL basics | Yes. The query result is one row: Karachi Foods, 500. | Nothing needed |
| 6. Keeping secrets safe | Yes. I found the `.dev.vars` lines in `.gitignore`. A Worker reads `NEON_URL` locally from the `.dev.vars` file, and in production from a secret set with `cf workers secrets update NEON_URL` (the older Wrangler command for this is `wrangler secret put`). If a real key is pushed to a public fork, I first revoke it and make a new one, because deleting the commit is not enough. | Nothing needed |
| 7. Working with Claude in a Claude project | Mostly. The `build-mcp-server` skill answered a remote streamable-HTTP MCP server. The work-checker and practice-questions skills are uploaded, and their self-tests passed (38 of 38 and 29 of 29). I could not add my local folder or my GitHub fork to the project, because I am on the Free plan and the Code tab is not available. | Nothing needed |

## Reflection

1. What I learned: I learned how to use the terminal.
2. What was hard and how I got past it: On the Free plan I could not add my folder to the project, so I worked by pasting and uploading files.
3. What I will learn next on my own: I want to learn how to build an MCP server, and also the things I do not know yet.