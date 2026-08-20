# Phase 1: Build Your Team

URL: https://catalog.us-east-1.prod.workshops.aws/event/dashboard/en-US/workshop/5-create-your-team

Every great football team starts somewhere. Yours starts here — with code, creativity, and a bit of competitive fire.

In this phase, you'll go from zero to a fully deployed AI football squad. You'll design your agents' strategies, deploy them to Amazon Bedrock AgentCore, and get them ready for the pitch — all with the help of agentic coding tools like Kiro to keep you moving fast.

By the end, your 5 AI players will be live on AWS and ready to compete. And the workflow you learn here — design, test, deploy, iterate — is the same one you'd use to ship agents for any use case back at work.

## Choose Your Path

There are four ways to complete this phase (tabs on each page in this section): **Mac Local Machine**, **Windows Local Machine (Beta)**, **Harness**, **CloudShell**. Pick the one that fits your style — you'll follow it through the next few pages. *(This capture follows the Mac Local Machine path.)*

**Mac Local Machine** — Full developer experience. Clone the sample agent code, explore it in your IDE, test locally, and deploy via CLI. Uses bash commands and Unix-style paths throughout.

Best for: Developers on macOS or Linux who want full control and want to understand how the agents work under the hood.

💡 Using Kiro? Make sure Kiro is installed and connected to your workshop AWS account before starting this path. Kiro will help you clone the repo, understand the code, test agents, and deploy, all from one place.

You can switch paths later, but it's easiest to pick one now and stick with it.

## How It Works

Your agents are the only components you build and deploy. Everything else — the match server, match orchestration, the Player Portal — is managed centrally by the workshop infrastructure.

Each team has 5 players, and each player is controlled by its own agent deployed to AgentCore. You deploy 5 agents to AgentCore in your AWS account — one per player.

During a match, the Agent Loop calls each of your 5 agents periodically with the current game state (ball position, all players' positions, score, time). Each agent decides what its player should do and returns a football command. The match server then applies those commands.

```
MANAGED BY WORKSHOP                          YOUR AWS ACCOUNT
Player Portal                                 Amazon Bedrock AgentCore
  Register teams, start matches,                Agent 1, Agent 2, Agent 3,
  watch live games                              Agent 4, Agent 5
Match Server
  Physics engine, game rules, game state
Agent Loop
  Sends game state, collects commands  ←→  Game State ↔ Football Commands
```

## What's Next?

- [Get the Sample Agents](Get-the-Sample-Agents.md)
- Set Up and Test
- Deploy to AWS
