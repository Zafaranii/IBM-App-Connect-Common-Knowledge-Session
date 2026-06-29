# 🧩 Subflow

> Part of [[ACE Session Hub]] · Test it with [[Postman & Testing]] · Uses [[Sample Message]]
> Used by: [[Callable Flows]]

A Subflow is a `.subflow` file that you embed inline inside another flow. It runs in the **same thread and transaction** as the parent — no overhead, no separate deployment.

Think of it as a function call, but visual.

---

## What We Built — MqOutput Subflow

The `MqOutput.subflow` is a reusable component that stamps a config tag and routes to MQ. Any flow can drop this subflow in and get the same MQ output behaviour.

```sql
CREATE COMPUTE MODULE Subflow_Compute
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        CALL CopyEntireMessage();

        -- Tag the message with how it's being replied
        SET Environment.variables.config = 'Http Reply';
        SET OutputRoot.XMLNSC.OrderRequest.config =
            Environment.variables.config;

        RETURN TRUE;
    END;

    CREATE PROCEDURE CopyEntireMessage() BEGIN
        SET OutputRoot = InputRoot;
    END;
END MODULE;
```

And the MQ-specific config variant:

```sql
CREATE COMPUTE MODULE MqOutput_MqConfigs
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        CALL CopyEntireMessage();
        SET Environment.variables.config = 'Mq Reply';
        SET OutputRoot.XMLNSC.OrderRequest.config =
            Environment.variables.config;
        RETURN TRUE;
    END;
END MODULE;
```

> Two modules, same pattern. One stamps `Http Reply`, the other stamps `Mq Reply`. Swap in whichever you need.

---

## Subflow vs Callable Flow

|                       | Subflow             | [[Callable Flows]]      |
| --------------------- | ------------------- | ----------------------- |
| File type             | `.subflow`          | `.msgflow`              |
| Runs in               | Same thread         | Same or different app   |
| Transaction           | Shared              | Shared (sync)           |
| Overhead              | None (inline)       | Small coordination cost |
| Reusable across apps? | ❌ Same app only    | ✅ Across applications  |
| Use when              | Common output logic | Modular service design  |

---

## Promoted Properties

Subflows support **promoted properties** — you can expose inner node properties to the parent flow, so you don't have to open the subflow to change a queue name or endpoint.

In the toolkit: right-click a property inside the subflow → Promote.

---

## How to Use in a Flow

1. Open your `.msgflow`
2. Palette → expand your project → drag the `.subflow` onto the canvas
3. Wire it up like any other node
4. The subflow's `Input` and `Output` terminals are your connection points

---

## Things to Remember

- A subflow shares `Environment` with its parent — changes inside are visible outside.
- Don't use subflows for things that need to run in parallel — they're sequential and blocking.
- Keep subflows focused on one responsibility (output, logging, standard header enrichment).

---

## Related

- [[Callable Flows]] — for cross-application reuse
- [[Async Callable Flows]] — when you need non-blocking execution
- [[Routing Nodes]] — use FlowOrder to call a subflow multiple times in sequence
