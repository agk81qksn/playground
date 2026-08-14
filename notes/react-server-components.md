# React Server Components Notes

- Server components run only on the server, no client JS bundle.
- Client components can import server components, but not vice versa.
- Use `'use client'` directive at top of client component files.
- Props passed from server to client must be serializable (no functions, dates, etc.).
- Useful for data fetching, reducing client-side state, and improving initial load.

## Quick snippet

```jsx
// ServerComponent.js (no directive)
import db from './db';

export default async function ServerComponent() {
  const data = await db.query('SELECT * FROM items');
  return <ul>{data.map(item => <li key={item.id}>{item.name}</li>)}</ul>;
}
```