# MongoDB Aggregation Pipeline — My Interview Notes

## Quick Revision (Read This Before Walking In)
- **Always filter & sort first:** Put `$match` and `$sort` at the very top so MongoDB uses indexes instead of scanning the whole collection.
- **Drop extra fields early:** Use `$project` before `$group` or `$lookup` so you aren't carrying heavy unused fields through the pipeline.
- **`$addFields` vs `$project`:** `$project` drops unlisted fields; `$addFields` (alias `$set`) keeps all existing fields and just adds/updates the ones you specify.
- **Limit before joining:** Never `$lookup` 100k docs and then `$limit: 10`. Sort and `$limit` first, *then* `$lookup`.
- **100 MB RAM limit:** `$group` and `$sort` crash if a stage uses more than 100 MB RAM. Fix: pass `allowDiskUse: true` (spills to disk) or filter better upfront.
- **`$unwind` trap:** It silently drops docs if the array is empty or missing. Add `preserveNullAndEmptyArrays: true` if you want to keep them (like a `LEFT JOIN`).
- **One-shot pagination:** Use `$facet` when you need both the paginated `data` and `totalCount` in a single DB call.
- **How to debug:** Run `.explain("executionStats")` and check that you see `IXSCAN` (index scan), not `COLLSCAN`.

---

## What is it?
Instead of fetching 10,000 raw documents into Node.js and looping over them with `.filter()` and `.reduce()`, you let MongoDB do that work on the database server.  
Documents go in at the top, pass through one stage at a time (filter → reshape → group → join → sort), and only the final clean result comes back over the network.

### Stages I Actually Use
| Stage | What it does | Think of it as... |
| :--- | :--- | :--- |
| `$match` | Filters docs | `WHERE` (put first!) |
| `$project` | Picks, renames, or calculates fields (drops everything else) | `SELECT` |
| `$addFields` | Adds/updates fields while keeping all existing fields (alias: `$set`) | Computed column |
| `$group` | Groups by a key and sums/counts/averages | `GROUP BY` |
| `$sort` | Sorts (`1` asc, `-1` desc) | `ORDER BY` |
| `$limit` / `$skip` | Pagination | `LIMIT` / `OFFSET` |
| `$unwind` | Turns an array into separate docs (one per item) | Flattening an array |
| `$lookup` | Joins another collection | `LEFT JOIN` |
| `$facet` | Runs multiple pipelines at once | Data + total count together |

---

## Real-World Example: Top 5 Customers (Last 30 Days)

Say we have:
- `orders`: `{ _id, customerId, status, items: [{ productId, qty, price }], createdAt }`
- `customers`: `{ _id, name, email, tier }`

**Task:** Get the top 5 spenders for `"DELIVERED"` orders in the last 30 days.

### Sample Input Data

**`orders` collection:**
```json
[
  {
    "_id": "ord_1",
    "customerId": "cust_101",
    "status": "DELIVERED",
    "createdAt": "2026-12-20T10:00:00Z",
    "items": [
      { "productId": "p1", "qty": 2, "price": 500 },
      { "productId": "p2", "qty": 1, "price": 200 }
    ]
  },
  {
    "_id": "ord_2",
    "customerId": "cust_101",
    "status": "DELIVERED",
    "createdAt": "2026-12-25T14:30:00Z",
    "items": [
      { "productId": "p3", "qty": 1, "price": 300 }
    ]
  },
  {
    "_id": "ord_3",
    "customerId": "cust_102",
    "status": "CANCELLED",
    "createdAt": "2026-12-26T09:00:00Z",
    "items": [
      { "productId": "p1", "qty": 5, "price": 500 }
    ]
  }
]
```

**`customers` collection:**
```json
[
  { "_id": "cust_101", "name": "Aarav", "email": "aarav@example.com", "tier": "GOLD" },
  { "_id": "cust_102", "name": "Neha", "email": "neha@example.com", "tier": "SILVER" }
]
```

