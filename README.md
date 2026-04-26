# 🚀 Multi-Tenant Activity Feed System (MERN + Socket.io)

A scalable **multi-tenant activity feed system** built using the MERN stack with **cursor-based pagination**, **real-time updates**, and **React Query infinite loading**.

This project simulates real-world systems like **Instagram / LinkedIn activity feeds**.

# 📌 Tech Stack

### Backend

- Node.js
- Express.js
- MongoDB + Mongoose
- Socket.io
- CORS

### Frontend

- React (TypeScript)
- React Query (@tanstack/react-query)
- Socket.io-client
- Infinite Scroll (custom implementation)

---

# 🧠 System Architecture

## Task 2: Performance Debugging

Skip based pagination is slow because MongoDB must scan and discard all skipped documents before returning results. This becomes increasingly inefficient as the dataset grows, leading to O(n) time complexity.

To solve this, cursor based pagination is used instead of skip. We use a range query based on a sorted field such as createdAt:

db.activities.find({
tenantId,
createdAt: { $lt: cursorDate }
})
.sort({ createdAt: -1 })
.limit(20);

This ensures MongoDB uses index range scanning instead of skipping documents.

The correct index for this query is:

{ tenantId: 1, createdAt: -1 }

This allows efficient filtering by tenant and fast sorting for pagination.

To monitor performance in production, we track:

- Query latency (p95/p99)
- Index usage (IXSCAN vs COLLSCAN)
- CPU and memory utilization
- API response time
- Throughput and error rate

## Task 4: Optimistic UI Update

Optimistic UI updates are used to improve user experience by updating the UI immediately before the API request is completed.

### How it is implemented

When a new activity is created:

1. A temporary activity object is inserted into the React Query cache immediately.
2. The UI reflects the change instantly (before server response).
3. The actual API request is then sent to the backend.

### Rollback Strategy on API Failure

If the API request fails:

- The optimistic update is invalidated
- React Query refetches the latest data from the server
- UI is reverted to consistent server state

## Task 5: Scaling the System to 50M Activities per Tenant

To scale the system for high traffic and large datasets, multiple strategies are applied across database, architecture, and real time layers.

### MongoDB Indexing Strategy

### Horizontal Scaling (Sharding)

### Hot Tenant Problem

### Data Retention Strategy

### Real-Time Delivery System

### Performance Considerations
# dMACQ_assignment
