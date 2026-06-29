# 📞 Callable Flows

> Part of [[ACE Session Hub]] · Test it with [[Postman & Testing]] · Uses [[Sample Message]]
> Related: [[Async Callable Flows]] · [[Subflow]]

Callable Flows let one flow **invoke another flow** by name — synchronously. The caller waits for the response before continuing. It's how you build modular, reusable services in ACE without hardwiring message queues.

---

## The Three Nodes

| Node                 | Role                                            |
| -------------------- | ----------------------------------------------- |
| `CallableFlowInvoke` | The caller — invokes a named endpoint and waits |
| `CallableInput`      | The entry point in the called flow              |
| `CallableReply`      | Returns the response back to the caller         |

---

## What We Built — Route to ONLINE or OFFLINE Flow

Based on `Header.Channel`, the main flow decides which callable flow to invoke.

### Step 1 — Set the Routing Target in a Compute Node

```sql
CREATE COMPUTE MODULE CallableFlows_Callable_Set_Params
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        -- Pass Environment downstream
        SET OutputLocalEnvironment.Environment = Environment;

        -- Target the same application
        SET OutputLocalEnvironment.Destination.CallableFlow.Invoke
            .targetApplication = SQL.ApplicationLabel;

        -- Choose endpoint by channel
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

> `SQL.ApplicationLabel` is a built-in that returns the current application's name — no hardcoding needed.

---

### Step 2 — The Called Flows

**CallableFlow_1** handles `ONLINE` orders:

```sql
CREATE COMPUTE MODULE CallableFlow_1_Set_OrderType
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        CALL CopyEntireMessage();
        SET OutputRoot.XMLNSC.OrderRequest.Order.OrderType = 'Online';
        RETURN TRUE;
    END;
END MODULE;
```

**CallableFlow_2** handles `OFFLINE` orders:

```sql
CREATE COMPUTE MODULE CallableFlow_2_Set_Order
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        CALL CopyEntireMessage();
        SET OutputRoot.XMLNSC.OrderRequest.Order.OrderType = 'Offline';
        RETURN TRUE;
    END;
END MODULE;
```

> Each flow stamps `OrderType` with the appropriate value, then returns via `CallableReply`.

---

## How the Flow Looks

```
HTTP Input
    │
    ▼
[Compute: Set Params]  ← sets targetEndpointName
    │
    ▼
[CallableFlowInvoke]   ← blocks here, waiting
    │
    │  (calls the matching CallableInput by endpoint name)
    │
    ├──▶ CallableFlow_1 (ONLINE)
    │        └──▶ [Compute: Set OrderType='Online'] → [CallableReply]
    │
    └──▶ CallableFlow_2 (OFFLINE)
             └──▶ [Compute: Set OrderType='Offline'] → [CallableReply]
    │
    ▼
[HTTP Reply]  ← receives the response from whichever flow ran
```

---

## Key Properties on CallableFlowInvoke

| Property             | What it does                                |
| -------------------- | ------------------------------------------- |
| `targetApplication`  | Which ACE application hosts the called flow |
| `targetEndpointName` | Which `CallableInput` node to invoke        |

Both can be set dynamically via `OutputLocalEnvironment` (as shown above) or statically in the node's properties panel.

---

## Things to Remember

- The caller **blocks** until `CallableReply` fires — this is synchronous.
- Use `SQL.ApplicationLabel` to avoid hardcoding your app name.
- The `CallableInput` node's endpoint name must exactly match what you set in `targetEndpointName`.
- Environment is shared between caller and called flow.

---

## Related

- [[Async Callable Flows]] — when you don't want to wait for the response
- [[Subflow]] — lighter-weight alternative when staying in the same application
- [[Routing Nodes]] — use before the invoke node to decide which endpoint to call
