This page documents how the `app/api/posts` endpoint handles query parameters such as `tags`, `page`, and `limit` to support scalable and flexible post retrieval.

---

# Multi-Tag Filtering (`tags=...`)

**Supported query format:**
/api/posts?tags=nextjs,frontend

**Behavior:**
- Returns posts where the `tags` array contains **at least one** of the specified tags.
- Implements **OR logic** using PostgreSQL's array overlap operator (`&&`).

**SQL condition:**
```sql
tags && ARRAY['nextjs', 'frontend']

# Pagination (page and limit)

/api/posts?page=2&limit=5

Behavior:
Returns posts sorted by created_at DESC.
Limits the result set and offsets based on the page number.

LIMIT $limit OFFSET $offset