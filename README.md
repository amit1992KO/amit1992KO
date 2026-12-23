

I work on how AI can become a reliable, accountable part of how people and organizations
work: keeping context where it belongs, holding agents to the goal they were given, and
recording what actually happened rather than what was assumed.

Most of what is here started as a problem in my own work and turned into a tool once the
workaround stopped being enough. These projects are built with AI coding agents, mainly
Claude Code and Codex, as working partners. How to make that kind of work dependable is
the subject of the two flagship projects below.

---

### Selected built projects

#### [Agent Quality Skills](https://github.com/amit1992KO/agent-quality-skills): from a business goal to proof that an AI agent helped

An agent's test score went up. Is that progress or luck? Did something that worked yesterday
break? And will it help the business at all? These six skills for Claude Code and Codex work
through those questions with you, in plain words.

- A business goal becomes checks for the agent, plus the limits it must never break.
- Two versions are compared on the same cases, and a better average can't hide a group that
  got worse.
- A trial is planned before it starts. Then the tool says whether the business number moved,
  and whether the agent was the likely cause.

"Can't tell yet" is one of its answers, and simulations show how often each verdict is wrong.
The worked examples use invented businesses, so there is no published result from a live one
yet. Version 0.2, MIT.

#### [Counterfoil](https://github.com/amit1992KO/counterfoil): project continuity and context provenance for AI coding sessions

It started as an operational problem. I was working for several clients at once on the same
Claude and Codex subscriptions. Each client needed its own context, and nothing from one
client could be allowed to leak into another client's sessions. The tools treated every
session as standalone, so keeping those boundaries was manual and easy to get wrong.

That requirement turned into a broader question: how do you keep AI work continuous across
disposable sessions, know exactly what context a model was given, and make sure the work
ends in a checked state rather than whenever the model stops?

- Each project keeps one durable runtime; every Claude Code, Codex or Gemini CLI launch is a
  temporary invocation inside it.
- Every launch gets a receipt: the exact bytes the model was supplied, and what was left out.
- Nothing starts by accident, and finishing goes through a checked integration step.

It is careful about what it does not claim. A receipt proves what was supplied, not that the
model read it, and project separation is local bookkeeping on a trusted machine, not
isolation at the provider level. Version 0.8, built and used by one person, on macOS.

#### [Squad OS](https://github.com/amit1992KO/squad-os): agent teams derived from a goal and held to evidence

Most agent frameworks ship a fixed cast of planner, coder and reviewer, whatever the goal.
Squad OS ships no roles. You state a measurable goal, and it derives the roles that goal
needs, gives each one a file scope and a done-signal, and checks each done-signal against
evidence before calling the work finished.

The same squad exports to Claude Code, Codex, Hermes Agent and OpenClaw. Every boundary is
labelled as mechanically enforced, sandbox-enforced or instruction-only, so it is clear
which rules a provider actually blocks and which a role is only told. Version 1.2, a
Claude Code plugin, MIT.

#### [GWS OS](https://github.com/amit1992KO/gws-os): an assistant that earns autonomy

An email and calendar assistant across several Google Workspace accounts that starts by
observing and earns more autonomy per contact and per action type, from suggesting to
drafting to acting. It keeps file-based memory of people and patterns, and it never sends
without confirmation. An early experiment from March 2026.

#### [CheekyShopifyops](https://github.com/amit1992KO/CheekyShopifyops): applied AI for Shopify merchants

Plain-language Claude skills for running a Shopify store: catalog, inventory, orders,
customers, promotions and a weekly brief. Written for store owners rather than developers.
Every change to the store is previewed first and comes with a way to undo it.

---

### Research and perspectives

#### [Knowledge That Moves](https://github.com/amit1992KO/knowledge-that-moves)

An independent essay and draft specification around one question: *what if the relevant
person had received this knowledge earlier?* It argues that today's AI knowledge tools
inherit permissions as a filter on retrieval rather than routing knowledge to the people it
is relevant to, and works out what an organization would need to record for that question
to be answerable at all, including where the evidence runs out. This is conceptual work, not
a software product.

---

### Additional projects

- [Conductor Mod](https://github.com/amit1992KO/conductor-mod): a read-only live pane for
  Claude Code sessions that run many subagents, showing progress, workers by model tier,
  workflow phases and context use.
- [Startup Decision Playbook](https://github.com/amit1992KO/startup-decision-playbook):
  five short templates for small teams whose work ships in hours while the decision behind
  it waits a week.
