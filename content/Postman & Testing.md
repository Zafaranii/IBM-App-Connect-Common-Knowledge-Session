# 📮 Postman & Testing

> Part of [[ACE Session Hub]]

How to test every flow in this session using Postman, and how to reference your collection from these notes.

---

## Base URL

```
http://localhost:7800/
```

> Port `7800` is the default ACE HTTP listener on `TEST_SERVER`. Change it if your server uses a different port.

---

## Collection Structure (Recommended)

Organise your Postman collection to mirror these notes:

```
📁 ACE Session — IBM ACE Nodes
├── 📁 Compute Node
│   ├── POST  Transform — XML to JSON
│   ├── POST  Enrich — PREMIUM customer
│   ├── POST  Enrich — Standard customer
│   ├── POST  Validate — Missing CustomerId
│   └── POST  Validate — Negative OrderValue
├── 📁 Filter Node
│   ├── POST  OrderValue > 10000 (TRUE path)
│   └── POST  OrderValue < 10000 (FALSE path)
├── 📁 Error Handling
│   ├── POST  Valid order (SUCCESS)
│   └── POST  Invalid order — OrderValue = 0 (ERROR + 400)
├── 📁 Routing Nodes
│   ├── POST  OrderValue > 50 → AddTree label
│   └── POST  OrderValue ≤ 50 → Pass label
├── 📁 Callable Flows
│   ├── POST  Channel = ONLINE
│   └── POST  Channel = OFFLINE
└── 📁 Async Callable Flows
    ├── POST  Channel = ONLINE (async)
    └── POST  Channel = OFFLINE (async)
```

---

## The Request Body

Use the [[Sample Message]] XML for all flows. Set:

- **Method:** POST
- **Content-Type:** `application/xml`
- **Body:** Raw → XML

### Variants to Test Edge Cases

**Happy path:**

```xml
<OrderRequest>
    <Header><Channel>ONLINE</Channel></Header>
    <Customer>
        <CustomerId>CUST100245</CustomerId>
        <CustomerType>PREMIUM</CustomerType>
    </Customer>
    <Order>
        <OrderId>ORD789456</OrderId>
        <OrderValue>80</OrderValue>
    </Order>
</OrderRequest>
```

**Trigger Filter TRUE (OrderValue > 10000):**

```xml
<Order><OrderValue>15000</OrderValue></Order>
```

**Trigger ErrorHandling THROW (OrderValue = 0):**

```xml
<Order><OrderValue>0</OrderValue></Order>
```

**Trigger RouteToLabel 'AddTree' (OrderValue > 50):**

```xml
<Order><OrderValue>100</OrderValue></Order>
```

**Trigger OFFLINE callable flow:**

```xml
<Header><Channel>OFFLINE</Channel></Header>
```

---

## Referencing Your Postman Collection in These Notes

### Option 1 — Postman Share Link (easiest)

1. In Postman → your collection → `...` → **Share**
2. Copy the public link
3. Paste it in Obsidian as a regular link:

```markdown
[ACE Session Collection](https://www.postman.com/your-link-here)
```

### Option 2 — Export JSON and Link to the File

1. In Postman → collection → `...` → **Export** → Collection v2.1
2. Save it as `ACE-Session.postman_collection.json` in your vault folder
3. Link it in Obsidian:

```markdown
[[ACE-Session.postman_collection.json]]
```

> Obsidian won't render JSON but it will appear in the graph and you can open it from the link.

### Option 3 — Postman Environment Variables (for team sharing)

Export your environment too (`ACE-Local.postman_environment.json`) and link both:

```markdown
- Collection: [[ACE-Session.postman_collection.json]]
- Environment: [[ACE-Local.postman_environment.json]]
```

---

## Postman Environment Variables

Set these in a Postman Environment so you don't hardcode values:

| Variable        | Value                   |
| --------------- | ----------------------- |
| `base_url`      | `http://localhost:7800` |
| `channel`       | `ONLINE`                |
| `customer_type` | `PREMIUM`               |
| `order_value`   | `80`                    |

Then in your request body use `{{order_value}}` etc.

---

## Checking Results

| Flow                     | What to look for                                        |
| ------------------------ | ------------------------------------------------------- |
| [[Compute Node]]         | Response body is JSON with `BackendOrderRequest`        |
| [[Filter Node]]          | Different response bodies on true vs false paths        |
| [[Error Handling]]       | Status `400` + `ERROR` status in body on bad input      |
| [[Routing Nodes]]        | Response contains `config` field from `Environment`     |
| [[Callable Flows]]       | `OrderType` is `Online` or `Offline` based on `Channel` |
| [[Async Callable Flows]] | HTTP 200 immediately, check ACE logs for async result   |

---

## Debugging Tips

- **Flow Exerciser** in the ACE Toolkit captures full message trees at each node — use it before going to Postman.
- **Trace Node** outputs to `USER_TRACE` — visible in `TEST_SERVER/config/common/log/integration_server.TEST_SERVER.userTrace.0.txt`.
- **ACE Integration Console** shows deployment status and runtime errors.
