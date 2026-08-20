# Cleanup

URL: https://catalog.us-east-1.prod.workshops.aws/event/dashboard/en-US/workshop/teardown

## Clean Up Your Resources

Using a workshop-provided AWS account? Your account will be automatically cleaned up after the event ends. You can skip this page.

If you used your own AWS account for this workshop, follow the steps below to remove all resources and avoid ongoing charges.

All commands in this workshop assume you're in the `agentic-football-sample-agents` directory. If you get a "file not found" error, run `cd ~/sample-ai-possibilities/agentic-football-sample-agents` to get back.

## Step 1: Delete AgentCore Agents

From each agent team directory, run:

```bash
agentcore destroy
```

Or delete agents individually from the Amazon Bedrock console → AgentCore → Runtime — select each agent and choose Delete.

## Step 2: Delete the MCP Gateway (Gateway team only)

If you deployed the Gateway team:

1. Open the AgentCore console → Gateways
2. Click on `afwc-tactical-tools`
3. Delete all 4 targets first, then delete the gateway

## Step 3: Delete Lambda Functions (Gateway team only)

Open the Lambda console and delete these functions:

- `afwc-gateway-tool-calculate-pass-options`
- `afwc-gateway-tool-evaluate-shot`
- `afwc-gateway-tool-find-open-space`
- `afwc-gateway-tool-get-defensive-assignment`

## Step 4: Delete the Memory Resource (Memory team only)

If you deployed the Memory team:

1. Open the AgentCore console → Memory
2. Select `AITeamMatchMemory` and choose Delete

## Step 5: Clean Up IAM Roles

The deploy scripts created these IAM roles. Delete them from the IAM console → Roles:

- `afwc-gateway-tool-lambda-role` (Gateway Lambda execution role)
- `AfwcGatewayExecutionRole` (Gateway service role)
- Any roles starting with `AmazonBedrockAgentCoreSDKRuntime-` (agent execution roles)

## Step 6: Verify

Go to the AgentCore console → Runtime. You should see no agents listed. Check Gateways and Memory — both should be empty.
