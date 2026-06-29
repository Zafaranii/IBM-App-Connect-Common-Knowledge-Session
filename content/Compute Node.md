# 🔧 Compute Node

> Part of [[ACE Session Hub]] · Test it with [[Postman & Testing]] · Uses [[Sample Message]]

The Compute Node is your Swiss Army knife in ACE. You write ESQL inside it to transform, enrich, or validate a message. It has full read/write access to `InputRoot` and `OutputRoot`.

---

## The Three Things We Built

### 1 — Message Transformation (XML → JSON)

Convert the incoming `OrderRequest` XML into a JSON structure for a backend system.

```sql
CREATE COMPUTE MODULE ComputeFlow_Message_transformation
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        CREATE LASTCHILD OF OutputRoot DOMAIN 'JSON';

        SET OutputRoot.JSON.Data.BackendOrderRequest.OrderNumber
            = InputRoot.XMLNSC.OrderRequest.Order.OrderId;

        SET OutputRoot.JSON.Data.BackendOrderRequest.CustomerCode
            = InputRoot.XMLNSC.OrderRequest.Customer.CustomerId;

        -- Store something in LocalEnvironment for downstream nodes
        SET OutputLocalEnvironment.Environment.test = 'Successful';

        RETURN TRUE;
    END;
END MODULE;
```

> **What's happening:** We flip the domain from `XMLNSC` to `JSON` and map only the fields the backend needs. The original XML is gone — this is a full transform, not a copy.

---

### 2 — Data Enrichment

Keep the message and add calculated fields on top of it.

```sql
CREATE COMPUTE MODULE ComputeFlow_Data_enrichment
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        CALL CopyEntireMessage();

        -- Stamp when we processed it
        SET OutputRoot.JSON.Data.BackendOrderRequest.ProcessingDate = CURRENT_TIMESTAMP;

        -- Assign risk based on customer type
        IF InputRoot.XMLNSC.OrderRequest.Customer.CustomerType = 'PREMIUM' THEN
            SET OutputRoot.JSON.Data.BackendOrderRequest.RiskLevel = 'LOW';
        ELSE
            SET OutputRoot.JSON.Data.BackendOrderRequest.RiskLevel = 'HIGH';
        END IF;

        RETURN TRUE;
    END;

    CREATE PROCEDURE CopyEntireMessage() BEGIN
        SET OutputRoot.JSON.Data = InputRoot.XMLNSC;
    END;
END MODULE;
```

> **What's happening:** Copy everything first, then bolt on `ProcessingDate` and `RiskLevel`. A `PREMIUM` customer? Low risk. Anyone else? High risk.

---

### 3 — Validation Logic

Reject bad messages before they go anywhere.

```sql
CREATE COMPUTE MODULE ComputeFlow_Validationlogic
    CREATE FUNCTION Main() RETURNS BOOLEAN
    BEGIN
        IF InputRoot.XMLNSC.OrderRequest.Customer.CustomerId IS NULL THEN
            SET OutputRoot.XMLNSC.Response = 'Customer ID is Required';

        ELSEIF InputRoot.XMLNSC.OrderRequest.Order.OrderValue <= 0 THEN
            SET OutputRoot.XMLNSC.Response = 'Order Value must be +ve';

        ELSE
            CALL CopyEntireMessage();
        END IF;

        RETURN TRUE;
    END;

    CREATE PROCEDURE CopyEntireMessage() BEGIN
        SET OutputRoot = InputRoot;
    END;
END MODULE;
```

> **What's happening:** Check mandatory fields first. If anything's wrong, short-circuit and return an error message. If valid, pass the message through untouched.

---

## The CopyEntireMessage Pattern

You'll see this in almost every module:

```sql
CREATE PROCEDURE CopyEntireMessage() BEGIN
    SET OutputRoot = InputRoot;
END;
```

Call it at the top of `Main()` when you want to keep the original message and only change specific fields. If you don't call it (or the domain copy variant), `OutputRoot` starts empty.

---

## Things to Remember

- `RETURN TRUE` propagates the message to the `out` terminal.
- `RETURN FALSE` drops the message silently.
- `OutputRoot` is always empty at the start — you must populate it.
- `OutputLocalEnvironment` survives the current node; `Environment` survives the whole flow.

---

## Related

- [[Filter Node]] — when you only need to route, not transform
- [[Error Handling]] — what to do when transformation fails
- [[Routing Nodes]] — use `OutputLocalEnvironment` to drive routing after a Compute
