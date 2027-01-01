# MongoDB Aggregation Pipeline — Interview & Production Notes

## Quick Revision Summary (For Interviews)

1. **Golden Rule of Optimization:** Put `$match` and `$sort` as **early as possible** so they hit indexes.
2. **Project Early:** Drop unused fields with `$project` before `$group` or `$lookup` to reduce memory footprint.
3. **Limit Before `$lookup`:** Never `$lookup` 100,000 rows and then `$limit: 10`. Always `$sort` + `$limit` first, then `$lookup`.
4. **100 MB Stage Limit:** Know that `$group` and `$sort` have a 100 MB RAM cap per stage; fix it with `allowDiskUse: true` or better indexing.
5. **`$unwind` Gotcha:** By default, `$unwind` drops documents where the array is empty or missing. Use `preserveNullAndEmptyArrays: true` if you want to keep them (like a `LEFT JOIN`).
6. **Pagination Trick (`$facet`):** Use `$facet` to get both `data` (with `$skip` + `$limit`) and `totalCount` (`$count`) in a single DB call.
7. **Debugging:** Always mention `db.collection.aggregate([...]).explain("executionStats")` to check if `IXSCAN` (index scan) is used instead of `COLLSCAN` (full collection scan).

---

## What is it? (Plain English)
Think of the Aggregation Pipeline as an **assembly line** (or Unix pipes `|`) for your database documents.  
Documents enter at the top, pass through one stage at a time (filter → reshape → join → group → sort), and come out as the exact result your API needs—without pulling thousands of raw documents into your backend memory.

---

## Core Stages You Must Know

| Stage | What it does | SQL Equivalent |
| :--- | :--- | :--- |
| `$match` | Filters documents (put this **first** to use indexes!) | `WHERE` |
| `$project` | Picks, renames, or computes fields | `SELECT` / `AS` |
| `$group` | Groups docs by a key and calculates totals/averages/counts | `GROUP BY` |
| `$sort` | Sorts documents (`1` asc, `-1` desc) | `ORDER BY` |
| `$limit` / `$skip` | Pagination | `LIMIT` / `OFFSET` |
| `$unwind` | Flattens an array field into one document per element | `CROSS JOIN UNNEST` |
| `$lookup` | Left outer join with another collection | `LEFT JOIN` |
| `$facet` | Runs multiple sub-pipelines in parallel (great for data + total count) | Multiple queries |

---

## Real-World Example: E-Commerce Order Analytics

Suppose we have two collections:
1. **`orders`**: `{ _id, customerId, status, items: [{ productId, qty, price }], createdAt }`
2. **`customers`**: `{ _id, name, email, tier }`

**Goal:** Find the **top 5 VIP/Gold customers** by total spend on `"DELIVERED"` orders in the last 30 days.

### 1. MongoDB Shell (`mongosh`) Query
```javascript
db.orders.aggregate([
  // 1. Filter early! Uses compound index on { status: 1, createdAt: -1 }
  {
    $match: {
      status: "DELIVERED",
      createdAt: { $gte: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000) }
    }
  },
  // 2. Flatten the items array so we can sum qty * price
  { $unwind: "$items" },
  // 3. Group by customerId and calculate total spend & order count
  {
    $group: {
      _id: "$customerId",
      totalSpent: { $sum: { $multiply: ["$items.qty", "$items.price"] } },
      totalItems: { $sum: "$items.qty" }
    }
  },
  // 4. Sort highest spenders first, then limit to top 5 BEFORE joining
  { $sort: { totalSpent: -1 } },
  { $limit: 5 },
  // 5. Join with customers collection (only for the top 5!)
  {
    $lookup: {
      from: "customers",
      localField: "_id",
      foreignField: "_id",
      as: "customer"
    }
  },
  // 6. $lookup returns an array; $unwind turns it into an object
  { $unwind: "$customer" },
  // 7. Clean up the final shape for the API response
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

## Production-Grade Code Snippet (Node.js + MongoDB Driver)

In production, you don't just write the pipeline—you also handle **timeouts**, **disk spillover**, **read preference**, and **clean projection**.

```javascript
/**
 * Fetch top spending customers for a given time window.
 * Requires index: db.orders.createIndex({ status: 1, createdAt: -1 })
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
      // Pipeline-style $lookup lets you filter/project the joined collection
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
        preserveNullAndEmptyArrays: true // Don't drop order if customer was deleted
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
      allowDiskUse: true,   // Prevents 100MB in-memory stage limit crash on large data
      maxTimeMS: 5000,      // Kill runaway queries after 5s
      readPreference: "secondaryPreferred" // Offload heavy analytics from primary
    })
    .toArray();
}
```

---

## Pros & Cons

### Pros
* **Server-side processing:** Filtering, grouping, and math happen inside MongoDB, so you don't transfer huge payloads over the network.
* **Index-aware:** Early `$match` and `$sort` stages use B-tree indexes just like `.find()`.
* **Single round-trip:** Replaces multiple sequential queries + application-level loops.
* **Flexible:** Handles nested arrays (`$unwind`), joins (`$lookup`), and multi-faceted pagination (`$facet`) in one place.

### Cons
* **100 MB RAM limit per stage:** Stages like `$group` and `$sort` fail if they exceed 100 MB unless `allowDiskUse: true` is set (which slows things down due to disk I/O).
* **16 MB BSON document limit:** If a single output document (e.g., from `$group` with `$push` or `$lookup`) exceeds 16 MB, the query throws an error.
* **Harder to debug & unit test:** Long pipelines can become unreadable; you need `.explain("executionStats")` to spot bottlenecks.
* **`$lookup` is not a true relational join:** Joining huge unindexed collections can be slow; MongoDB works best when related data is embedded when appropriate.
