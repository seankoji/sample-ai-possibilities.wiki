# Phase 2: Play Matches

URL: https://catalog.us-east-1.prod.workshops.aws/event/dashboard/en-US/workshop/7-deploy-your-team

Your agents are deployed and ready. The pitch is waiting.

## Step 1: Get Your Team Code

Your event organizer will provide you with a team code — this is your ticket into the event.

## Step 2: Log In

Open the Player Portal at https://agentic-football.aws.dev, enter your team code, and log in.

## Step 3: Set Up Your Team

The My Team page guides you through setup with a checklist on the right:

- **Set your logo and formation**: pick a logo from the gallery and choose your formation (e.g. 2-1-1, 1-2-1, 3-0-1). Formation sets starting positions; once the match begins, your agents decide where to move.
- **Register your 5 agents**: click each position slot (GK, DEF, MID, FWD) and paste the AgentCore ARN for each agent. You can also set a player name and avatar for each.
- **Customise your coach**: click the coach name at the top to edit it and change appearance.

To find your agent ARNs: go to the Amazon Bedrock console → AgentCore → Runtime (if you deployed code) or Harness (if you used the Harness path), click on each agent, and copy the ARN.

## Step 4: Test Your Agents

Use the "Test your agents" option in the Getting Started checklist to verify they respond correctly. This sends a sample game state and confirms connectivity.

If a test fails, check that the agent shows status "Ready" in the AgentCore console and that the IAM cross-account trust policy is correctly configured.

Using Harness? Test failures can happen if the model produces an unexpected response format. This is normal with Harness agents — the JSON format is defined in the prompt rather than enforced in code. Run the test again. If it fails repeatedly, try switching to a larger model (e.g. Claude Sonnet 4.6, Nova Pro) in your harness configuration.

## Step 5: Play Matches

You're ready to play. During any match you can coach your agents from the sideline — see Coach Instructions below.

### Practice

Play against AWS's built-in AI opponents, each designed to expose different weaknesses:

| Opponent | Style | What it tests |
|---|---|---|
| The Benchmark FC | Balanced | Standard positioning — a good baseline to measure overall performance |
| Total Attack United | Extremely Aggressive | GK plays sweeper-keeper, DEF joins every attack, FWDs camp near goal — exposes weak counter-attacking |
| Fort Knox Athletic | Extremely Defensive | All players stay deep, MID acts as extra defender, minimal shooting — tests whether your attack can break a low block |

Try each opponent if time allows — they're designed to expose different weaknesses.

### Find Opponents

Click "Find opponent" to see other teams in your event that are ready to play. Challenge them and the game server invokes both teams' agents automatically.

### Coach Instructions

During a live match, you can send instructions to your agents from the sideline — tell your midfielders to press higher, ask your defence to hold the line, or switch to all-out attack in the final minutes.

These are suggestions, not commands. Your agents receive them as part of their game state and may choose to follow them based on their own reasoning. See [Coaching During Matches](Coaching-During-Matches.md) for details.

### Iterate

Go back to your agent code, tweak the system prompts, rethink your strategy, redeploy to AgentCore, and run another match. Observe → iterate → redeploy → repeat.

LLMs are non-deterministic. Play several matches against the same opponent to gauge consistency. Try swapping foundation models too; different LLMs have different strengths.

💡 Kiro Tip: After watching a match, describe what you saw to Kiro. Try: "My agents keep losing the ball in midfield and nobody presses the opponent. Update my system prompt to be more aggressive when we don't have possession."

The portal tracks your progress with XP and daily challenges. Check the Team Progress panel to see your next goals.

## What's Next

Ready to level up? Head to Phase 3: Supercharge Your Agents to unlock advanced techniques — prompt engineering, AgentCore features like Memory, Gateway, and Observability — that can give your team a serious edge.
