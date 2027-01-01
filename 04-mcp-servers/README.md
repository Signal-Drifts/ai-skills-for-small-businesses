# 20 MCP servers for a solo business

[All collections](../) · [Time and files](#time-and-files) · [Plan the week](#plan-the-week) · [Research a question](#research-a-question) · [Check a website](#check-a-website) · [Monitor a service](#monitor-a-service)

If you keep copying the same calendar, report or folder into a chat, a Model Context Protocol (MCP) server can give a compatible assistant tools to read it. Some tools can also change it. Start with **1**. It needs no business account.

## Connect one server

1. Choose a client that supports your server’s transport. **Local** means the client starts a program on your computer using standard input and output. **Remote** means you add an HTTPS address. Check which transports your client supports.
2. Local example with [uv](https://docs.astral.sh/uv/). In the client’s MCP settings add a local server named `time`, command `uvx`, arguments `mcp-server-time`. Reconnect and check that time conversion appears in the tool list. Other cards show the command followed by its arguments. `npx` requires Node.js. Check the project’s runtime and package version before installing.
3. For a remote server, add its URL and complete the provider’s sign-in or secret setup. Use a test account with the minimum permissions. Keep keys in the client’s secret settings. Never paste them into a prompt.
4. Try the card. If no tools appear, check the executable path, connection and access scopes. A request to read only is not an access control. Limit the account and tool permissions themselves. Disable the connection after testing.

**Cost and scope.** The source links are public. Hosted services, search calls, client use and API quotas vary. Reference servers illustrate the protocol. Review each project before connecting real data. These are documentation-based examples. [MCP concepts](https://modelcontextprotocol.io/docs/learn/server-concepts) · [Local servers](https://modelcontextprotocol.io/docs/develop/connect-local-servers)

## Time and files

### 1. [Convert a meeting time](https://github.com/modelcontextprotocol/servers/blob/aeb33c4a7f9761f1428760579209344cbb7cb997/src/time/README.md)

Local. Use the time setup above.

> Convert 10 AM in America/New_York on January 4, 2027 to Europe/London and Asia/Kolkata. Include the date.

**Check** Expect 3 PM in London and 8:30 PM in India. Recheck for summer dates.

### 2. [Index a project folder](https://github.com/modelcontextprotocol/servers/blob/aeb33c4a7f9761f1428760579209344cbb7cb997/src/filesystem/README.md)

Local. With Node.js 24 or newer use `npx @modelcontextprotocol/server-filesystem --read-only /path/to/sample`. Substitute a folder of copies.

> List draft filenames by client. Flag dates that could mean two different things.

**Check** Try a folder with two deliberately similar filenames.

### 3. [Recover text from a document](https://github.com/microsoft/markitdown/blob/3ad018d01cdd2227f8e0942c18b199df547503b5/packages/markitdown-mcp/README.md)

Local. Run `pip install markitdown-mcp` in a virtual environment. Set the command to its executable. Use a trusted sample document.

> Convert this sample brochure to Markdown. Preserve headings and flag tables that look incomplete.

**Check** Compare a price and a footnote against the original PDF.

### 4. [Inspect a workbook](https://github.com/haris-musa/excel-mcp-server/blob/6c4cf6fb181d174c7faf84451aa05180999a74f0/README.md)

Local. Use `uvx excel-mcp-server stdio --allow-dir /path/to/copies` on workbook copies.

> List the sheet names and read the January total and the formula behind it. Make no edits.

**Check** A cached value may be stale. Recalculate in Excel.

## Plan the week

### 5. [Find time for a call](https://github.com/nspady/google-calendar-mcp/blob/52654341ed1a48c235562f61a8d17982bf2bc175/README.md)

Local. Enable Google Calendar API, configure desktop OAuth credentials and run `npx @cocal/google-calendar-mcp auth`. Set GOOGLE_OAUTH_CREDENTIALS to the private credentials file before authorizing. Use `npx @cocal/google-calendar-mcp start --enable-tools list-events,get-current-time`.

> Using my test calendar, find two free half hours between 9 and noon next Tuesday. Create nothing.

**Check** Check time zones and calendars excluded from the search.

### 6. [Spot an overloaded day](https://github.com/Doist/todoist-ai/blob/b7cf04a2332ce6d37a4425cf32efad3f9ec7a690/README.md)

Remote. Add `https://ai.todoist.net/mcp` and sign in to a sample Todoist account.

> Read this week’s tasks. Group due dates by day and flag tasks with no estimate. Leave dates alone.

**Check** Check recurring tasks against the calendar.

### 7. [Recall a project decision](https://github.com/modelcontextprotocol/servers/blob/aeb33c4a7f9761f1428760579209344cbb7cb997/src/memory/README.md)

Local. With Node 24 or newer use `npx @modelcontextprotocol/server-memory`. Set MEMORY_FILE_PATH to a new private sample file.

> Save the fictional decision that Cedar uses blue packaging. In a new conversation, ask what Cedar chose.

**Check** Verify persistence, then remove the test fact. Never store credentials here.

### 8. [Read customer issues](https://github.com/github/github-mcp-server/blob/abadc771cdadacb4de16dc59dd8faf748ee82ab6/README.md)

Remote. Add `https://api.githubcopilot.com/mcp/` in a supported client. Authorize a test repo with read access.

> List unresolved issues mentioning exports. Link each issue and separate requests from reported bugs.

**Check** Open one issue and check its latest comment.

## Research a question

### 9. [Read one public page](https://github.com/modelcontextprotocol/servers/blob/aeb33c4a7f9761f1428760579209344cbb7cb997/src/fetch/README.md)

Local. Use `uvx mcp-server-fetch`. Supply one public URL you trust.

> Extract the annual plan price and quoted limits on this page. Report anything missing from the fetched text.

**Check** Compare with the browser. A dynamic price may be absent.

### 10. [Find primary sources](https://github.com/brave/brave-search-mcp-server/blob/11c2711b32429dc0e867edc9ba8de34ebd857f78/README.md)

Local. Store BRAVE_API_KEY in the client and use `npx @brave/brave-search-mcp-server --transport stdio`. Search quota applies.

> Find the publisher’s release note for this feature. Give the link, date and exact product name.

**Check** Check that the date belongs to the release.

### 11. [Compare published terms](https://github.com/tavily-ai/tavily-mcp/blob/96c25be5ff34aaaa80eab1fdb3e16128b818389c/README.md)

Remote. Add `https://mcp.tavily.com/mcp` and authorize Tavily. Check your search credits.

> Find current cancellation instructions on these two vendors’ own sites. Cite the exact help pages.

**Check** Check whether each page covers monthly or annual plans.

### 12. [Look up library documentation](https://github.com/upstash/context7/blob/98a38b71cfd5867f424f9f485d66212d86d90155/README.md)

Remote. Add `https://mcp.context7.com/mcp` with the provider’s API key in secure headers.

> Find the setup example for the exact library and version in this package file. Flag any version mismatch.

**Check** Check the library ID before copying the example.

## Check a website

### 13. [Test a checkout screen](https://github.com/microsoft/playwright-mcp/blob/75f4181ec2bb2517c8483f28540f4d7805a589e8/README.md)

Local. Use `npx @playwright/mcp@latest` with an isolated browser and fake store.

> Open the local checkout. Submit a blank address and record the field errors. Stop before payment.

**Check** Repeat by keyboard and verify focus moves to an error.

### 14. [Investigate a slow image](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/c8b74b6ef217e6471ead2cb8eeb490b365ad89ae/README.md)

Local. Install Chrome and Node LTS. Use `npx chrome-devtools-mcp@latest --no-usage-statistics` in a fresh profile.

> Trace one reload of my staging page and identify the largest image request. Give size and timing.

**Check** Disable cache for both comparison runs.

### 15. [Find a Cloudflare setting](https://github.com/cloudflare/mcp-server-cloudflare/blob/a21972e219289337731a066befb5c66886b9ce7b/README.md)

Remote. Add the documentation server at `https://docs.mcp.cloudflare.com/mcp`. No account changes needed.

> Find the Pages instructions for a custom subdomain. Quote the relevant setting and link the guide.

**Check** Check that the answer covers Pages and a subdomain.

### 16. [Understand signup traffic](https://github.com/googleanalytics/google-analytics-mcp/blob/f4db7102c6c7d8e5203da2b3bb9d1f128b201279/README.md)

Local. Enable the Analytics Admin and Data APIs, configure Google application credentials with read scope and use `pipx run analytics-mcp`.

> Compare sessions by landing page over the last two complete weeks for this test GA4 property.

**Check** Match the property time zone and date range in Analytics.

## Monitor a service

### 17. [Review local changes](https://github.com/modelcontextprotocol/servers/blob/aeb33c4a7f9761f1428760579209344cbb7cb997/src/git/README.md)

Local. Use `uvx mcp-server-git --repository /path/to/test-repo` with a disposable copy.

> Read the latest five commits and list changes a customer might notice. Leave the repo untouched.

**Check** Confirm claims against the diff. A commit title can be misleading.

### 18. [Group application errors](https://github.com/getsentry/sentry-mcp/blob/1932f23a9ae973a062a5be78f19c0f3d147c4422/README.md)

Local. Install the Sentry CLI, sign in with limited access and configure `sentry mcp`.

> List the top three issues by affected users in my sample project. Omit personal data.

**Check** Use the same environment and time window in Sentry.

### 19. [Read an incident chart](https://github.com/grafana/mcp-grafana/blob/bcf087c4fed4e91889d76d81a54f5e70d4884b42/README.md)

Local. Set GRAFANA_URL and GRAFANA_SERVICE_ACCOUNT_TOKEN for a read-only account in the environment. Use `uvx mcp-grafana --disable-write`.

> Read this dashboard’s error panel. Report the interval, units and most recent visible spike, or say if data is inaccessible.

**Check** Check whether the chart sums failures or reports a rate.

### 20. [Ask a fixed database question](https://github.com/googleapis/genai-toolbox/blob/98230864700227e9f81050f4edaffbdb0de63965/README.md)

Local. Install Toolbox, define one read-only parameterized report against a demo database in tools.yaml and launch `toolbox --config tools.yaml --stdio`.

> Run only the approved weekly orders report for this date range. Return counts without customer details.

**Check** Compare with a hand-counted week before adding more tools.