### Sample Output
```json
[
  {
    "customerId": "cust_101",
    "name": "Aarav",
    "email": "aarav@example.com",
    "tier": "GOLD",
    "totalSpent": 1500,
    "totalItems": 4
  }
]
```
*(Notice `ord_3` for Neha was skipped because its status is `"CANCELLED"`.)*

### Field-by-Field Breakdown (What Each Part Means)
- **`$match`:**
  - `status: "DELIVERED"` → Keeps only delivered orders.
  - `createdAt: { $gte: since }` → `$gte` means "greater than or equal to" (last 30 days).
- **`$unwind: "$items"`:**
  - The `$` before `items` tells MongoDB "read the `items` field".
  - `ord_1` had 2 items, so `$unwind` splits it into 2 separate docs—one for `p1` and one for `p2`.
- **`$group`:**
  - `_id: "$customerId"` → Groups all docs with the same `customerId` into one doc.
  - `totalSpent: { $sum: { $multiply: ["$items.qty", "$items.price"] } }` → For each unwound item, multiplies `qty * price`, then `$sum` adds them up per customer.
  - `totalItems: { $sum: "$items.qty" }` → Adds up total item quantities per customer.
- **`$sort: { totalSpent: -1 }` & `$limit: 5`:**
  - `-1` = descending (highest spender first). `1` would be ascending.
  - `$limit: 5` = keeps only the top 5 docs before doing any join.
- **`$lookup`:**
  - `from: "customers"` → Which collection to join.
  - `localField: "_id"` → Field from the current pipeline doc (`customerId` became `_id` after `$group`).
  - `foreignField: "_id"` → Matching field in `customers`.
  - `as: "customer"` → Name of the new array field where the matched customer doc is placed.
  - *(In the Node.js version)* `let: { custId: "$_id" }` + `$$custId` → Saves `_id` into a variable `custId` so the inner `pipeline` can filter `customers` and `$project` only `name`, `email`, `tier`.
- **`$unwind: "$customer"`:**
  - `$lookup` always returns an array (e.g. `customer: [{ ... }]`). `$unwind` turns it into a plain object `customer: { ... }`.
- **`$project`:**
  - `_id: 0` → Hides the default `_id` field.
  - `customerId: "$_id"` → Renames `_id` to `customerId`.
  - `totalSpent: { $round: ["$totalSpent", 2] }` → Rounds `totalSpent` to 2 decimal places.
  - `totalItems: 1` → `1` means "keep this field as-is".

```javascript
db.orders.aggregate([
  // 1. Filter early (uses index on { status: 1, createdAt: -1 })
  // Output: only ord_1 and ord_2 (ord_3 is dropped because status is "CANCELLED")
  {
    $match: {
      status: "DELIVERED",
      createdAt: { $gte: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000) }
    }
  },
  // 2. Flatten items array so we can multiply qty * price
  // Output: 3 docs (ord_1 split into 2 docs for p1 & p2; ord_2 has 1 doc for p3)
  // e.g. { _id: "ord_1", customerId: "cust_101", items: { productId: "p1", qty: 2, price: 500 } }
  { $unwind: "$items" },
  // 3. Group by customer and sum their spend
  // Output: { _id: "cust_101", totalSpent: 1500, totalItems: 4 }
  {
    $group: {
      _id: "$customerId",
      totalSpent: { $sum: { $multiply: ["$items.qty", "$items.price"] } },
      totalItems: { $sum: "$items.qty" }
    }
  },
  // 4. Sort and take top 5 BEFORE joining customers
  // Output: top 5 docs sorted by totalSpent desc: [{ _id: "cust_101", totalSpent: 1500, totalItems: 4 }, ...]
  { $sort: { totalSpent: -1 } },
  { $limit: 5 },
  // 5. Join with customers (only runs 5 times!)
  // Output: { _id: "cust_101", totalSpent: 1500, totalItems: 4, customer: [{ _id: "cust_101", name: "Aarav", ... }] }
  {
    $lookup: {
      from: "customers",
      localField: "_id",
      foreignField: "_id",
      as: "customer"
    }
  },
  // 6. $lookup gives an array, so flatten it to an object
  // Output: { _id: "cust_101", totalSpent: 1500, totalItems: 4, customer: { _id: "cust_101", name: "Aarav", ... } }
  { $unwind: "$customer" },
  // 7. Shape the final output
  // Output: { customerId: "cust_101", name: "Aarav", email: "aarav@example.com", tier: "GOLD", totalSpent: 1500, totalItems: 4 }
  {
    $project: {
      _id: 0,
      customerId: "$_id",
      name: "$customer.name",
      email: "$customer.email",
      tier: "$customer.tier",
      totalSpent: { $round: ["$totalSpent", 2] },
      totalItems: 1
    }
  }
]);
```

