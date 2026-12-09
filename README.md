# Support Agent Escalation & Structured Handoff Console (Concept for Netomi)

> Unofficial concept by Khushboo Malik for Netomi.

I was looking at how Netomi balances automated ticket deflection with human escalation, and noticed how hard it is to tune confidence and refund thresholds without hurting CSAT or passing messy context to agents. So I built a small calibration console that previews routing changes across sample tickets and generates a verified 3-line handoff brief.

## Live Demo
https://khushboo-malik.github.io/netomi-agent-handoff-inspector/

## What it demonstrates
- Interactive sliders for confidence threshold, auto-refund cap, and VIP/chargeback overrides
- Live deflection vs. escalation impact preview across realistic enterprise tickets
- Auto-generated 3-line human-agent handoff brief with verified facts and policy citations