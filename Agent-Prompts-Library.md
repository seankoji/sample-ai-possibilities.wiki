# Appendix: Agent Prompts Library

URL: https://catalog.us-east-1.prod.workshops.aws/event/dashboard/en-US/workshop/agent-prompts

This section contains the full system prompts for all sample teams. Use these as your starting point — whether you're configuring a Harness or understanding what the sample code does.

Each prompt follows the same proven structure:

1. **Identity and role** — who the agent is and what it does
2. **Tactical instructions** — position-specific behavior
3. **Available commands** — the full command reference
4. **Field coordinates** — spatial awareness
5. **Response format** — exact JSON schema expected

All prompts share the same command reference and response format. The only difference between teams is the Role section — that's where the strategy lives.

| Team | Strategy | Risk Level |
|---|---|---|
| ⚖️ Balanced | Solid all-round play. GK stays deep, defender holds shape, midfielder links, forwards attack. | Low |
| 🔥 Aggressive | All-out attack. GK pushes to midfield, defender joins attacks, everyone shoots from distance. | High |
| 🛡️ Defensive | Park the bus. Everyone stays deep, forwards track back, minimal attacking. | Low |

Start with Balanced for your first deployment. Once you've played a match, try Aggressive or Defensive to see how different strategies perform — or mix and match prompts from different teams to create your own hybrid.

## Sections

- [Balanced Team Prompts](Agent-Prompts-Balanced-Team.md)
- [Aggressive Team Prompts](Agent-Prompts-Aggressive-Team.md)
- [Defensive Team Prompts](Agent-Prompts-Defensive-Team.md)
