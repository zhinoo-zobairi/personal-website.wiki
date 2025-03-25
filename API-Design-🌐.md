## The backend runs on Next.js API routes.

## Endpoints:

* GET /api/posts → Fetch all posts
* POST /api/posts → Create a new post

***
In Next.js 13+ with the App Router, the correct file structure for API routes is:
/app/api/endpoint-name/route.js

Since new URL() expects a full URL, we care about req.url, which is a full URL like: "https://localhost:3000/api/posts?page=2&tag=react"