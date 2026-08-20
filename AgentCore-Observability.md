# AgentCore Observability

URL: https://catalog.us-east-1.prod.workshops.aws/event/dashboard/en-US/workshop/8-supercharge/2-agentcore-features/observability

Your agents are making decisions every tick — positioning, passing, shooting, marking. But right now, you're watching the match like a fan in the stands. You can see what happened, but not why. Why did your defender leave the striker unmarked? Why did the midfielder ignore an open teammate? AgentCore Observability puts you in the dugout with a tablet — full visibility into what every player was thinking, how long each decision took, and where things went sideways.

The good news: observability is already enabled for all sample agents. Every `.bedrock_agentcore.yaml` includes `observability: enabled: true`, and every `requirements.txt` includes `aws-opentelemetry-distro`. You don't need to deploy anything new. Just open CloudWatch and start exploring.

## What's Already Collected

Here's the good part. You don't need to instrument anything. AgentCore automatically collects the following for every agent invocation:

| Data | What it shows |
|---|---|
| Session metrics | Invocation count, latency, errors, throttles per agent |
| Traces | Full execution path of each request — from game state input to command output |
| Spans | Individual operations within a trace (LLM call, tool invocation, memory retrieval) |
| Application logs | Runtime errors, agent startup, fallback activations |

If you deployed Memory or Gateway agents, you'll also see:

- **Memory spans** — `CreateEvent`, `ListEvents`, `RetrieveMemoryRecords` calls with latency
- **Gateway spans** — Tool invocations (`calculate_pass_options`, `evaluate_shot`, etc.) with per-tool latency

## Step 1: Enable CloudWatch Transaction Search

This is a one-time setup. Transaction Search enables trace and span visualization in CloudWatch. After enabling, it can take up to ten minutes for spans to become available.

1. Open the Amazon CloudWatch console
2. In the left navigation pane, under Setup, choose Settings
3. Select the Account tab, then choose the X-Ray traces tab
4. In the Transaction Search section, choose View settings
5. On the page that opens, choose Edit
6. Choose Enable Transaction Search
7. Select "For X-Ray users" and set the indexing percentage (1% is free)
8. Choose Save — wait until "Ingest OpenTelemetry spans" shows Enabled

If Transaction Search is already enabled (it may be from the workshop CloudFormation stack), you can skip this step.

## Step 2: View the GenAI Observability Dashboard

1. Open the GenAI Observability dashboard
2. Choose the Bedrock AgentCore tab
3. In the Agents View, you'll see all your deployed agents with key metrics:
   - **Invocation count**: how many times each agent was called
   - **Average latency**: how long each agent takes to respond
   - **Error rate**: percentage of failed invocations
   - **Token usage**: LLM input/output tokens per invocation

Metrics appear after your agents have been invoked at least once. Play a match first, then come back to see the data.

## Step 3: Investigate a Trace

Traces show the full execution path of a single agent invocation — from receiving the game state to returning a command.

1. In the CloudWatch console, choose Transaction Search from the left navigation
2. Navigate to `/aws/spans/default`
3. Filter by service name or agent name
4. Choose a trace to view the detailed execution graph and timeline

Detailed spans (LLM calls, tool invocations, memory operations) appear after real match invocations. Sandbox tests may only show 1-2 basic invocation spans. Play a match first to see the full trace waterfall.

After a match, you'll see traces with spans like these:

```
Agent Invocation (total: ~800ms)
├── State Summarization (~5ms)
├── LLM Call - Nova Micro (~700ms)
└── Response Parsing (~2ms)
```

For a memory agent, you'll see additional spans:

```
Agent Invocation (total: ~1200ms)
├── Memory Retrieval - ListEvents (~150ms)
├── State Summarization (~5ms)
├── LLM Call - Nova Micro (~800ms)
├── Response Parsing (~2ms)
└── Memory Store - CreateEvent (~100ms)
```

For a gateway agent, tool calls appear as spans:

```
Agent Invocation (total: ~2000ms)
├── State Summarization (~5ms)
├── LLM Call - Nova Micro (~500ms)
├── Gateway Tool - calculate_pass_options (~200ms)
├── LLM Call - Nova Micro (~400ms)
└── Response Parsing (~2ms)
```

## Step 4: Check Agent Logs

Logs are useful for debugging specific errors — like why an agent returned a fallback command instead of an LLM response.

1. Open the CloudWatch console
2. In the left navigation pane, expand Logs and choose Log groups
3. Use the search field to find the log group for your agent. AgentCore creates log groups following this naming pattern:

Runtime logs (stdout/stderr output and OTEL structured data):

- Location: `/aws/bedrock-agentcore/runtimes/<agentRuntimeName>-DEFAULT`
- Contains: Runtime errors, application logs, debugging statements (e.g., `print()` and `logging.info()` output), OTEL execution details, error tracking, and performance data
- Automatic: No additional code required — generated by ADOT instrumentation
- Bonus: Includes correlation IDs linking logs to relevant traces

Search for `/aws/bedrock-agentcore/runtimes/` in the Log groups search field to find all your agent log groups at once.

Common things to look for:

| Log pattern | What it means |
|---|---|
| `LLM parse failed, using fallback` | The LLM returned invalid JSON — the agent fell back to rule-based commands |
| `agent error` | An unhandled exception occurred during invocation |
| `AccessDeniedException` | Missing IAM permissions (e.g., Memory or Gateway access) |
| `Timeout` | The agent took too long — the match server moved on without waiting |

You're all set. Use these observability tools during matches to debug bad decisions, spot timeouts, and understand how your agents think. The more matches you play, the more data you'll have to work with.
