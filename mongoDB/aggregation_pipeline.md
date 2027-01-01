# MongoDB Aggregation Pipeline (in Simple Words)

Think of the Aggregation Pipeline as an **assembly line** in MongoDB: raw documents go in at one end, pass through one step at a time (filter → flatten → group → join → shape), and only the final answer comes out.

## Quick Revision (TL;DR)

| Concept | Plain-English Meaning | Real-World Example |
| :--- | :--- | :--- |
| **`$match`** | Filters out documents you don't need | Security guard checking tickets at the door |
| **`$unwind`** | Splits an array into separate documents | Unpacking a box of 5 items onto a table |
| **`$group`** | Combines matching docs to sum/count/avg | Cashier totaling all items per customer |
| **`$sort` & `$limit`** | Orders results and takes the top N | Sorting exam scores and picking top 5 |
| **`$lookup`** | Joins data from another collection | Looking up a customer's name from their ID |
| **`$project`** | Picks, renames, or calculates fields | Printing only Name & Total on a receipt |
| **`$facet`** | Runs multiple pipelines in one DB call | Getting page 1 items AND total count together |
| **`allowDiskUse` & `maxTimeMS`** | Prevents 100 MB RAM crashes & hanging queries | Overflow parking + a 5-second kitchen timer |

---

## 1. `$match` (Filter Early)
**Plain meaning:** Keeps only the documents that match your condition, just like `WHERE` in SQL.

**Real-world example:** A security guard at a concert only letting people with VIP tickets inside, instead of letting everyone in and checking later.

**Key observation / How it's used:** Always put `$match` **first** so MongoDB uses an index (`IXSCAN`) instead of scanning the entire collection (`COLLSCAN`).

```javascript
// BAD: Grouping everything first, then filtering
db.orders.aggregate([
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
  { $match: { status: "DELIVERED" } } // Too late! Index is wasted
]);

// GOOD: Filter first so the index does the heavy lifting
db.orders.aggregate([
  { $match: { status: "DELIVERED" } }, // Uses index on { status: 1 }
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } }
]);
```

---

## 2. `$unwind` (Flatten Arrays)
**Plain meaning:** Takes an array field and creates one separate document for each item in that array.

**Real-world example:** You receive a single delivery box with 3 items inside. You unpack it so each item sits on the counter individually to be scanned.

**Key observation / How it's used:** `$unwind` drops documents if the array is empty or missing—use `preserveNullAndEmptyArrays: true` if you want to keep them.

```javascript
// BAD: Drops orders where items is [] or missing
db.orders.aggregate([
  { $unwind: "$items" }
]);

// GOOD: Keeps the order even if items is empty/null (like a LEFT JOIN)
db.orders.aggregate([
  { $unwind: { path: "$items", preserveNullAndEmptyArrays: true } }
]);
```

---

## 3. `$group` (Summarize Data)
**Plain meaning:** Groups documents by a key (`_id`) and calculates totals, counts, or averages.

**Real-world example:** A cashier groups all scanned items by `customerId` and adds up `qty * price` to get each customer's bill.

**Key observation / How it's used:** `_id` is the grouping key, and `$` before a field name means "read this field's value."

```javascript
// BAD: Pulling 10,000 orders into Node.js and using .reduce()
const orders = await db.collection("orders").find({ status: "DELIVERED" }).toArray();
// ...slow JS loop in memory

// GOOD: Let MongoDB sum it on the server
db.orders.aggregate([
  { $match: { status: "DELIVERED" } },
  { $unwind: "$items" },
  {
    $group: {
      _id: "$customerId",
      totalSpent: { $sum: { $multiply: ["$items.qty", "$items.price"] } },
      totalItems: { $sum: "$items.qty" }
    }
  }
]);
```

---

## 4. `$sort` & `$limit` (Top-N Pattern)
**Plain meaning:** Orders the documents (`-1` for highest first, `1` for lowest first) and cuts off everything after N items.

**Real-world example:** Sorting all race runners by finish time and only handing medals to the top 5.

**Key observation / How it's used:** Always `$sort` + `$limit` **before** `$lookup` so you only join the few rows you actually need.

```javascript
// BAD: Joining 100,000 customers, then throwing away 99,995 of them
db.orders.aggregate([
  { $lookup: { from: "customers", localField: "_id", foreignField: "_id", as: "c" } },
  { $sort: { totalSpent: -1 } },
  { $limit: 5 }
]);

// GOOD: Take top 5 first, then join only 5 times
db.orders.aggregate([
  { $sort: { totalSpent: -1 } },
  { $limit: 5 },
  { $lookup: { from: "customers", localField: "_id", foreignField: "_id", as: "c" } }
]);
```

---

