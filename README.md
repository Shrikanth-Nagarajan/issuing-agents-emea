# Agent cards for the UK and Europe

A concept prototype exploring how card issuing for AI agents changes in the UK and EEA.

- **Prototype:** https://shrikanth-nagarajan.github.io/issuing-agents-emea/
- **One-page brief:** https://shrikanth-nagarajan.github.io/issuing-agents-emea/brief.html

Give an agent a card, set its mandate, and send it purchases. Each decision runs through authentication (SCA), spending controls and the platform's real-time webhook, and explains what happened at each step. It includes a UK and EEA switch, a simple interchange model and a 90-day launch plan.

Built by Shri Nagarajan with Claude Code. Not affiliated with Stripe. Field names follow Stripe's public Issuing docs; merchants, amounts and exchange rates are made up. SCA and interchange notes are my reading of PSD2, the UK SCA-RTS and the Interchange Fee Regulation, and would need checking with compliance.

No build step. Two static HTML files with no external dependencies.
