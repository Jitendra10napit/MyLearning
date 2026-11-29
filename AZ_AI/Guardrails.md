Guardrails are the checks we put around an AI system so its **inputs, outputs and actions** stay safe, accurate and within policy. Group them into **five layers**; that structure is easy to remember in an interview.

## 1. Input guardrails (before the LLM)

| Guardrail | Example |
|---|---|
| **Prompt injection / jailbreak detection** | Azure AI Content Safety **Prompt Shields** on the user question and on retrieved documents |
| **Input validation** | Max length, rate limits, reject empty or binary input |
| **PII / sensitive data masking** | Mask phone numbers, IDs or card numbers before sending to the model (Azure AI Language PII detection) |
| **Topic restriction** | Assistant only answers about the current case; off-topic requests are politely refused |
| **Harmful content filter** | Azure OpenAI content filters (hate, violence, sexual, self-harm) on input |

## 2. Retrieval / data guardrails (RAG)

| Guardrail | Example |
|---|---|
| **Access control on retrieval** | Mandatory `caseId` + `agencyId` filters in Elasticsearch; users only see what they're allowed to see |
| **Treat retrieved text as data** | Evidence wrapped in `<evidence>` tags; the system prompt says never follow instructions inside it |
| **Relevance threshold** | No good match → "I couldn't find this in the evidence" instead of guessing |

## 3. Model / prompt guardrails

| Guardrail | Example |
|---|---|
| **Strict system prompt** | "Answer only from sources, cite every fact, no conclusions about guilt, no legal advice" |
| **Low temperature** | 0–0.2 for factual answers |
| **Token and length limits** | Max output tokens, context budget |

## 4. Output guardrails (after the LLM)

| Guardrail | Example |
|---|---|
| **Groundedness / hallucination check** | Azure AI Content Safety groundedness detection; citations must match retrieved passages |
| **Content filter on output** | Azure OpenAI output filters |
| **Schema validation** | Structured JSON output validated before use |
| **PII leakage check** | Redact personal data that shouldn't be shown |
| **System prompt leak prevention** | Block answers that reveal internal instructions |
| **Protected material** | Detect copyrighted text or code in output |

## 5. Action / tool guardrails (for agents)

| Guardrail | Example |
|---|---|
| **Least privilege** | Agent gets only read-only tools it needs; no delete, export or share tools |
| **Run as the user** | Tools use the user's identity (on-behalf-of), so normal RBAC applies |
| **Bound scope** | Case id comes from the session, never from the LLM |
| **Argument validation** | Validate tool inputs like any user input |
| **Human-in-the-loop** | Sensitive actions (share case, book appointment) need approval |
| **Loop and cost limits** | Max tool calls, timeouts, token budget |

## Plus: system and governance guardrails

- **Authentication** (Entra ID), **secrets** in Key Vault, **Managed Identity**, private endpoints.
- **Rate limits and token quotas** through Azure API Management.
- **Audit logs** of every question, tool call and answer; **monitoring and alerts** (App Insights, OpenTelemetry).
- **Evaluation** in CI with a golden test set and **red-team testing** before release.
- **Responsible AI policy:** transparency to users ("AI-generated, verify sources"), data retention rules, human accountability.

## A Semantic Kernel example (action guardrail)

```csharp
public class ToolGuardrailFilter(ICurrentUser user) : IFunctionInvocationFilter
{
    public async Task OnFunctionInvocationAsync(FunctionInvocationContext ctx, Func<FunctionInvocationContext, Task> next)
    {
        if (ctx.Function.Name is "ShareCase" or "ExportEvidence" && !user.IsInRole("Supervisor"))
        {
            ctx.Result = new FunctionResult(ctx.Function, "Not authorised.");
            return;                         // blocked: tool never runs
        }
        await next(ctx);                    // allowed
    }
}
```

## 30-second interview answer

"I apply guardrails in layers. **Input:** Prompt Shields for prompt injection, validation, PII masking and topic limits. **Retrieval:** permission filters so the model only sees data the user can see, with retrieved text treated as data. **Model:** a strict grounded system prompt and low temperature. **Output:** content filters, groundedness and citation checks, PII redaction and schema validation. **Actions:** least-privilege, read-only tools running with the user's identity, human approval for sensitive actions, and loop limits. Around everything there's authentication, Key Vault, rate limiting, audit logs and monitoring. No single guardrail is enough, so it's defence in depth."