## 5. `$lookup` (Join Collections)
**Plain meaning:** Pulls matching documents from another collection (like a `LEFT JOIN` in SQL) and puts them in an array field.

**Real-world example:** You have a receipt with `customerId: 42`, so you check the `customers` binder to grab their name and email.

**Key observation / How it's used:** Use pipeline-style `$lookup` in production so you only fetch the fields you need instead of the whole joined document.

```javascript
// BAD: Pulls every field (including passwords/tokens) from customers
{
  $lookup: {
    from: "customers",
    localField: "_id",
    foreignField: "_id",
    as: "customer"
  }
}

// GOOD: Pipeline $lookup only projects name, email, and tier
{
  $lookup: {
    from: "customers",
    let: { custId: "$_id" }, // Save $_id into $$custId
    pipeline: [
      { $match: { $expr: { $eq: ["$_id", "$$custId"] } } },
      { $project: { name: 1, email: 1, tier: 1 } }
    ],
    as: "customer"
  }
}
```

---

## 6. `$project` (Shape the Output)
**Plain meaning:** Picks which fields to keep (`1`), hide (`0`), rename, or format (like rounding numbers).

**Real-world example:** Printing a clean customer receipt with just Name and Total, hiding internal database IDs.

**Key observation / How it's used:** `_id` is shown by default—set `_id: 0` to hide it.

```javascript
// BAD: Sending raw internal fields and ugly floats like 99.990000000001
{ $project: { totalSpent: 1 } }

// GOOD: Clean API-ready shape
{
  $project: {
    _id: 0,
    customerId: "$_id",
    name: "$customer.name",
    totalSpent: { $round: ["$totalSpent", 2] }
  }
}
```

---

## 7. Production Options (`allowDiskUse`, `maxTimeMS`, `readPreference`)
**Plain meaning:** Safety switches you pass to `.aggregate()` so heavy analytics queries don't crash or freeze your app.

**Real-world example:** Overflow parking when the main lot is full (`allowDiskUse`), a 5-second kitchen timer (`maxTimeMS`), and sending big reports to a backup cashier (`secondaryPreferred`).

**Key observation / How it's used:** Each stage has a **100 MB RAM limit**—without `allowDiskUse: true`, big `$group` or `$sort` queries will crash.

```javascript
// BAD: No timeout, no disk spillover, hits primary DB
await db.collection("orders").aggregate(pipeline).toArray();

// GOOD: Production-safe aggregation
await db.collection("orders")
  .aggregate(pipeline, {
    allowDiskUse: true,                  // Spill to disk if stage > 100 MB RAM
    maxTimeMS: 5000,                     // Kill query if it takes > 5s
    readPreference: "secondaryPreferred" // Offload heavy reads from primary
  })
  .toArray();
```

---

## Sample Input & Output

### Input: `orders` collection
```json
[
  {
    "_id": "ord_1",
    "customerId": "cust_42",
    "status": "DELIVERED",
    "createdAt": "2026-12-20T10:00:00Z",
    "items": [
      { "productId": "p1", "qty": 2, "price": 500 },
      { "productId": "p2", "qty": 1, "price": 250.5 }
    ]
  },
  {
    "_id": "ord_2",
    "customerId": "cust_99",
    "status": "CANCELLED",
    "createdAt": "2026-12-21T12:00:00Z",
    "items": [{ "productId": "p1", "qty": 1, "price": 500 }]
  }
]
```

### Input: `customers` collection
```json
[
  { "_id": "cust_42", "name": "Aarav", "email": "aarav@example.com", "tier": "GOLD" },
  { "_id": "cust_99", "name": "Priya", "email": "priya@example.com", "tier": "SILVER" }
]
```

### Output (after `$match` → `$unwind` → `$group` → `$sort` → `$limit` → `$lookup` → `$project`)
```json
[
  {
    "customerId": "cust_42",
    "name": "Aarav",
    "email": "aarav@example.com",
    "tier": "GOLD",
    "totalSpent": 1250.5,
    "totalItems": 3
  }
]
```
*(Notice `ord_2` is excluded by `$match` because its status is `"CANCELLED"`.)*

---

## Pros & Cons (Quick Interview Answer)

**Pros:**
- **Less network traffic:** Crunches data on the DB server; sends only the final result.
- **Uses indexes:** Early `$match` and `$sort` use indexes just like `.find()`.
- **Single round-trip:** Replaces multiple queries + JS loops.

**Cons:**
- **100 MB RAM limit per stage:** `$group` and `$sort` fail on huge data unless `allowDiskUse: true` is set.
- **16 MB doc limit:** A single output document (e.g., giant `$push` array) cannot exceed 16 MB.
- **Joins aren't free:** `$lookup` on huge unindexed collections is slow—embedding related data is often better in MongoDB.
