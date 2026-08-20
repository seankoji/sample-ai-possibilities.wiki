# Deploy to AWS

URL: https://catalog.us-east-1.prod.workshops.aws/event/dashboard/en-US/workshop/5-create-your-team/deploy-to-aws

*(Mac Local Machine path — tabs also available for Windows Local Machine, Harness, CloudShell, Console)*

This is the moment. Your agents are about to go live. Once deployed, they'll be running on Amazon Bedrock AgentCore, ready to receive game state and make real-time decisions on the pitch.

All commands below assume you're in the `agentic-football-sample-agents` directory. If you get a "file not found" error, run `cd ~/sample-ai-possibilities/agentic-football-sample-agents` to get back.

The `deploy-all.sh` script automates the entire deployment process for all 5 agents. Every sample team includes this script, so the steps below work regardless of which team you choose to deploy.

## What the Script Does

For each agent, the script:

1. **Stages the code**: creates a `_build/<agent>/` directory with the agent's `src/main.py`, shared `lib/`, and `requirements.txt`
2. **Generates the config**: fills in your AWS account ID and region into `.bedrock_agentcore.yaml` from the template
3. **Deploys to AgentCore**: runs `agentcore deploy` which packages your code, uploads it, and creates (or updates) an AgentCore Runtime
4. **Cleans up**: removes the `_build/` directory when done

The script also handles IAM role creation automatically via the `execution_role_auto_create: true` setting in each agent's config.

## Deploy All 5 Agents

Make sure you're in the `agentic-football-sample-agents` directory, then navigate to the team folder and run the script:

```bash
cd ai-team-strands-balanced
./deploy-all.sh
```

Make sure your AWS credentials are valid before running. The script will check for `agentcore`, `aws`, and `rsync` as prerequisites.

## Deploy a Single Agent

To deploy (or redeploy) just one agent:

```bash
./deploy-all.sh ai-gk
```

## Understanding the Output

The script shows progress for each agent. Here's what to look for:

Prerequisites check:

```
Checking prerequisites...
agentcore CLI: OK
rsync: OK
aws CLI: OK
AWS Account: 123456789012
AWS Region: us-east-1
```

Per-agent deployment:

```
==========================================
Deploying: ai-gk
==========================================
Deploying from: /path/_build/ai-gk
✅ ai-gk: DEPLOYED
```

Summary:

```
==========================================
Deployment Summary
==========================================
Deployed: ai-gk ai-def ai-mid ai-fwd1 ai-fwd2
Failed: none
Account: 123456789012
Region: us-east-1

All agents deployed successfully.
```

## Get Your Agent ARNs

After deployment, go to the Amazon Bedrock console → AgentCore → Runtime and click on each agent to copy its Runtime ARN.

Save these ARNs. You'll need all 5 ARNs in the next phase to connect your agents to the match server.

You've deployed the balanced team, a solid starting point. But solid doesn't win tournaments. To compete, you'll need to iterate on your system prompts, tune your strategies, and test against different opponents.

Your agents are live. Time to get them on the pitch — head to Phase 2 to assemble your squad and register your 5 ARNs in the Player Portal (My Team page) to play your first match.