---

## Production-Grade Code (Node.js)

In real apps, we also add:
- **Pipeline-style `$lookup`** (so we only pull needed fields from `customers`)
- **`preserveNullAndEmptyArrays: true`** (so a deleted customer doesn't break the order)
- **`allowDiskUse: true`** (avoids 100 MB RAM crash)
- **`maxTimeMS`** (kills slow queries before they hang the server)
- **`readPreference: "secondaryPreferred"`** (keeps heavy analytics off the primary DB)

```javascript
/**
 * Index needed: db.orders.createIndex({ status: 1, createdAt: -1 })
 */
async function getTopCustomers(db, { days = 30, limit = 5 } = {}) {
  const since = new Date(Date.now() - days * 24 * 60 * 60 * 1000);

  const pipeline = [
    {
      $match: {
        status: "DELIVERED",
        createdAt: { $gte: since }
      }
    },
    { $unwind: "$items" },
    {
      $group: {
        _id: "$customerId",
        totalSpent: { $sum: { $multiply: ["$items.qty", "$items.price"] } },
        totalItems: { $sum: "$items.qty" }
      }
    },
    { $sort: { totalSpent: -1 } },
    { $limit: limit },
    {
      $lookup: {
        from: "customers",
        let: { custId: "$_id" },
        pipeline: [
          { $match: { $expr: { $eq: ["$_id", "$$custId"] } } },
          { $project: { name: 1, email: 1, tier: 1 } }
        ],
        as: "customer"
      }
    },
    {
      $unwind: {
        path: "$customer",
        preserveNullAndEmptyArrays: true
      }
    },
    {
      $project: {
        _id: 0,
        customerId: "$_id",
        name: "$customer.name",
        email: "$customer.email",
        tier: "$customer.tier",
        totalSpent: { $round: ["$totalSpent", 2] },
        totalItems: 1
      }
    }
  ];

  return db.collection("orders")
    .aggregate(pipeline, {
      allowDiskUse: true,
      maxTimeMS: 5000,
      readPreference: "secondaryPreferred"
    })
    .toArray();
}
```

---

## Pros & Cons

### Why use it (Pros)
- **Less network traffic:** Crunches data on the DB server and only sends back the final result.
- **Uses indexes:** Early `$match` and `$sort` use indexes just like `.find()`.
- **One DB trip:** Replaces multiple queries + messy JS loops.

### Where it hurts (Cons)
- **100 MB RAM cap per stage:** `$group` and `$sort` fail on big datasets unless `allowDiskUse: true` is on (and disk spill is slower).
- **16 MB doc limit:** If a single output doc (e.g., huge `$push` array) crosses 16 MB, it throws an error.
- **Hard to debug:** Long pipelines get messy; you have to check `.explain("executionStats")` to see what's slow.
- **Joins aren't free:** `$lookup` on huge unindexed collections is slow—if you're joining everything, your schema might need embedding instead.
