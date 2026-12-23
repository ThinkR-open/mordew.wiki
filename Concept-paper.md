As of 23 December 2026.

## The problem

In R, nothing assembles the existing building blocks to structure, test, secure and deploy an MCP server as a production artefact.

The Model Context Protocol (MCP) is the standard way to give a model access to tools and data: Claude, ChatGPT and Copilot all speak it. For data teams, the question becomes "what can the model do with our data?". Letting a model write and run arbitrary code is powerful, but hard to control, to reproduce and to audit.

What is missing in R today:

- **No project structure**: no R tool makes an MCP server a package that is developed, versioned, reviewed and installed like any other.
- **Partial testing**: only the test of the function is covered; neither the MCP contract nor the model's behaviour is.
- **Production done by hand** outside Posit Connect: container, shared token, several users, asynchronous execution.
- **A blocking server**: a process that runs tools itself runs one call at a time, and one slow call blocks every user.
- **Untrusted input**: the server cannot know where a request comes from, or whether the model was manipulated.

Regulated organisations (pharma, public research) need results that are reproducible, tested and traceable.

**Evidence.** The repository cites two facts, both from Python: according to its README, some version of FastMCP powers 70% of MCP servers, all languages combined; FastMCP 1.0 was merged into the official MCP Python SDK in 2024. It holds no data and no testimony from R users: real use cases still have to be collected.

