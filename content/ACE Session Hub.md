# 🚀 IBM ACE — Commonly Used Nodes & Debugging

> **Session date:** January 26, 2026  
> **Topic:** Commonly Used Nodes & Debugging  
> **Style:** Hands-on. We built real flows, not PowerPoints.

---

## 🗺️ What's in This Vault

Every note here maps to one thing we built during the session. They're all connected — follow the links and the graph will make sense.

| Note                     | What it covers                       |
| ------------------------ | ------------------------------------ |
| [[Compute Node]]         | Transform, enrich, validate messages |
| [[Filter Node]]          | Route messages without touching them |
| [[Error Handling]]       | TryCatch + THROW + SQLSTATE tricks   |
| [[Routing Nodes]]        | RouteToLabel, FlowOrder, Label       |
| [[Subflow]]              | Reusable inline components           |
| [[Callable Flows]]       | Sync modular flow invocation         |
| [[Async Callable Flows]] | Fire-and-forget processing           |
| [[Sample Message]]       | The XML we used across every flow    |
| [[Postman & Testing]]    | How to test all of this              |

---

## 🧱 The Message We Used Everywhere

Every flow in this session processed the same `OrderRequest` XML. See [[Sample Message]] for the full body.

Key fields you'll keep seeing:

- `OrderRequest.Header.Channel` → `ONLINE` or `OFFLINE`
- `OrderRequest.Customer.CustomerType` → `PREMIUM` or not
- `OrderRequest.Order.OrderValue` → drives routing & filtering
- `OrderRequest.Order.OrderId` → used in responses

---

## 🔗 How the Flows Connect

```
HTTP Input
   │
   ├──▶ [[Compute Node]]        (transform + enrich + validate)
   ├──▶ [[Filter Node]]         (route by OrderValue)
   ├──▶ [[Routing Nodes]]       (RouteToLabel + FlowOrder)
   ├──▶ [[Error Handling]]      (TryCatch + Trace)
   ├──▶ [[Callable Flows]]      (calls → [[Subflow]])
   └──▶ [[Async Callable Flows]]
```

---

## ⚙️ Environment Info

| Property           | Value         |
| ------------------ | ------------- |
| Integration Server | `TEST_SERVER` |
| Queue Manager      | `ACEQM`       |
| Message Domain     | `XMLNSC`      |
| Application        | `Session`     |

---

## 📮 Testing

All flows were tested via Postman. See [[Postman & Testing]] for how to set up collections and reference them here.
