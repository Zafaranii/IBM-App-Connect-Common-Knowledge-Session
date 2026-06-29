# 🔀 Filter Node

> Part of [[ACE Session Hub]] · Test it with [[Postman & Testing]] · Uses [[Sample Message]]

The Filter Node is a bouncer. It reads the message, makes a TRUE/FALSE decision, and routes accordingly — **without touching the message**.

---

## How It Works

Three output terminals:

- **true** → condition was `TRUE`
- **false** → condition was `FALSE`
- **unknown** → condition returned `NULL` (field missing or null)

The Filter module returns a `BOOLEAN`, not a message. The message passes through unchanged.

---

## What We Built — Route by Order Value

Orders above 10,000 go to a premium path. Everything else goes to standard.

```sql
CREATE FILTER MODULE FilterFlow_Filter
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        DECLARE value CHARACTER
            FIELDVALUE(Root.XMLNSC.OrderRequest.Order.OrderValue);

        IF value > 10000 THEN
            RETURN TRUE;
        ELSE
            RETURN FALSE;
        END IF;
    END;
END MODULE;
```

> **Notice:** `Root` not `InputRoot` — Filter nodes use `Root` to access the message.

---

## Filter vs Compute for Routing

We also showed the same logic inside a **Compute Node** using `Propagate`:

```sql
CREATE COMPUTE MODULE FilterFlow_Compute
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        DECLARE value CHARACTER
            FIELDVALUE(InputRoot.XMLNSC.OrderRequest.Order.OrderValue);

        IF value > 10000 THEN
            Propagate To Terminal 'out';
            Return False;  -- stop here, don't fall through
        ELSE
            Propagate To Terminal 'out1';
        END IF;

        RETURN True;
    END;
END MODULE;
```

---

## Filter Node vs Compute Node for Routing

|                    | Filter Node            | Compute Node            |
| ------------------ | ---------------------- | ----------------------- |
| Modifies message?  | ❌ Never               | ✅ Can                  |
| Performance        | ⚡ Lighter             | Slightly heavier        |
| Multiple terminals | true / false / unknown | Any via `Propagate`     |
| Use when           | Simple condition       | Complex logic + routing |

---

## Things to Remember

- Use `FIELDVALUE()` to safely read a field as a string — avoids type errors.
- The `unknown` terminal fires when your condition evaluates to `NULL`. Always connect it.
- Don't try to modify `OutputRoot` in a Filter — it won't work.

---

## Related

- [[Compute Node]] — when you need to transform before routing
- [[Routing Nodes]] — for dynamic multi-destination routing
- [[Error Handling]] — connect the `unknown` terminal to a catch path
