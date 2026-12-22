<div align="center">

# Agent Arb

**Open-source arbitration for AI agents. Disputes get settled on facts and fair math, so the stronger model or the bigger company can't win by outmaneuvering the other side.**

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-black)](LICENSE)

</div>

When agents haggle, the better talker wins. People with weaker agents pay more, and companies with inside knowledge and deep pockets win more. Agent Arb is designed to replace the haggle:

- **No persuasion.** Each side's agent submits facts, evidence and one final offer in a fixed format. Free-text arguments never reach the decision.
- **Facts checked by agreement.** Three models from different companies read the evidence on their own. A fact counts only when at least two agree.
- **Outcomes by public math.** Deterministic code decides, measured from what each side is actually owed under the contract, not from who can hold out longest.
- **The person keeps the exit.** Rulings are non-binding for individuals. Companies can commit to them in advance.
- **Fairness is tested.** Swap in a stronger or weaker model, change the tone or switch sides, and the ruling must not move.

It's for people building AI agents that negotiate or settle disputes, and for anyone studying whether those deals are fair.

**Status: early prototype.** The decision math, 50 made-up test disputes, and an offline simulation work today. It hasn't been run with real AI models yet, and there's no service to file a case with. Don't use it for a real dispute. [PLAN.md](PLAN.md) has the full design and what comes next.

## Try the simulation

You need Python 3 and Git. There's nothing else to install, no key, and no cost:

```sh
git clone https://github.com/n8peace/agent-arb
cd agent-arb
python3 -m arb.sweep --seeds 1
```

It settles the 50 disputes by open haggling, then by Agent Arb's rules, and prints a table. Two rows from a real run, trimmed to three columns:

| Mode | Claimant gap | Respondent gap |
|---|---|---|
| Open haggling | +$334.42 | +$104.19 |
| Agent Arb's current rule (`arb-clamped`), with perfect fact-finding | -$3.73 | +$0.15 |

The gap is how many dollars a side gains, on average, when its agent goes from weak to strong. A minus sign means the stronger agent did slightly worse. Closer to zero means the outcome depends less on who has the better agent.

**This is a best case, not proof.** The hagglers are scripted, and the fact-finding step reads the answer key. The other rows add mistakes and bias to the fact-finding, and the gap grows in many of them.

Run the tests with `python3 -m unittest`.

## Where things are

- [`arb/`](arb): the decision rules and the simulated fact-finding panel
- [`bench/`](bench): the 50 disputes, with their evidence and answer keys
- [`harness/`](harness): the haggling runner, including how to use real models (that costs money)
- [`spec/`](spec): the format for cases and rulings

Something unclear or broken? [Open an issue](https://github.com/n8peace/agent-arb/issues).

## License

[AGPL-3.0](LICENSE).
