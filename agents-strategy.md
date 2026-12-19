There are a lot of assumptions about AI capability trajectories baked into the design on this, and I hold many of those assumptions with not a great deal of confidence, so this will have to change and adapt as the future unfolds.

# Time Distribution
Agent time will be spent collaborating and writing code, human time will be spent iteratively refining specs, prompts, tools, and layers of verification, etc. 

# Spec & Tasks
Have a High Level Spec, outlining the vision, the goals that guide code creation, and core requirements. Mark long term pie in the sky features as speculative.

The purpose here is to communicate design intent to the agent, so that that intent can guide the agent's navigation of smaller choices and trade-offs.

To guide agents directly working on the tasks that make up a specific feature, create a more detailed Spec for that given feature, describing at a high level:
- Architecture & Interface
- Goals
- Requirements
- Future additions

Then, create notes describing tasks under a /tasks folder (or some other structure?) These get referenced in prompts instructing agents to read a given task file and execute on it. This way, downstream agents that might review or analyze a given chunk of work can have the same task note that the agent attempting the work does, rather than that getting lost in a prompt. Maybe consider if saving Agent chatlogs would provide additional useful context downstream.

For some tasks, R/G TDD tests will be collaboratively developed beforehand to rigorously establish the criteria of success.

# Verification
*Architecture*
1. Consider breaking a monorepo into libraries with strictly defined interfaces with malli static analysis on inputs and outputs
2. Polylith is too overkill for now, but it's worth reading and thinking more about: https://polylith.gitbook.io/polylith
	- `poly check` can allow us to check if any namespace is using anything outside of a defined interface from another namespace! We can use this to architect the overall interfaces between modular components in our monorepo.
	- Might be overkill? Need to do more research and thinking here.
		- Lots of boilerplate.
3. How do we reduce the scope for nuance and complex judgement in code architecture?
	- Maybe reduce laziness?
	- Forcing through analysis namespace qualified keys to avoid the potential for collisions?
	- Any use of state (atoms, agents, etc) must be discussed with the human in the loop?
		- Can we enforce a ban through static analysis and then describe exceptions?
			- Maybe a state namespace exception?
	- Any use of macros must be discussed with the human in the loop?
		- Enforce a ban, describe exceptions?
	- Avoid `core.async`?

*Deterministic Static Analysis*
Linting can perform much more advanced analysis of my codebase through static analysis than I would naively assume.
1.  Linting & Custom Lint Rules enforcing code standards
	- CLJ Kondo 
2. Custom static analysis hooks in clj-kondo can ban functions and patterns and provide custom error messages an agent can respond to.
3. You can use clj-kondo's analysis data to produce a graph of namespace connections, var definitions, and var usage. You could build a separate babashka or Clojure script that provides verification that explicit constraints on the repo based on that data aren't broken.
4. Use Malli with CLJ Kondo to check schema compliance statically!
	- You can use `:malli/schema` with `malli.clj-kondo` to export schemas into `.clj-kondo` type definitions, to get static type checks on function calls and return values at speed.
5. Splint Linter: https://github.com/NoahTheDuke/splint
	- Designed for easy modification.
	- Can enforce trivial idioms like catching using a `do` inside a `when`, or raw java string interop instead of clojure.string.

*Deterministic Runtime Analysis*
1. Runtime Malli
2. Eastwood: https://github.com/jonase/eastwood
	- Uses `tools.analyzer` to avoid false positives & negatives. 
	- Can do macro static analysis.
	- Designed for catching bugs over following code conventions. 
	- Heavy on performance, more a CI tool. Maybe run on specific reviews?
	- Can be run inside a REPL (by an agent)
3. Tests!
	- Focus on behavioral tests and end to end tests! These tests shouldn't constrict the state space the agent explores for internal implementation code, and they check across the whole lifecycle of a user's request into the library
	- Fuzzing and property testing! Write or use a great fuzzer and property tester, and use it to check for edge cases, check Poteto's work on this.
	- Shadow-CLJS :browser test integrated with playwright?
4. Runtime performance logging with useful feedback for agents?
5. warn-on-reflection, warn-on-boxed-math.

*Probabilistic Agent-Level Verification*
1. Extend the agent's capabilities & feedback to enable autonomous verification the agent can immediately act on. REPL access, browser access, test feedback, performance evaluation tools, etc. This might be partially bespoke per repo.
2. Encode repeatable verification processes for agents into skills and scripts.
3. Have a separate template for a judge agent, ensure it has the context (say, through separate task notes) to assess work against intent.
	- Have separate models from separate providers act as adversarial judges for greater coverage.

*Human Verification*
1. Have the agent send me output, or screenshots, or videos, or something, of a completed feature.

# Skills? Agent.md?
https://github.com/cursor/plugins/blob/main/pstack/skills/blast-radius/SKILL.md
Minimal skills and a minimal agent.md for now.
# Security
I don't want agents to prompt me for every possible command, so I'm planning to rely on `seatbelt` to restrict the agent to commands within the local project folder.
In `agy`:
- proceed-in-sandbox
- enableTerminalSandbox:true

What this doesn't secure is adversarial prompt injection that leads to secrets being pilfered via outbound network calls. Depending on the work this might mean accepting that trade-off, or shifting to a cloud LLM env or hosted VM and accepting the ergonomics trade-offs 
