# ⚡ Async Callable Flows

> Part of [[ACE Session Hub]] · Test it with [[Postman & Testing]] · Uses [[Sample Message]]
> Related: [[Callable Flows]]

Same concept as [[Callable Flows]], but the caller **does not wait**. It fires the invocation and immediately continues. The response comes back later in a completely separate flow.

---

## When to Use This

- Long-running background jobs
- Fire-and-forget notifications
- Parallel processing (kick off multiple async flows at once)
- When you want to return an HTTP 200 immediately, before the work is done

---

## The Two Nodes

| Node                        | Role                                                              |
| --------------------------- | ----------------------------------------------------------------- |
| `CallableFlowAsyncInvoke`   | Fires and forgets — doesn't wait                                  |
| `CallableFlowAsyncResponse` | Receives the result in a separate flow, matched by correlation ID |

---

## What We Built

### Setting the Target (Same Pattern as Sync)

```sql
CREATE COMPUTE MODULE AsyncCallableFlows_Callable_Set_Params
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        SET OutputLocalEnvironment.Environment = Environment;

        SET OutputLocalEnvironment.Destination.CallableFlow.Invoke
            .targetApplication = SQL.ApplicationLabel;

        IF InputRoot.XMLNSC.OrderRequest.Header.Channel = 'ONLINE' THEN
            SET OutputLocalEnvironment.Destination.CallableFlow.Invoke
                .targetEndpointName = 'online';

        ELSEIF InputRoot.XMLNSC.OrderRequest.Header.Channel = 'OFFLINE' THEN
            SET OutputLocalEnvironment.Destination.CallableFlow.Invoke
                .targetEndpointName = 'offline';
        END IF;

        RETURN TRUE;
    END;
END MODULE;
```

> The ESQL is identical to the sync version — the difference is **which node** you wire it into (`CallableFlowAsyncInvoke` instead of `CallableFlowInvoke`).

---

## How the Flow Looks

```
HTTP Input
    │
    ▼
[Compute: Set Params]
    │
    ▼
[CallableFlowAsyncInvoke]  ← fires and moves on immediately
    │
    ▼
[HTTP Reply]  ← returns 200 BEFORE the called flow finishes


    (Meanwhile, in a separate flow...)

[CallableFlowAsyncResponse]  ← receives result when done
    │
    ▼
[Process result...]
```

---

## Sync vs Async — When to Choose

|                                 | [[Callable Flows]] (Sync)         | Async Callable Flows            |
| ------------------------------- | --------------------------------- | ------------------------------- |
| Caller waits?                   | ✅ Yes                            | ❌ No                           |
| Response available immediately? | ✅ Yes                            | ❌ Comes back later             |
| HTTP reply with result?         | ✅ Yes                            | Needs separate response flow    |
| Use for                         | Short operations, need result now | Long jobs, fire-and-forget      |
| Correlation needed?             | ❌                                | ✅ ACE handles it automatically |

---

## Correlation ID

ACE auto-generates a correlation ID when `AsyncInvoke` fires. The `AsyncResponse` node uses this ID to match the reply to the original request. You don't manage this manually — it's handled by the runtime.

---

## Things to Remember

- The `AsyncCallableFlowResponse` flow must be deployed to receive callbacks.
- Don't expect `OutputRoot` from the called flow to be available in the caller — the caller is long gone.
- If the called flow fails, the error lands in the `AsyncResponse` flow, not back in the original caller.

---

## Related

- [[Callable Flows]] — sync version, caller waits for the response
- [[Error Handling]] — errors in async flows need their own catch paths in the response flow
- [[Postman & Testing]] — test async flows by checking the response flow logs, not the immediate HTTP reply