Source: [Why {mordew}](https://thinkr-open.github.io/mordew/articles/why.html).

## The value proposition

`{mordew}` does for MCP servers what golem does for Shiny apps: **an MCP server is an R package**.

The model only reaches a closed set of validated R functions. It chooses which function to call and with which arguments; R does the computation. Each tool is a function of the package, documented with roxygen and tested with testthat.

- **Package convention**: the server is developed, versioned, reviewed and installed like any package.
- **Three-level testing**: it proves that the tool computes correctly, is exposed correctly, and is called correctly by the model.
- **Production without Posit Connect**: a Dockerfile, a shared token, several users, asynchronous execution.
- **Return conventions**: a data frame becomes a table, a plot an image, and errors are ones the model can act on. The model's context stays small.
- **Restricted client configurations**: the most restricted setup each client allows, saying when it is only partial.

The outcome: answers are reproducible, tested and traceable, and the same package carries everything needed to deploy it.

**Out of scope.** `{mordew}` is not an LLM client, not a chat, not a sandbox. A chat is a separate product, which talks to a `{mordew}` server through MCP like any other client.

## The users

The direct user is the R developer of a data team; whoever asks the model a question never touches `{mordew}`.

| User | Link with `{mordew}` | What they expect |
| --- | --- | --- |
| **Direct**: the R developer of a data team | Creates the package, writes the tools, tests them, serves and deploys the server | A server developed, versioned, reviewed and installed like a package; trying the tools with a model from the R console |
| **Direct**: the coding agent working in the package | Reads `AGENTS.md` first | To know where things are, what to run after a change, and what to ask before running (paid evals, deployment) |
| **Direct**: the author of a server written in a script, or of a client | Uses the SDK API and the stdio client | A server without going through a package |
| **Indirect**: the user of an MCP client (Claude Code, Claude Desktop, Codex, Copilot) | Asks the client, which calls the server | An answer computed by R, with several users at once on an HTTP server |
| **Indirect**: the model | Reads the tool definitions, picks the tool and its arguments | Descriptions that let it choose, a context that stays small, errors it can act on |
| **Indirect**: the regulated organisation (pharma, public research) | Receives the results | Reproducible, tested and traceable results; a tool list reviewed in every diff |
| **Indirect**: the author of a separate chat | Connects through MCP, like any client | The server's validation, limits and worker pool applying to the chat too |

The repository does not describe its users as such: this table is deduced from the rationale in the documentation.

## The competition

No R project covers project structure, testing and production together; the reference framework, FastMCP, is in Python.

| Project | What it does | What is missing |
| --- | --- | --- |
| **Direct**: [mcptools](https://posit-dev.github.io/mcptools/) (Posit) | MCP server from arbitrary R functions, stdio or HTTP; MCP client for ellmer; deployment documented for Posit Connect | No project structure, no testing conventions, no deployment path outside Connect |
| **Direct**: [mcpr](https://github.com/devOpifex/mcpr) (devOpifex) | Roxygen roclet that generates `inst/mcp_server.R` | Generates a file, not a project framework |
| **Direct**: [mcpr](https://chi2labs.github.io/mcpr/index.html) (chi2labs) | Decorator-based MCP server, following plumber's patterns | No package structure |
| **Direct**: [plumber2mcp](https://github.com/armish/plumber2mcp) | Turns a plumber API into an MCP server | Starts from an API, not from a domain package |
| **Direct**: [mcplite](https://CRAN.R-project.org/package=mcplite) | Lightweight stdio MCP server, with OpenTelemetry spans | stdio only, no production framework |
| **Indirect**: [shinychat](https://opensource.posit.co/blog/2025-11-20_shinychat-tool-ui/) + ellmer (Posit) | Shiny chat UI wired to a model | A building block for a separate chat, out of scope |
| **Indirect**: [btw](https://posit-dev.github.io/btw/) (Posit) | Ready-made tools that give the model context about an R session | Aimed at coding agents, not at domain tools |
| **Indirect**: [FastMCP](https://gofastmcp.com/docs) (Python) | The reference framework in Python: schema, validation, authentication, deployment | No R equivalent |

The other alternative is to let the model write and run code: powerful, but hard to control, to reproduce and to audit.

**Differentiation.** `{mordew}` does not try to be an MCP client. It focuses on industrialisation: the model only reaches R functions that are documented, typed and tested, and the same package carries what is needed to deploy them. It ships its own protocol layer rather than building on mcptools, for three reasons: the reusable part is about 130 lines; argument validation, `isError` errors and asynchronous HTTP are not there; its eleven imports would reach every deployed server.

**Risks.**

| Risk | Mitigation |
| --- | --- |
| Overlap with the tooling of Posit, which maintains the whole stack | Focus on what mcptools does not cover: structure, testing, production outside Connect |
| The MCP specification changes fast, and following it is `{mordew}`'s own work | A thin protocol layer, tested by the official conformance suite |
| Maintenance cost of an open source project | Small scope, contributors welcomed early |
| Unclear adoption | Build the prototype on real use cases before the first release |
| Flaky, costly evals | Thresholds, several runs per case, a separate CI job |
| A blocking server in production | Asynchronous execution over HTTP: a mirai worker pool, a timeout per call, a bounded queue |

## The vision

The repository sets an ambition, making `{mordew}` an MCP SDK as well as a framework, but no measurable success criterion, no target cost and no date.

| Element of the standard | What the repository says |
| --- | --- |
| Success criterion | No measure of impact on users. What stands in for it: a stable release on CRAN, and asking the MCP SDK Working Group to list `{mordew}` as an official SDK |
| Target cost | Absent |
| Go-live date | Absent. Status on 23 December 2026: proof of concept, not yet released, version 0.0.0.9176. What follows is described as a direction, not a commitment |
| Constraints | MIT licence, R 4.1.0 or later. Runtime imports kept to what `run_mcp_server()` executes. `{mordew}` must be on CRAN before any package built with it. A generated package should pass `R CMD check --as-cran` |
| Quality requirements | TDD with no exceptions, 100% coverage, `devtools::check()` at 0 errors, 0 warnings, 0 notes at all times |
| Development mode | With Claude Code: 460 of the 463 commits are co-authored by Claude. The rule in `CLAUDE.md`: code the developer cannot explain does not go in |

**The technical challenge** comes down to two points.

1. **Keeping its own protocol layer up with a specification that changes fast.** `{mordew}` serves revisions 2025-11-25 and 2026-07-28 side by side, request by request. The 72 checks of the first and the 194 of the second pass in the official conformance suite.
2. **Serving several users with R, which is single-threaded.** The front only reads messages; calls go to a pool of mirai workers, 1 over stdio and 4 over HTTP by default.

## The solution: the product

An R package, a roclet that turns it into a declarative registry, and a single MCP server that serves this registry to every client.

```mermaid
flowchart TB
  subgraph pkg["Your R package"]
    direction LR
    F["R/<br/>one function per tool"]
    X["roxygen<br/>descriptions and types"]
    T["tests/<br/>unit, contract, evals"]
  end
  REG["Registry<br/>declarative R lists, committed and reviewed"]
  subgraph srv["mordew MCP server, stdio or HTTP"]
    direction LR
    FR["Front<br/>reads messages, answers initialize, ping and the lists"]
    W["Pool of mirai workers<br/>tool calls, resource reads, prompts and completions, one R process each"]
    FR --> W
  end
  EXT["MCP clients<br/>Claude Code, Claude Desktop, Codex, Copilot"]
  CHAT["A separate chat<br/>a product of its own, outside mordew"]
  M["Model<br/>only talks to the client: the server sees neither the model, the prompt nor the conversation"]
  pkg -- "roclet, at every devtools::document()" --> REG
  REG -- "served by run_mcp_server()" --> srv
  srv <-- "MCP: tools/list, tools/call" --> EXT
  srv <-- "MCP, like any client" --> CHAT
  EXT <-- "question, tool definitions, results" --> M
  CHAT <--> M
  style CHAT stroke-dasharray: 4 4
```

The registry is data, committed and reviewed. Everything that executes (the server loop, validation, serialisation) is imported from `{mordew}`: a fix reaches deployed servers through an update, not a regeneration.

### The product architecture

| Preference | Function | Tech |
| --- | --- | --- |
| A server developed like a package | Scaffolding: `create_mordew()`, the `add_*()` functions, the `dev/` scripts, `AGENTS.md` | R package, golem convention |
| A tool list reviewed in every diff | Roclet: the documentation becomes the registry of tools, resources and prompts | roxygen2 |
| Talking to every MCP client | Its own protocol layer, revisions 2025-11-25 and 2026-07-28, over stdio and HTTP | jsonlite, nanonext |
| Several users at once | Non-blocking front, worker pool, bounded queue, a timeout per call | mirai, promises, later |
| Hostile arguments with no effect | Validation generated from the schema, `check_tools()`, `expect_hostile_safe()` | testthat |
| Proof that the tool computes, is exposed and is called correctly | Unit, contract and behaviour tests: `call_tool()`, `expect_tool_schema()`, `run_evals()`, `expect_conformance()` | testthat, processx, the `claude` CLI, Node.js |
| Trying the tools with a model | `run_dev()`, `preview_apps()` | ellmer, the `claude` CLI, a browser |
| Showing a page with the result of a tool | MCP Apps: `add_app()`, `add_widget()`, `widget_page()` | htmltools, htmlwidgets |
| A model that only sees the server's tools | `mcp_client_config()`, `add_mcp_client_config()` | The client's configuration file |
| Deploying in a container or on Posit Connect | `add_dockerfile()`, `add_connect()` | dockerfiler, Docker, Posit Connect |

### The interface

`{mordew}` has no screen. Its interface is R functions called from the `dev/` scripts and the console, and roxygen tags on each tool.

```r
# create the package, with its dev/ scripts and its evals
mordew::create_mordew(
  path = "runlog"
)

# dev/02_dev.R: creates R/tool_summarise_runs.R and its test file
mordew::add_tool(
  name = "summarise_runs"
)

# try the tools with a model, from the R console
mordew::run_dev(
  chat = ellmer::chat_anthropic()
)

# run the MCP server: stdio by default, transport = "http" for several users
runlog::run_mcp_server()
```

`runlog` is the example package of the repository: a fake running log.

## The developments

Phases 0 to 5 are done; one check is left to publish the proof of concept, then phase 6. The repository holds 463 commits, from 21 November to 22 December 2026.

| Phase | Content | Status |
| --- | --- | --- |
| 0. Frame | Name, licence, reading of mcptools, spike of a stdio server in base R | Done by 22 Nov 2026 |
| 1. Tools-only MVP | Tools over stdio, roclet, validation, serialisation, stdio client, `run_dev()`, contract tests; validation on a real-world server | Closed on 24 Nov 2026 |
| 2. Testing toolkit and development loop | Evals, `check_tools()`, `expect_hostile_safe()`, restricted Claude Code session | Done by 25 Nov 2026 |
| 3. Deployment, the end of the proof of concept | HTTP with a worker pool, bounded queue, `/health`, shared token, `add_dockerfile()`, `add_connect()` | Closed on 25 Nov 2026 |
| 4. Specification coverage and conformance | Resources and prompts, revision 2026-07-28, structured output, completion, icons, conformance suite | Both revisions conformant by 30 Nov 2026 |
| 5. Extensions | MCP Apps, htmlwidgets, Skills over MCP | Finished on 2 Dec 2026 |
| 6. Documentation and launch | `runlog` demo package in its own repository, hex sticker, blog post and conference talk, stable release on CRAN, request to the MCP SDK Working Group | To do |

**Left to do before phase 6.**

- Publish the proof of concept: run the evals workflow on a real CI job.
- Before each release: re-check the client restriction options, which change quickly.
- Later, once the proof of concept has been tried by others: 19 production items, among them `config.yml`, a timeout per tool, a task store shared by replicas, load tests, an audit log and Kubernetes examples.

**The usage flow** of a developer, as the `dev/` scripts lay it out:

1. `create_mordew()` creates the package, its `dev/` scripts and its evals.
2. `add_tool()` writes the tool file and its test file.
3. `devtools::document()` runs the roclet, which writes the registry.
4. `devtools::test()` runs the unit, contract and hostile-argument tests.
5. `run_dev()` tries the tools with a model.
6. `dev/evals.R` measures whether the model calls the right tool with the right arguments.
7. `run_mcp_server()` serves the package; `add_dockerfile()` or `add_connect()` deploy it.

## What the repository does not say

Five elements of the standard are missing or rest on a deduction: they need a decision before this document can serve as a roadmap.

- [ ] **Success criterion**: which measurable impact on users?
- [ ] **Target cost**: no budget is written down.
- [ ] **Go-live date**: neither the publication of the proof of concept nor the CRAN release has a date.
- [ ] **Evidence on the R side**: the validation of 24 November 2026 on a real-world server was to note every point of friction, measure tool-call accuracy and collect requirements from regulated users. The repository keeps no figure from it.
- [ ] **Users and preferences**: the table in this document is deduced from the documentation, not collected from users.

The first README, of 21 November 2026, cited an agent published by Jumping Rivers on clinical-trial data as a sign that the pattern is emerging. The current documentation no longer cites it.

## Sources

- [README](https://github.com/ThinkR-open/mordew), `DESCRIPTION` and `CLAUDE.md` of the repository
- [Why {mordew}](https://thinkr-open.github.io/mordew/articles/why.html): problem, scope, competition, decisions, risks
- [Get started](https://thinkr-open.github.io/mordew/articles/mordew.html): usage flow, anatomy of a package
- [Testing](https://thinkr-open.github.io/mordew/articles/testing.html): three levels of testing, conformance suite
- [Security](https://thinkr-open.github.io/mordew/articles/security.html) and [Deployment](https://thinkr-open.github.io/mordew/articles/deployment.html): controls, front and worker pool
- [MCP specification coverage](https://thinkr-open.github.io/mordew/articles/protocol.html)
- Git history: phases and dates, including the README versions of 21, 22 and 25 November 2026
