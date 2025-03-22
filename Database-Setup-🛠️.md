# Using PostgreSQL on Neon for structured data storage.

## Schema Overview:	

### Why PostgreSQL?

 * Supports structured data & complex queries
*  Scalable & works well with Next.js
*  Free-tier available on Neon
***

Instead of writing database queries directly inside API route files, I separated them into a **utility module** (lib/db.js).
***
