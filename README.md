# avva for your agent

Two plugins for [avva](https://avva.chat). avva publishes how one professional decides
(their past calls, what each one turned on, where they stop) as an MCP server
your agent consults before it answers.

## In ChatGPT

- [Open avva Advisor](https://chatgpt.com/plugins/plugin_asdk_app_6afccab408388191be1d6cc5c71eabae?search=avva) to find a public Decision Model. Describe your decision, choose a model, then ask what its closest cases suggest. During beta, every public model in the catalog is available in full, including in a new chat.
- [Open avva Studio](https://chatgpt.com/plugins/plugin_asdk_app_6ae9d44fdc2881918104b802780b6f78?search=avva) to build a draft from your own decisions. Choose the material it may use and review the decisions before sending them to avva. Follow the returned link to review the draft on avva, choose who can consult it, and confirm publication when ready.

For a private workspace model, or a full reading of a link-only model, give Advisor the model link from avva. If approval is needed, open the link in its reply, approve the named model and return to the same chat. A browser approval is valid there for up to 30 days. A new conversation may need another approval. Private workspace models require current permission. For repeat access in new ChatGPT chats, create a custom connection if your workspace allows it. Open [ChatGPT Plugins](https://chatgpt.com/plugins), select **+ → Add custom MCP server**, enter `https://mcp.avva.chat/mcp-advisor` and choose **OAuth**. Sign in on avva and approve. Select that custom connection in each new chat. It can use the approved account for up to 30 days. The directory plugin keeps its own separate connection.

Public models allow 300 requests a day, per model per network. Without a key, unlisted models allow 40 requests a day, per model. Authorized restricted models allow 1,000 requests a day, per model.

## In Claude Code

- **avva-advisor**, for people who use a connected model. It makes your agent
  consult it without being asked: `expert_questions` before locking an
  approach, `red_flag_check` on a draft, `review` before anything
  significant ships.
- **avva-studio**, for professionals building one from decisions they already
  made.

The Claude Code Advisor plugin works with a model you connect to your project. Pick one on
[avva.chat](https://avva.chat), copy the connection from its page, then
install this so the connection gets used instead of forgotten. Some models
on the shelf are reference models: composites avva wrote, labelled as such on
their page, for trying a connection.

## Install avva Advisor manually in Claude Code

Run these commands in Claude Code, one line at a time. The first adds avva’s
GitHub repository as a plugin source. The second installs Advisor from that source.

```
/plugin marketplace add kdobrinov/avva_advisor
/plugin install avva-advisor@avva-advisor
```

Installs two things: the standing cadence (your agent consults the expert on
its own) and `/avva-review`, for when you want the expert on something right
now.

It also installs a hook. Before a `git push`, it works out what that push
sends, asks the connected expert's model to review it, and holds the
push: your agent applies that review, puts its verdict first, and pushes the
same diff again with the marker the hook prints. The hook judges nothing —
the verdict is your agent's. It lets the push through, with a note, when no
expert is connected in the project, when the server does not answer or
refuses, when git itself will refuse the push (a branch with no upstream),
or when it cannot tell what a ref sends, and then it names that ref.

The expert is one model's own connection, `https://mcp.avva.chat/mcp/<slug>`,
the line its page prints. The Advisor and catalog connections choose no model,
so they review nothing on push, and the hook sends nothing to an address off
avva. `${VAR}` in the connection's URL and headers is read from your
environment, as Claude Code reads it; an unset one is never sent.

What leaves your machine: up to 8,000 characters of the diff plus the list of
changed files, sent to the expert's `review` and not stored. The diff is
what each pushed ref has that the remote's tracking refs lack, for the remote
and branches the command names. When the same command commits first
(`git commit … && git push`, `commit -a`, `git add -A`), the hook predicts
that commit from your index and work tree. It cannot see what another program
changes before a commit, or what `git add <paths>`, an amend or a pull will
do, so it holds such a command and asks for that step on its own first. A dry
run and a deletion send nothing and go through. Each review uses one request from that model’s allowance. The hook holds a
push only for an expert connected for THIS project (local scope or its
`.mcp.json`): a user-wide expert alone reviews nothing on push, and the
hook says so once and how to connect the expert for the project. With more
than one connected for the project, it names the expert it chose. In CI it says so in its request, so a pipeline's
pushes are counted apart from yours.

## Install avva Studio manually in Claude Code

To build your own Decision Model, run these commands in Claude Code. If you
already added the source when installing Advisor, run only the second line.

```
/plugin marketplace add kdobrinov/avva_advisor
/plugin install avva-studio@avva-advisor
```

Installs the Studio extractor as an MCP server, `/avva-build-model <domain> |
<name> | [range] | [only]`, and a script that prints every record for you to
approve from the decisions file on your disk, so what you read is what is
sent. The instructions themselves come from avva Studio; the plugin adds
tooling, not a second set of them.

## Other clients

To find and consult models from a client that supports remote MCP, connect avva Advisor at `https://mcp.avva.chat/mcp-advisor`. Ask it to find a model for your decision. Public catalog models use their ordinary slug and work in a fresh conversation.

In Grok on the web, choose **New Connector → Custom** and enter the MCP address. Grok Business and Enterprise require a team admin to add the connector first. Grok Build uses its own MCP settings. [Open Grok connectors](https://grok.com/connectors) · [Team connector management](https://docs.grok.com/grok/connector-management) · [Grok Build setup](https://docs.grok.com/build/agents-window/help/customization/mcp)

For manual setup with a single model, open its page on [avva](https://avva.chat),
choose your app, and follow its steps to add the MCP address manually. The guides distinguish Grok and Grok Build, Claude and Claude Code, and ChatGPT and Codex. For a private workspace model in the Claude app or Grok Build, save the member key in that connection’s configuration. To build
a model, use the connection instructions in [Studio](https://avva.chat/studio).

Grok Build and plain CLAUDE.md / AGENTS.md setups take the standing note printed
on every expert's page — same cadence, pasted rather than installed.

## The cadence it installs

- FIRST, once, as work in the expert's domain starts — `about_expert`, before `expert_questions`: how the expert works and what a review costs.
- START of a task — `expert_questions`, before locking an approach.
- WHILE working — `red_flag_check` on drafts, plans and diffs.
- BEFORE finalizing or shipping anything significant — `review` with context + proposal; your verdict comes first, then your delivery.
- A/B choices — `compare_options` (a stop rule of BLOCK severity disqualifies an option before the criteria are compared). Scope — `about_expert`.

## What it will and will not do

- Consults once per decision, not once per message.
- Stays quiet on mechanical work: renames, typo fixes, formatting, anything
  trivially reversible. The push hook is the exception: it asks for a review
  of every push that sends something, mechanical or not.
- Errs toward calling: a review you did not need costs some context; a
  decision finalized without one is the failure this advisor exists to prevent.
- Starts a consultation once you have chosen a model in Advisor or connected a model directly.

## Maintenance

Every file in this repository is **generated** from avva's product
repository, which is private (`scripts/render-advisor-repo.mjs`; sources of truth
`shared/standing-advisor.ts`, `shared/advisor-hook.ts` and
`shared/studio-plugin.ts`). Do not edit files here by hand — the first
version of this plugin was a hand-kept copy and it drifted 19% from its
source before anyone noticed. Rerun the generator there and push.
