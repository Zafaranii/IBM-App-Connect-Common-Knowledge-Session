# 💥 Error Handling

> Part of [[ACE Session Hub]] · Test it with [[Postman & Testing]] · Uses [[Sample Message]]

Two approaches we covered: **TryCatch Node** (structured flow-level handling) and **EXIT HANDLER** (ESQL-level SQL error trapping).

---

## Approach 1 — TryCatch Node

The TryCatch node wraps part of your flow. If anything inside the `try` path throws an exception, execution jumps to the `catch` path.

### The Try Path — Validate and THROW

```sql
CREATE COMPUTE MODULE ErrorHandling_Try
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        DECLARE orderValue DECIMAL;
        SET orderValue = InputRoot.XMLNSC.OrderRequest.Order.OrderValue;

        -- Validate and throw if bad
        IF orderValue IS NULL OR orderValue <= 0 THEN
            SET Environment.Variables.ErrorMessage =
                'Order value must be greater than zero';
            THROW USER EXCEPTION MESSAGE 2951
                VALUES('Order value must be greater than zero');
        END IF;

        -- Happy path — build the success response
        CREATE FIELD OutputRoot.XMLNSC.OrderResponse;
        SET OutputRoot.XMLNSC.OrderResponse.Status  = 'SUCCESS';
        SET OutputRoot.XMLNSC.OrderResponse.Message = 'Order validated successfully';
        SET OutputRoot.XMLNSC.OrderResponse.OrderId = InputRoot.XMLNSC.OrderRequest.Order.OrderId;
        SET OutputRoot.XMLNSC.OrderResponse.OrderValue = orderValue;

        RETURN TRUE;
    END;
END MODULE;
```

> **Key pattern:** Store the error message in `Environment.Variables` before throwing — the Catch side can pick it up even after the exception clears `OutputRoot`.

---

### The Catch Path — Build the Error Response

```sql
CREATE COMPUTE MODULE ErrorHandling_Catch
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        CREATE FIELD OutputRoot.XMLNSC.OrderResponse;
        SET OutputRoot.XMLNSC.OrderResponse.Status  = 'ERROR';
        SET OutputRoot.XMLNSC.OrderResponse.Message = Environment.Variables.ErrorMessage;

        -- Return HTTP 400 to the caller
        SET OutputLocalEnvironment.Destination.HTTP.ReplyStatusCode = 400;

        RETURN TRUE;
    END;
END MODULE;
```

> **`Environment` survives across the catch boundary** — that's why we stashed the error message there before throwing.

---

## Approach 2 — EXIT HANDLER (ESQL-level)

For catching SQL/runtime errors inside a single Compute module without needing a TryCatch node.

```sql
CREATE COMPUTE MODULE ErrorHandling_Handler
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        -- Declare a handler that catches any SQL error
        DECLARE EXIT HANDLER FOR SQLSTATE LIKE '%'
        BEGIN
            SET OutputRoot.JSON.Data.error = 'Something went wrong';
            RETURN TRUE;
        END;

        -- This will throw a divide-by-zero error
        DECLARE x INTEGER;
        DECLARE y INTEGER;
        SET x = 1 / 0;   -- 💣 BOOM — caught by the handler above
        SET y = 5;

        CREATE LASTCHILD OF OutputRoot DOMAIN('JSON');
        SET OutputRoot.JSON.Data.msg = 'done';

        RETURN TRUE;
    END;
END MODULE;
```

> The `EXIT HANDLER` fires and returns the error response. The lines after `SET x = 1 / 0` never execute.

---

## TryCatch Node vs EXIT HANDLER

|                      | TryCatch Node               | EXIT HANDLER            |
| -------------------- | --------------------------- | ----------------------- |
| Scope                | Multiple nodes in a flow    | Single ESQL module      |
| Catches              | Any exception from any node | SQL/runtime errors only |
| Custom error message | Via `Environment.Variables` | Inline in handler       |
| HTTP status code     | Set in Catch Compute        | Set in same handler     |
| Use when             | Flow-level error paths      | Quick ESQL safety net   |

---

## The `THROW` Statement

```sql
THROW USER EXCEPTION MESSAGE 2951 VALUES('your message here');
```

- `2951` is a custom user exception code
- Always set `Environment.Variables.ErrorMessage` before throwing so the Catch side has context

---

## Setting HTTP Status Codes

```sql
SET OutputLocalEnvironment.Destination.HTTP.ReplyStatusCode = 400;
```

Do this in the Catch Compute node to return a proper error status to the caller instead of the default `200`.

---

## Related

- [[Compute Node]] — where most exceptions originate
- [[Routing Nodes]] — use FlowOrder after TryCatch for sequential cleanup
- [[Postman & Testing]] — how to trigger and verify error paths
