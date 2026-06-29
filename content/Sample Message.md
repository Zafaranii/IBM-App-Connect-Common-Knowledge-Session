# 📨 Sample Message

> Used across all flows in [[ACE Session Hub]]. Every demo started with this body.

---

## The OrderRequest XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OrderRequest>
    <Header>
        <MessageId>MSG-20260122-0001</MessageId>
        <SourceSystem>CRM</SourceSystem>
        <TargetDomain>ORDER_PROCESSING</TargetDomain>
        <RequestTimestamp>2026-01-22T11:35:00Z</RequestTimestamp>
        <Channel>ONLINE</Channel>
    </Header>
    <Customer>
        <CustomerId>CUST100245</CustomerId>
        <CustomerType>PREMIUM</CustomerType>
        <Country>EG</Country>
    </Customer>
    <Order>
        <OrderId>ORD789456</OrderId>
        <OrderType>NEW</OrderType>
        <OrderValue>80</OrderValue>
        <Currency>EGP</Currency>
        <Items>
            <Item>
                <ItemId>ITEM001</ItemId>
                <Description>Laptop</Description>
                <Quantity>1</Quantity>
                <UnitPrice>12000.00</UnitPrice>
            </Item>
            <Item>
                <ItemId>ITEM002</ItemId>
                <Description>Mouse</Description>
                <Quantity>1</Quantity>
                <UnitPrice>500.75</UnitPrice>
            </Item>
        </Items>
    </Order>
</OrderRequest>
```

---

## Key Fields Cheat Sheet

| Field        | Path                                 | Used In                                                         |
| ------------ | ------------------------------------ | --------------------------------------------------------------- |
| Channel      | `OrderRequest.Header.Channel`        | [[Callable Flows]], [[Async Callable Flows]], [[Routing Nodes]] |
| CustomerId   | `OrderRequest.Customer.CustomerId`   | [[Compute Node]] (validation)                                   |
| CustomerType | `OrderRequest.Customer.CustomerType` | [[Compute Node]] (enrichment)                                   |
| OrderValue   | `OrderRequest.Order.OrderValue`      | [[Filter Node]], [[Routing Nodes]], [[Error Handling]]          |
| OrderId      | `OrderRequest.Order.OrderId`         | [[Compute Node]], [[Error Handling]]                            |

---

## In Postman

Paste this XML as the raw body, set `Content-Type: application/xml`.  
See [[Postman & Testing]] for the full collection setup.
