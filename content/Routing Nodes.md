# 🚦 Routing Nodes

> Part of [[ACE Session Hub]] · Test it with [[Postman & Testing]] · Uses [[Sample Message]]

Three nodes that control how messages move through a flow without you having to hardwire connections: **RouteToLabel**, **Label**, and **FlowOrder**.

---

## RouteToLabel + Label

Think of it like a `GOTO` — but the destination is determined at runtime from the message content.

### How It Works

1. A Compute node sets the target label in `OutputLocalEnvironment`
2. The `RouteToLabel` node reads it and jumps to the matching `Label` node

---

### What We Built — Route by Order Value

```sql
CREATE COMPUTE MODULE RoutingNodes_Route_Compute
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        DECLARE v CHARACTER
            FIELDVALUE(InputRoot.XMLNSC.OrderRequest.Order.OrderValue);

        IF v > 50 THEN
            -- Direct propagate approach (skips RouteToLabel entirely)
            PROPAGATE TO LABEL 'AddTree';
        ELSE
            -- Set the label and let RouteToLabel do the jump
            SET OutputLocalEnvironment.Destination.RouterList
                .DestinationData[1].labelName = 'Pass';
        END IF;

        RETURN TRUE;
    END;
END MODULE;
```

> **Two routing approaches shown here:**
>
> - `PROPAGATE TO LABEL` jumps directly from ESQL — no RouteToLabel node needed
> - Setting `RouterList.DestinationData[1].labelName` and wiring a RouteToLabel node — more visual, shows up clearly in the flow diagram

---

### Reading from Environment in Downstream Nodes

After routing, nodes can read what was stored in `Environment`:

```sql
CREATE COMPUTE MODULE RoutingNodes_Compute
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        -- Store channel in Environment (survives across nodes)
        SET Environment.variables.config =
            InputRoot.XMLNSC.OrderRequest.Header.Channel;

        SET OutputRoot.XMLNSC.OrderRequest.config =
            Environment.variables.config;

        RETURN True;
    END;
END MODULE;
```

And the next Compute node picks it up:

```sql
CREATE COMPUTE MODULE RoutingNodes_Compute1
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        CALL CopyEntireMessage();
        -- Read what the previous node stored
        SET OutputRoot.XMLNSC.OrderRequest.config =
            Environment.variables.config;
        RETURN TRUE;
    END;
END MODULE;
```

---

### Building an Error Response at a Label

```sql
CREATE COMPUTE MODULE RoutingNodes_Edit_Response
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        SET OutputRoot.XMLNSC.Message = 'failure';
        RETURN TRUE;
    END;
END MODULE;
```

> A label named `Pass` lands messages here — the module just stamps the response.

---

## FlowOrder Node

FlowOrder sends the **same message** to multiple branches **one after another**, in order. It's not splitting — it's sequencing.

```
FlowOrder
   ├── Terminal 1 → Compute A  (runs first)
   ├── Terminal 2 → Compute B  (runs second)
   └── Terminal 3 → Compute C  (runs third)
```

All branches share the same `Environment` tree, so data written in branch 1 is readable in branch 2.

**Use it when:** you need to do things in order (e.g., validate → enrich → log) and the next step depends on the previous.

---

## PassThrough Node

The simplest node in ACE. Message goes in, message comes out. No processing.

**Use it to:** visually connect two parts of a flow without adding logic. Also useful as a placeholder during development.

---

## Environment vs LocalEnvironment

|         | `Environment`                  | `OutputLocalEnvironment`                  |
| ------- | ------------------------------ | ----------------------------------------- |
| Scope   | Entire flow lifetime           | Current node to next node                 |
| Use for | Shared state across nodes      | Routing decisions, HTTP status            |
| Example | `Environment.variables.config` | `RouterList.DestinationData[1].labelName` |

---

## Related

- [[Compute Node]] — sets routing targets in `OutputLocalEnvironment`
- [[Filter Node]] — simpler routing for binary true/false
- [[Callable Flows]] — use FlowOrder to sequence callable invocations
