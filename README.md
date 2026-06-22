# Next.js Interview Questions & Answers

> A curated collection of Next.js interview questions for **0–5 years of experience**, with explanations, examples, and diagrams.
> Use this as a personal revision guide — read the question, try to answer it yourself, then check the explanation.

> **Note:** This guide covers both the **App Router** (Next.js 13+, current standard) and references the **Pages Router** (legacy) where relevant, since many companies still maintain Pages Router codebases.

---

## 📑 Table of Contents

1. [Next.js Basics & Project Structure](#1-nextjs-basics--project-structure)
2. [Rendering Strategies (SSR, SSG, ISR, CSR)](#2-rendering-strategies-ssr-ssg-isr-csr)
3. [Routing (App Router vs Pages Router)](#3-routing-app-router-vs-pages-router)
4. [Server Components, Client Components & Data Fetching](#4-server-components-client-components--data-fetching)
5. [API Routes & Server Actions](#5-api-routes--server-actions)
6. [Caching Strategies (Deep Dive)](#6-caching-strategies-deep-dive)
7. [Performance & Optimization](#7-performance--optimization)
8. [Middleware, Auth & Deployment](#8-middleware-auth--deployment)
9. [Quick Revision Cheatsheet](#9-quick-revision-cheatsheet)
10. [📋 Release-wise Major Changes (Quick Notes)](#10--release-wise-major-changes-quick-notes)

---

## 1. Next.js Basics & Project Structure

### Q1. What is Next.js? Why use it instead of plain React (CRA/Vite)?

**Answer:**
Next.js is a **React framework** (by Vercel) that adds production-grade features on top of React: server-side rendering, static site generation, file-based routing, API routes, image/font optimization, and more — out of the box, without manually configuring webpack/Babel.

**Why use it over plain React (CRA/Vite + React Router):**
- **Built-in SSR/SSG** — better SEO and faster initial page loads (plain React/Vite apps are client-rendered by default).
- **File-based routing** — no need to manually configure React Router.
- **API routes** — build backend endpoints in the same project.
- **Automatic code splitting & image/font optimization.**
- **Zero-config production optimizations** (minification, prefetching, caching).
- **React Server Components** — render components on the server, shipping less JS to the browser.

```mermaid
flowchart TB
    subgraph PlainReact["Plain React (CRA/Vite)"]
        A1[Client-Side Rendering only] --> A2[Blank HTML shell sent first]
        A2 --> A3[JS downloads & renders everything in browser]
    end
    subgraph NextJS["Next.js"]
        B1[Server renders HTML upfront] --> B2[Fully-formed HTML sent to browser]
        B2 --> B3[React hydrates for interactivity]
    end
```

---

### Q2. What is the difference between the App Router and Pages Router?

**Answer:**

| | Pages Router (legacy, pre-13) | App Router (Next.js 13+, current) |
|---|-------------------------------|----------------------------------|
| Directory | `pages/` | `app/` |
| Routing convention | File = route (`pages/about.js` → `/about`) | Folder + `page.js` = route (`app/about/page.js` → `/about`) |
| Default component type | Client Components | **Server Components** (by default) |
| Data fetching | `getServerSideProps`, `getStaticProps`, `getInitialProps` | `async`/`await` directly inside Server Components |
| Layouts | Manual, via `_app.js`/custom wrapper | Built-in **nested layouts** (`layout.js`) |
| Loading/Error UI | Manual | Built-in conventions (`loading.js`, `error.js`) |
| Streaming/Suspense | Limited | First-class support |

**Interview Tip:** Most companies starting new projects today use the **App Router**, but plenty of existing production codebases still run the **Pages Router** — be comfortable explaining both since you may encounter either in interviews or on the job.

---

### Q3. Explain the typical folder structure of a Next.js (App Router) project.

**Answer:**

```
my-next-app/
├── app/
│   ├── layout.js          # Root layout (wraps all pages)
│   ├── page.js             # Route: '/'
│   ├── globals.css
│   ├── about/
│   │   └── page.js         # Route: '/about'
│   ├── blog/
│   │   ├── page.js         # Route: '/blog'
│   │   └── [slug]/
│   │       └── page.js     # Route: '/blog/:slug' (dynamic)
│   └── api/
│       └── users/
│           └── route.js     # API Route: '/api/users'
├── public/                  # Static assets (images, favicon)
├── components/               # Reusable components
├── next.config.js            # Next.js configuration
└── package.json
```

Key special files inside `app/`:
| File | Purpose |
|------|---------|
| `page.js` | Defines a publicly accessible route |
| `layout.js` | Shared UI that wraps child pages, persists across navigation |
| `loading.js` | Automatic loading UI (uses Suspense under the hood) |
| `error.js` | Automatic error boundary UI for that route segment |
| `not-found.js` | Custom 404 UI |
| `route.js` | Defines an API endpoint (Route Handler) |

---

### Q4. What is the purpose of `_app.js` and `_document.js` in the Pages Router?

**Answer:**
- **`_app.js`**: The top-level component that wraps **every page** — used for global layout, global CSS imports, context providers, persisting layout across page navigation.
- **`_document.js`**: Customizes the **HTML document structure** (`<html>`, `<head>`, `<body>` tags) — used rarely, mainly for things like setting `lang`, adding custom fonts, or injecting analytics scripts that must live outside React's render tree.

```jsx
// pages/_app.js
function MyApp({ Component, pageProps }) {
  return (
    <ThemeProvider>
      <Component {...pageProps} />
    </ThemeProvider>
  );
}
export default MyApp;

// pages/_document.js
import { Html, Head, Main, NextScript } from "next/document";

export default function Document() {
  return (
    <Html lang="en">
      <Head>
        <link rel="icon" href="/favicon.ico" />
      </Head>
      <body>
        <Main />
        <NextScript />
      </body>
    </Html>
  );
}
```

In the **App Router**, `layout.js` (root layout) replaces both of these — it defines the `<html>`/`<body>` tags directly and wraps all pages.

---

## 2. Rendering Strategies (SSR, SSG, ISR, CSR)

### Q5. What rendering strategies does Next.js support? Explain each one.

**Answer:**
Next.js uniquely supports **mixing multiple rendering strategies within the same app**, even on a per-route basis.

```mermaid
flowchart TB
    subgraph SSG["SSG — Static Site Generation"]
        S1["Built at BUILD time"] --> S2["Same HTML served to everyone"]
    end
    subgraph SSR["SSR — Server-Side Rendering"]
        R1["Rendered on EVERY request"] --> R2["Fresh HTML per request"]
    end
    subgraph ISR["ISR — Incremental Static Regeneration"]
        I1["Built at BUILD time"] --> I2["Re-generated in background after interval"]
    end
    subgraph CSR["CSR — Client-Side Rendering"]
        C1["Empty/minimal HTML shell"] --> C2["JS fetches data & renders in browser"]
    end
```

| Strategy | When HTML is generated | Best for | Pages Router API | App Router approach |
|----------|--------------------------|----------|----------------------|------------------------|
| **SSG** (Static Site Generation) | At **build time** | Marketing pages, blogs — content rarely changes | `getStaticProps` | `fetch()` with default caching (cached indefinitely) |
| **SSR** (Server-Side Rendering) | On **every request** | Dashboards, personalized content, frequently changing data | `getServerSideProps` | `fetch(url, { cache: 'no-store' })` |
| **ISR** (Incremental Static Regeneration) | At build time, then **regenerated periodically** | Product listings, news — content changes occasionally | `getStaticProps` + `revalidate` | `fetch(url, { next: { revalidate: 60 } })` |
| **CSR** (Client-Side Rendering) | In the **browser**, after JS loads | Highly interactive, user-specific dashboards (no SEO need) | `useEffect` + `fetch` | `"use client"` + `useEffect`/data libraries |

```jsx
// Pages Router examples

// SSG
export async function getStaticProps() {
  const data = await fetchData();
  return { props: { data } };
}

// SSR
export async function getServerSideProps() {
  const data = await fetchData();
  return { props: { data } };
}

// ISR
export async function getStaticProps() {
  const data = await fetchData();
  return { props: { data }, revalidate: 60 }; // regenerate every 60s
}
```

```jsx
// App Router equivalent (Server Component)
async function Page() {
  // SSG (default): cached indefinitely
  const staticData = await fetch("https://api.example.com/data");

  // SSR: no caching
  const freshData = await fetch("https://api.example.com/data", { cache: "no-store" });

  // ISR: revalidate every 60 seconds
  const isrData = await fetch("https://api.example.com/data", {
    next: { revalidate: 60 },
  });

  return <div>{/* render data */}</div>;
}
```

---

### Q6. What is Hydration? Why does Next.js sometimes throw "Hydration Mismatch" errors?

**Answer:**
**Hydration** is the process where React "attaches" event listeners and interactivity to the **static HTML** that was rendered on the server, turning it into a fully interactive React app in the browser — without re-rendering the DOM from scratch.

```mermaid
sequenceDiagram
    participant Server
    participant Browser
    Server->>Browser: Send pre-rendered static HTML
    Browser->>Browser: Display HTML immediately (fast First Paint)
    Browser->>Browser: Download React + page JS bundle
    Browser->>Browser: React "hydrates" — attaches event listeners
    Browser->>Browser: Page is now fully interactive
```

**Hydration Mismatch** occurs when the HTML rendered on the **server** doesn't match what React would render on the **client** during hydration. Common causes:
- Using browser-only APIs (`window`, `localStorage`) during render without checks.
- Rendering `Date.now()` or `Math.random()` directly (differs between server render time and client render time).
- Conditionally rendering based on `typeof window !== "undefined"` inconsistently.
- Browser extensions modifying the DOM before React hydrates.

```jsx
// ❌ Causes hydration mismatch — server and client render different times
function Clock() {
  return <p>{new Date().toLocaleTimeString()}</p>;
}

// ✅ Fix: render time only after mount (client-side)
function Clock() {
  const [time, setTime] = useState(null);
  useEffect(() => {
    setTime(new Date().toLocaleTimeString());
  }, []);
  return <p>{time ?? "Loading..."}</p>;
}
```

---

### Q7. What is the difference between `next/image` and a regular `<img>` tag?

**Answer:**
The built-in `<Image>` component (`next/image`) provides automatic optimizations that a plain `<img>` doesn't:

- **Automatic resizing & format conversion** (serves WebP/AVIF when supported).
- **Lazy loading by default** (images outside the viewport load only when scrolled into view).
- **Prevents layout shift** by requiring (or inferring) width/height, reserving space before the image loads.
- **Responsive `srcset` generation** automatically.

```jsx
import Image from "next/image";

function Avatar() {
  return (
    <Image
      src="/profile.jpg"
      alt="User profile picture"
      width={200}
      height={200}
      priority // disables lazy-loading for above-the-fold images (e.g., LCP image)
    />
  );
}
```

---

## 3. Routing (App Router vs Pages Router)

### Q8. How does File-based Routing work in Next.js?

**Answer:**
Instead of manually configuring routes (like React Router), Next.js maps your **file/folder structure directly to URL paths**.

```
Pages Router:                        App Router:
pages/index.js        → /            app/page.js              → /
pages/about.js         → /about       app/about/page.js         → /about
pages/blog/[slug].js   → /blog/:slug  app/blog/[slug]/page.js   → /blog/:slug
pages/blog/index.js    → /blog        app/blog/page.js          → /blog
```

---

### Q9. How do Dynamic Routes work? Explain `[slug]`, `[...slug]`, and `[[...slug]]`.

**Answer:**

| Syntax | Meaning | Example match |
|--------|---------|----------------|
| `[slug]` | Single dynamic segment | `/blog/[slug]` matches `/blog/hello-world` |
| `[...slug]` | Catch-all — matches **one or more** segments (array) | `/shop/[...slug]` matches `/shop/a`, `/shop/a/b`, `/shop/a/b/c` |
| `[[...slug]]` | Optional catch-all — also matches the **base route itself** | `/shop/[[...slug]]` matches `/shop`, `/shop/a`, `/shop/a/b` |

```jsx
// app/blog/[slug]/page.js
export default function BlogPost({ params }) {
  return <h1>Post: {params.slug}</h1>;
}

// app/shop/[...slug]/page.js
export default function Shop({ params }) {
  // params.slug is an array, e.g. ['clothing', 'shirts']
  return <p>Category path: {params.slug.join(" / ")}</p>;
}
```

---

### Q10. What are Layouts in the App Router? How do Nested Layouts work?

**Answer:**
A `layout.js` file defines UI **shared across multiple pages**, and — critically — it **persists across navigation** without re-rendering (e.g., a sidebar won't unmount/remount when navigating between sibling pages).

```jsx
// app/layout.js — Root layout (required, wraps everything)
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <Header />
        {children}
        <Footer />
      </body>
    </html>
  );
}

// app/dashboard/layout.js — Nested layout for /dashboard/*
export default function DashboardLayout({ children }) {
  return (
    <div className="dashboard-shell">
      <Sidebar />
      <main>{children}</main>
    </div>
  );
}
```

```mermaid
flowchart TD
    A["app/layout.js (Root)"] --> B["app/dashboard/layout.js"]
    B --> C["app/dashboard/page.js (/dashboard)"]
    B --> D["app/dashboard/settings/page.js (/dashboard/settings)"]
    A --> E["app/about/page.js (/about — no dashboard layout)"]
```
Navigating between `/dashboard` and `/dashboard/settings` keeps the `Sidebar` mounted and only swaps out the inner page content.

---

### Q11. What are Route Groups `(folderName)` and Parallel Routes `@folderName` in the App Router?

**Answer:**
- **Route Groups `(name)`**: Folders wrapped in parentheses **organize routes without affecting the URL path** — useful for grouping related routes or applying different layouts without adding a URL segment.

```
app/
├── (marketing)/
│   ├── layout.js      # layout only for marketing pages
│   ├── about/page.js   # URL: /about (NOT /marketing/about)
│   └── pricing/page.js # URL: /pricing
└── (shop)/
    ├── layout.js
    └── cart/page.js     # URL: /cart
```

- **Parallel Routes `@slotName`**: Render **multiple independent pages in the same layout simultaneously** (e.g., a dashboard with a main feed and a separate analytics panel, each with their own loading/error states).

```
app/dashboard/
├── layout.js
├── @feed/page.js
├── @analytics/page.js
└── page.js
```
```jsx
// app/dashboard/layout.js
export default function DashboardLayout({ children, feed, analytics }) {
  return (
    <>
      {children}
      {feed}
      {analytics}
    </>
  );
}
```

---

### Q12. What is the `useRouter` hook used for? How is navigation handled programmatically?

**Answer:**

```jsx
// App Router
"use client";
import { useRouter } from "next/navigation";

function LoginForm() {
  const router = useRouter();

  const handleSubmit = async () => {
    await login();
    router.push("/dashboard");   // navigate programmatically
    // router.replace("/dashboard"); // navigate without adding to history
    // router.back();                 // go back
    // router.refresh();              // re-fetch server data for current route
  };
}
```

```jsx
// Pages Router
import { useRouter } from "next/router";

function LoginForm() {
  const router = useRouter();
  const handleSubmit = async () => {
    await login();
    router.push("/dashboard");
  };
}
```

⚠️ **Common interview gotcha:** `next/navigation` (App Router) vs `next/router` (Pages Router) are **different imports with different APIs** — mixing them up is a classic mistake.

---

### Q13. What is the `<Link>` component? Why use it instead of `<a>`?

**Answer:**
`next/link` enables **client-side navigation** between routes without a full page reload, and automatically **prefetches** linked pages in the background (in production) for instant navigation.

```jsx
import Link from "next/link";

function Nav() {
  return (
    <nav>
      <Link href="/about">About</Link>
      <Link href="/blog/[slug]" as="/blog/hello-world">Blog Post</Link>
    </nav>
  );
}
```

Using a plain `<a>` tag would cause a **full page reload**, re-downloading all JS/CSS and losing client-side state — defeating the purpose of an SPA-like experience.

---

## 4. Server Components, Client Components & Data Fetching

### Q14. What are React Server Components (RSC)? How are they different from Client Components?

**Answer:**
**Server Components** (the App Router default) render **entirely on the server** — their JavaScript is never sent to the browser, only the resulting HTML/data. **Client Components** render on the server for the initial HTML too, but their JS **is** shipped to the browser and they hydrate to become interactive.

| | Server Components (default) | Client Components (`"use client"`) |
|---|-------------------------------|----------------------------------------|
| Where code runs | Server only | Server (initial render) + Browser (hydration & re-renders) |
| Can use hooks (`useState`, `useEffect`)? | ❌ No | ✅ Yes |
| Can access backend resources directly (DB, fs, secrets)? | ✅ Yes | ❌ No (must go through an API) |
| Ships JS to browser? | ❌ No (reduces bundle size) | ✅ Yes |
| Can use browser APIs (`window`, event listeners)? | ❌ No | ✅ Yes |

```jsx
// Server Component (default — no directive needed)
async function ProductList() {
  const products = await db.query("SELECT * FROM products"); // direct DB access!
  return (
    <ul>
      {products.map((p) => <li key={p.id}>{p.name}</li>)}
    </ul>
  );
}

// Client Component — needs interactivity (state, event handlers)
"use client";
import { useState } from "react";

function LikeButton() {
  const [liked, setLiked] = useState(false);
  return (
    <button onClick={() => setLiked(!liked)}>
      {liked ? "❤️ Liked" : "🤍 Like"}
    </button>
  );
}
```

```mermaid
flowchart TD
    A["Server Component: ProductList"] --> B["Client Component: LikeButton<br/>(use client)"]
    A --> C["Server Component: ReviewsSummary"]
    B --> D[JS bundle sent to browser for hydration]
    A -.->|"No JS sent"| E[Rendered HTML only]
    C -.->|"No JS sent"| E
```

**Interview Tip:** A common rule of thumb — start every component as a Server Component by default; add `"use client"` **only** when you need state, effects, browser APIs, or event handlers. Push Client Components as **far down the tree (as "leaves")** as possible to minimize the JS bundle.

---

### Q15. Can a Server Component import a Client Component? Can a Client Component import a Server Component?

**Answer:**
- **Server Component → Client Component**: ✅ Allowed and common (e.g., a server-rendered page importing an interactive button).
- **Client Component → Server Component (direct import)**: ❌ Not allowed — once you're inside a Client Component's module tree, everything below it is also treated as a Client Component.
- **Workaround:** Pass Server Components as `children`/props **into** a Client Component instead of importing them directly.

```jsx
// ✅ Valid pattern: Server Component passed as children to a Client Component
"use client";
function Modal({ children }) {
  const [isOpen, setIsOpen] = useState(false);
  return isOpen ? <div className="modal">{children}</div> : null;
}

// In a Server Component (e.g., page.js):
import Modal from "./Modal";
async function ServerContent() {
  const data = await fetchData();
  return <p>{data.text}</p>;
}

export default function Page() {
  return (
    <Modal>
      <ServerContent /> {/* Server Component rendered as a "slot" */}
    </Modal>
  );
}
```

---

### Q16. How does data fetching work in Server Components? What is request deduplication?

**Answer:**
Server Components can use **`async`/`await` directly** in the component body — no `useEffect`, no loading state boilerplate needed for the initial render.

```jsx
async function getUser(id) {
  const res = await fetch(`https://api.example.com/users/${id}`);
  return res.json();
}

export default async function UserPage({ params }) {
  const user = await getUser(params.id);
  return <h1>{user.name}</h1>;
}
```

**Request deduplication:** If multiple components in the same render tree call `fetch()` with the **same URL and options**, Next.js automatically **deduplicates** these into a single request — you don't need to manually lift the fetch call up and pass data down as props.

```jsx
// Both components can independently fetch the same URL —
// Next.js merges them into ONE network request automatically.
async function Header() {
  const user = await fetch("https://api.example.com/user/1").then(r => r.json());
  return <p>{user.name}</p>;
}
async function Sidebar() {
  const user = await fetch("https://api.example.com/user/1").then(r => r.json());
  return <p>{user.email}</p>;
}
```

---

### Q17. How do `loading.js` and `error.js` work in the App Router?

**Answer:**
These are special files Next.js automatically wraps around your route segment using **Suspense** (`loading.js`) and an **Error Boundary** (`error.js`) — no manual setup required.

```jsx
// app/dashboard/loading.js — shown automatically while the page (or its data) loads
export default function Loading() {
  return <p>Loading dashboard...</p>;
}

// app/dashboard/error.js — shown automatically if the page throws an error
"use client"; // error.js must be a Client Component
export default function Error({ error, reset }) {
  return (
    <div>
      <p>Something went wrong: {error.message}</p>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}
```

```mermaid
flowchart LR
    A[User navigates to /dashboard] --> B{Data still loading?}
    B -->|Yes| C[Shows loading.js automatically]
    B -->|No, error thrown| D[Shows error.js automatically]
    B -->|No, success| E[Renders page.js]
```

---

### Q18. What is `generateStaticParams`? How does it relate to `getStaticPaths`?

**Answer:**
`generateStaticParams` (App Router) tells Next.js **which dynamic route values to pre-render at build time** — the App Router equivalent of `getStaticPaths` (Pages Router).

```jsx
// App Router — app/blog/[slug]/page.js
export async function generateStaticParams() {
  const posts = await getAllPosts();
  return posts.map((post) => ({ slug: post.slug }));
}

export default async function BlogPost({ params }) {
  const post = await getPost(params.slug);
  return <article>{post.content}</article>;
}
```

```jsx
// Pages Router equivalent
export async function getStaticPaths() {
  const posts = await getAllPosts();
  return {
    paths: posts.map((post) => ({ params: { slug: post.slug } })),
    fallback: false, // or 'blocking' / true
  };
}
export async function getStaticProps({ params }) {
  const post = await getPost(params.slug);
  return { props: { post } };
}
```

**`fallback` options (Pages Router):**
- `false` — unlisted paths return a 404.
- `true` — unlisted paths render a fallback/loading state, then generate the page on first request.
- `'blocking'` — unlisted paths are server-rendered on first request (no fallback flash), then cached.

---

## 5. API Routes & Server Actions

### Q19. How do you create an API endpoint in Next.js? (Pages Router vs App Router)

**Answer:**

```js
// Pages Router — pages/api/users.js
export default function handler(req, res) {
  if (req.method === "GET") {
    res.status(200).json({ users: [] });
  } else if (req.method === "POST") {
    const newUser = req.body;
    res.status(201).json(newUser);
  } else {
    res.status(405).json({ message: "Method not allowed" });
  }
}
```

```js
// App Router — app/api/users/route.js (Route Handlers)
export async function GET(request) {
  return Response.json({ users: [] });
}

export async function POST(request) {
  const body = await request.json();
  return Response.json(body, { status: 201 });
}
```

**Key difference:** App Router Route Handlers export **one function per HTTP method** (`GET`, `POST`, `PUT`, `DELETE`, etc.), using the standard Web `Request`/`Response` APIs instead of Express-style `req`/`res`.

---

### Q20. What are Server Actions? How do they differ from API Routes?

**Answer:**
Server Actions (stable since Next.js 14) are **async functions that run on the server** but can be called **directly from Client (or Server) Components** — typically for form submissions and mutations — without manually creating an API route.

```jsx
// app/actions.js
"use server";

export async function createPost(formData) {
  const title = formData.get("title");
  await db.posts.create({ title });
  revalidatePath("/posts"); // re-validate cached data for that route
}
```

```jsx
// app/new-post/page.js
import { createPost } from "../actions";

export default function NewPostPage() {
  return (
    <form action={createPost}>
      <input name="title" />
      <button type="submit">Create Post</button>
    </form>
  );
}
```

| | API Routes | Server Actions |
|---|------------|-------------------|
| Invoked via | HTTP request (`fetch('/api/...')`) | Direct function call from a component |
| Boilerplate | Define route + fetch call on client | Single function, called like a regular JS function |
| Use case | Public APIs, webhooks, third-party integrations | Form submissions, internal mutations within your app |
| Works without JS? | No (needs `fetch`) | ✅ Yes, when used with `<form action={...}>` (progressive enhancement) |

---

### Q21. What is `revalidatePath` and `revalidateTag`? How do they relate to caching?

**Answer:**
Both are used to **manually invalidate cached data** after a mutation, ensuring users see fresh data instead of stale cached content (commonly used inside Server Actions or Route Handlers).

```jsx
"use server";
import { revalidatePath, revalidateTag } from "next/cache";

export async function updateProfile(formData) {
  await db.users.update(/* ... */);

  revalidatePath("/profile");       // re-fetch & re-render this specific route
  revalidateTag("user-profile");    // invalidate all fetches tagged with this tag
}

// Tagging a fetch call so it can be targeted by revalidateTag later
async function getProfile(id) {
  const res = await fetch(`/api/users/${id}`, {
    next: { tags: ["user-profile"] },
  });
  return res.json();
}
```

---

## 6. Caching Strategies (Deep Dive)

> Caching is one of the most asked — and most confusing — Next.js topics in interviews. This section covers the **four caching layers**, all APIs, revalidation strategies, and the major shift between Next.js 14→15→16.

---

### Q29. What are the four caching layers in Next.js? Give an overview of each.

**Answer:**
Next.js has four distinct, layered caching mechanisms — each with a different scope, lifetime, and purpose.

```mermaid
flowchart TB
    subgraph Layer1["① Request Memoization (per render)"]
        R1["Same fetch() URL called multiple times<br/>in one render → only ONE real network call"]
    end
    subgraph Layer2["② Data Cache (persistent, cross-request)"]
        R2["Stores fetch() responses on the server<br/>Persists across users & deployments"]
    end
    subgraph Layer3["③ Full Route Cache (server-side HTML cache)"]
        R3["Caches rendered HTML + RSC payload<br/>for entire static routes at build time"]
    end
    subgraph Layer4["④ Router Cache (client-side, in-memory)"]
        R4["Browser-side RSC payload cache<br/>Powers instant back/forward navigation"]
    end

    Layer1 --> Layer2 --> Layer3 --> Layer4
```

| Cache | Where | Lifetime | What it stores |
|-------|--------|----------|----------------|
| **Request Memoization** | Server, per request | Single render pass (wiped after) | Deduped `fetch()` results within one render tree |
| **Data Cache** | Server (filesystem/persistent) | Persistent (until revalidated or expired) | `fetch()` responses / `unstable_cache` / `use cache` results |
| **Full Route Cache** | Server | Persistent (until route revalidated) | Rendered HTML + RSC payload for static routes |
| **Router Cache** | Client (in-memory) | Session (or until refresh/expiry) | RSC payloads per route segment — enables instant navigation |

---

### Q30. What is Request Memoization? How is it different from the Data Cache?

**Answer:**
**Request Memoization** is React's built-in deduplication of `fetch()` calls **within a single render pass**. If two Server Components in the same tree both call `fetch("https://api.example.com/user/1")`, only **one** actual HTTP request is made — the second call returns the cached result from the first.

- Lives for **one server request only** — wiped after the render completes.
- Opt out with `AbortController` or by using a unique URL each time.

```mermaid
sequenceDiagram
    participant Header as Header (SC)
    participant Sidebar as Sidebar (SC)
    participant Cache as Memoization Cache
    participant API as External API

    Header->>Cache: fetch("/api/user/1") — MISS
    Cache->>API: Makes network request
    API-->>Cache: Response stored
    Cache-->>Header: Returns data

    Sidebar->>Cache: fetch("/api/user/1") — HIT (same render)
    Cache-->>Sidebar: Returns cached data (no network call!)
```

**Data Cache** is different — it's **persistent across requests and users**, stored on the server's filesystem, and survives server restarts (in Vercel deployments). Memoization is only within one render; the Data Cache is across many renders/requests over time.

```typescript
// Both components call the same URL in the same render tree
// Next.js automatically deduplicates — only ONE network call happens
async function Header() {
  const user = await fetch("https://api.example.com/user/1").then(r => r.json());
  return <p>{user.name}</p>;
}

async function Sidebar() {
  const user = await fetch("https://api.example.com/user/1").then(r => r.json()); // ← deduplicated
  return <p>{user.role}</p>;
}
```

For **non-`fetch`** functions (ORMs, DB queries), use React's `cache()` to get the same deduplication:

```typescript
import { cache } from "react";
import { db } from "@/lib/db";

// Wrap with React cache() for memoization within a render
export const getUser = cache(async (id: string) => {
  return db.users.findUnique({ where: { id } });
});
```

---

### Q31. How does the Data Cache work? What changed between Next.js 14, 15, and 16?

**Answer:**
The Data Cache stores `fetch()` responses persistently on the server — shared across multiple users and requests.

**⚠️ Critical: The default caching behavior changed across major versions:**

```mermaid
flowchart LR
    subgraph v14["Next.js 13/14 (old default)"]
        A["fetch() → CACHED by default<br/>Must opt OUT with { cache: 'no-store' }"]
    end
    subgraph v15["Next.js 15"]
        B["fetch() → NOT cached by default<br/>Must opt IN with { cache: 'force-cache' }"]
    end
    subgraph v16["Next.js 16 (current)"]
        C["fetch() → NOT cached by default<br/>Explicit caching via 'use cache' directive<br/>(new Cache Components model)"]
    end
    v14 --> v15 --> v16
```

```typescript
// ─── Next.js 13/14 behavior ───────────────────────────────────
// Cached by default (indefinitely!)
const data = await fetch("https://api.example.com/posts");

// Opt OUT to get fresh data every request
const fresh = await fetch("https://api.example.com/posts", { cache: "no-store" });

// ISR: revalidate every 60 seconds
const isr = await fetch("https://api.example.com/posts", { next: { revalidate: 60 } });


// ─── Next.js 15 behavior ──────────────────────────────────────
// NOT cached by default
const data = await fetch("https://api.example.com/posts");

// Opt IN to cache indefinitely
const cached = await fetch("https://api.example.com/posts", { cache: "force-cache" });

// ISR still works the same
const isr = await fetch("https://api.example.com/posts", { next: { revalidate: 60 } });


// ─── Next.js 16 behavior (with Cache Components) ─────────────
// NOT cached by default — same as v15
// New preferred model: use 'use cache' directive
```

**Interview tip:** This change from v14→v15 (caching opt-out → opt-in) was one of the most significant breaking changes in Next.js history and is a **very commonly asked interview question**. Always mention this reversal.

---

### Q32. What is `unstable_cache`? When do you use it instead of `fetch()` caching?

**Answer:**
`unstable_cache` caches the result of **any async function** — including database queries, ORM calls, or any non-`fetch` operation — with the same revalidation mechanisms as `fetch()`. Despite the name, it is stable in practice (the "unstable" prefix means it may be renamed in a future version).

```typescript
import { unstable_cache } from "next/cache";
import { db } from "@/lib/db";

// Cache a DB query for 1 hour, tagged for on-demand invalidation
export const getCachedUser = unstable_cache(
  async (id: string) => {
    return db.users.findUnique({ where: { id } }); // direct DB call
  },
  ["user-by-id"],          // cache key prefix (must be unique)
  {
    tags: ["user"],        // tag for revalidateTag("user")
    revalidate: 3600,      // revalidate after 1 hour
  }
);

// Usage in a Server Component
async function UserCard({ userId }: { userId: string }) {
  const user = await getCachedUser(userId); // result cached
  return <p>{user?.name}</p>;
}
```

**Use `unstable_cache` when:**
- You're using an ORM (Prisma, Drizzle) or calling a DB directly (not via `fetch()`).
- You need to cache the result of any expensive computation.
- You want tag-based on-demand invalidation for non-HTTP data.

---

### Q33. What is `'use cache'` directive? (Next.js 16 Cache Components)

**Answer:**
Introduced as a beta in Next.js 16 (enabled via `cacheComponents: true` in `next.config`), `'use cache'` is a new **explicit caching directive** — similar to `'use client'` and `'use server'` — that can be placed at the file, component, or function level to mark its output as cacheable.

It replaces the implicit, confusing caching behaviour of the old model with **explicit opt-in caching**.

```typescript
// next.config.ts — enable Cache Components
import type { NextConfig } from "next";
const nextConfig: NextConfig = { cacheComponents: true };
export default nextConfig;
```

```typescript
// File level — every export in this file is cached
"use cache";

export default async function BlogPage() {
  const posts = await getPosts(); // result cached
  return <div>{/* render posts */}</div>;
}
```

```typescript
// Component level — only this component's output is cached
import { cacheLife } from "next/cache";

export async function ProductList() {
  "use cache";
  cacheLife("hours"); // built-in cache profile

  const products = await fetchProducts();
  return <ul>{products.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

```typescript
// Function level — cache only the data-fetching function
export async function getPopularPosts() {
  "use cache";
  cacheLife("days");

  return db.posts.findMany({ orderBy: { views: "desc" }, take: 10 });
}
```

**Cache key generation** for `'use cache'` is automatic — Next.js serializes the function's inputs (arguments + closed-over variables), the function ID (its location in code), and the Build ID into a cache key. Different inputs = different cache entries.

```typescript
// Different userId → different cache entry automatically
async function Component({ userId }: { userId: string }) {
  const getData = async (filter: string) => {
    "use cache";
    // Cache key = userId (closure) + filter (arg) + function ID
    return fetch(`/api/users/${userId}/data?filter=${filter}`);
  };
  return getData("active");
}
```

---

### Q34. What is `cacheLife`? Explain the built-in cache profiles.

**Answer:**
`cacheLife` is used inside a `'use cache'` scope to configure **how long** the cached result is valid. It accepts a named profile string or a custom object with three timing properties.

```typescript
"use cache";
import { cacheLife } from "next/cache";

export default async function Page() {
  cacheLife("days"); // use a named profile
  const data = await fetchData();
  return <div>{data}</div>;
}
```

**Built-in cache profiles:**

| Profile | `stale` (client-side) | `revalidate` (server refresh interval) | `expire` (max age) |
|---------|----------------------|----------------------------------------|---------------------|
| `"seconds"` | ~0s | ~1s | ~1min |
| `"minutes"` | ~1min | ~1min | ~1hr |
| `"hours"` | ~1hr | ~1hr | ~1day |
| `"days"` | ~1day | ~1day | ~1week |
| `"weeks"` | ~1week | ~1week | ~1month |
| `"max"` | ~1year | ~1year | ~1year |

**Three timing properties explained:**
- **`stale`**: How long the **client** shows the cached result without checking the server — instant navigation during this window.
- **`revalidate`**: After this duration, a **background refresh** is triggered on next access (stale-while-revalidate pattern).
- **`expire`**: After this duration with no requests, the entry is **purged** and the next request waits for fresh content.

```typescript
// Custom profile for a one-off case
export default async function Page() {
  "use cache";
  cacheLife({
    stale: 3600,      // client: 1 hour
    revalidate: 900,  // server background refresh: 15 min
    expire: 86400,    // purge after: 1 day
  });
  return <div>...</div>;
}
```

---

### Q35. What is the Full Route Cache? When is a route statically cached vs dynamically rendered?

**Answer:**
The **Full Route Cache** caches the **complete rendered HTML and RSC (React Server Component) payload** of a route on the server at **build time** (for static routes). This is what makes pre-rendered pages load instantly — the server doesn't render anything fresh per request.

```mermaid
flowchart TD
    A[next build] --> B{Route uses dynamic APIs?<br/>cookies, headers, searchParams, etc.}
    B -->|No| C[Static Route: HTML cached in Full Route Cache]
    B -->|Yes| D[Dynamic Route: rendered per request, NOT cached in Full Route Cache]
    C --> E[Served instantly to all users from cache]
    D --> F[Rendered fresh for every request]
```

**What makes a route dynamic (opts out of Full Route Cache)?**
- Using `cookies()`, `headers()`, `useSearchParams()` — request-time APIs.
- `fetch()` with `{ cache: 'no-store' }` or `revalidate: 0`.
- Route Segment Config: `export const dynamic = 'force-dynamic'`.

**What makes a route static (stays in Full Route Cache)?**
- No dynamic APIs used.
- All `fetch()` calls are cached.
- Route Segment Config: `export const dynamic = 'force-static'`.

```typescript
// Route Segment Config — force the entire route to be static or dynamic
export const dynamic = "force-dynamic"; // always re-render per request
// or
export const dynamic = "force-static";  // always pre-render, even if cookies() is called (returns empty)
// or
export const revalidate = 60;            // ISR — regenerate every 60s
```

---

### Q36. What is the Router Cache (Client-Side Cache)?

**Answer:**
The **Router Cache** is an **in-memory, client-side cache** that stores RSC payloads for route segments already visited (or prefetched via `<Link>`) — enabling **instant navigation** and preserving scroll position and state as you move between pages.

```mermaid
sequenceDiagram
    participant User
    participant RouterCache as Router Cache (Browser Memory)
    participant Server

    User->>RouterCache: Navigate to /blog — MISS
    RouterCache->>Server: Request RSC payload
    Server-->>RouterCache: RSC payload stored
    RouterCache-->>User: Page rendered

    User->>RouterCache: Navigate back to /blog — HIT
    RouterCache-->>User: Instant render from cache (no server request)
```

**Key behaviours:**
- Static segments cached for the **browser session** (cleared on full refresh).
- Dynamic segments: cached for **30 seconds** (Next.js 14+) by default.
- `router.refresh()` invalidates the Router Cache and triggers a fresh server fetch.
- Calling `revalidatePath()` or `revalidateTag()` inside a Server Action also invalidates the Router Cache for that path.

**Controlling the stale time via `staleTimes`** (Next.js 14.2+):
```typescript
// next.config.ts
const nextConfig = {
  experimental: {
    staleTimes: {
      dynamic: 30,   // seconds — dynamic routes
      static: 180,   // seconds — static routes (default: 5 min)
    },
  },
};
```

---

### Q37. What are the two types of revalidation? Compare time-based and on-demand revalidation.

**Answer:**
Revalidation is how you **refresh stale cached data** without a full rebuild.

```mermaid
flowchart LR
    subgraph TimeBased["⏱ Time-Based Revalidation (ISR)"]
        T1["Set a revalidate interval<br/>(e.g. every 60s)"]
        T2["After interval, next request<br/>triggers background regeneration"]
        T3["Stale response served until<br/>new version is ready"]
        T1 --> T2 --> T3
    end
    subgraph OnDemand["🎯 On-Demand Revalidation"]
        O1["Mutation happens<br/>(e.g. CMS publish, form submit)"]
        O2["Call revalidateTag or<br/>revalidatePath"]
        O3["Cache entries invalidated immediately<br/>next request gets fresh data"]
        O1 --> O2 --> O3
    end
```

**Time-based (ISR):**
```typescript
// Per fetch call
const data = await fetch("https://api.example.com/posts", {
  next: { revalidate: 60 }, // revalidate every 60 seconds
});

// Route-level (applies to all fetches in the route)
export const revalidate = 3600; // every hour
```

**On-demand via tags:**
```typescript
// 1. Tag the data when fetching
const posts = await fetch("https://api.example.com/posts", {
  next: { tags: ["posts", "blog"] },
});

// 2. Invalidate by tag after a mutation (inside Server Action or Route Handler)
import { revalidateTag } from "next/cache";

export async function createPost(formData: FormData) {
  "use server";
  await db.posts.create({ title: formData.get("title") as string });
  revalidateTag("posts"); // all fetches tagged "posts" are now stale
}
```

**On-demand via path:**
```typescript
import { revalidatePath } from "next/cache";

export async function updateProfile(formData: FormData) {
  "use server";
  await db.users.update(/* ... */);
  revalidatePath("/profile");          // invalidate a specific path
  revalidatePath("/users", "layout");  // invalidate a layout (and all pages under it)
  revalidatePath("/", "layout");       // invalidate the entire app
}
```

---

### Q38. What is Route Segment Config for caching? Explain `dynamic`, `revalidate`, and `fetchCache`.

**Answer:**
Route Segment Config is a set of **exported constants** from a `page.js`, `layout.js`, or `route.js` file that controls how Next.js caches and renders that entire route segment.

```typescript
// app/dashboard/page.tsx

// How the route renders
export const dynamic = "auto";
// 'auto'          → default: cache as much as possible
// 'force-dynamic' → always render at request time (like SSR)
// 'force-static'  → always pre-render (dynamic APIs return empty values)
// 'error'         → throw if any dynamic usage is detected (strict static)

// ISR: revalidate the entire route every N seconds
export const revalidate = 60;
// false (default) → cache indefinitely
// 0               → always dynamic
// number          → ISR interval in seconds

// Override default cache behavior for ALL fetches in this route
export const fetchCache = "auto";
// 'auto'           → default behavior
// 'force-no-store' → never cache any fetch in this route
// 'force-cache'    → cache all fetches regardless of their own settings
// 'only-cache'     → error if any fetch tries to opt out of caching
// 'only-no-store'  → error if any fetch tries to opt into caching

// Override the runtime
export const runtime = "nodejs"; // or 'edge'
```

**When to use `dynamic = 'force-dynamic'`:** When a route must always reflect the latest data (e.g., a real-time dashboard, user-specific content that changes frequently).

**When to use `revalidate = N`:** For ISR-style routes like blog posts, product listings, or news pages that update on a schedule.

---

### Q39. How do you cache non-`fetch` data (DB queries, ORMs)? What is the `React.cache()` pattern?

**Answer:**
Since `unstable_cache` and `'use cache'` persist data across requests (in the Data Cache), and `React.cache()` deduplicates within a single render, the two serve different purposes:

```typescript
import { cache } from "react";
import { unstable_cache } from "next/cache";
import { db } from "@/lib/db";

// React cache() — deduplication ONLY within one render pass (like fetch memoization)
// Use this when you don't want to persist across requests, just avoid redundant calls in one render
export const getUserOnce = cache(async (id: string) => {
  return db.users.findUnique({ where: { id } });
});

// unstable_cache — persistent Data Cache (across requests & users)
// Use this when the query result can be safely shared and cached
export const getCachedUser = unstable_cache(
  async (id: string) => db.users.findUnique({ where: { id } }),
  ["user"],
  { revalidate: 3600, tags: ["user"] }
);
```

**Preloading pattern** — start fetching before awaiting:

```typescript
import { cache } from "react";
import "server-only";

export const getUser = cache(async (id: string) => {
  return db.users.findUnique({ where: { id } });
});

// Kick off fetch early without awaiting — data is ready by the time it's needed
export const preloadUser = (id: string) => {
  void getUser(id);
};

// In a page
export default async function Page({ params }: { params: { id: string } }) {
  preloadUser(params.id);         // starts immediately
  const isAllowed = await checkPermission(params.id); // runs in parallel
  if (!isAllowed) redirect("/403");
  const user = await getUser(params.id); // already in flight, returns fast
  return <UserProfile user={user} />;
}
```

---

### Q40. How does caching work in Development vs Production?

**Answer:**
This trips up many developers — caching behaves **very differently** between `next dev` and `next build` + `next start`.

| Behavior | Development (`next dev`) | Production (`next build` + `next start`) |
|----------|--------------------------|------------------------------------------|
| Full Route Cache | ❌ Disabled — routes always render fresh | ✅ Enabled — static routes cached at build |
| Data Cache | ❌ `fetch()` not persisted by default | ✅ Cached per configuration |
| Request Memoization | ✅ Active | ✅ Active |
| Router Cache | ✅ Active | ✅ Active |

**Why:** Development mode intentionally disables persistent caching so you always see your latest changes — you'd never want to restart the dev server just to see a data update. Always **test caching behaviour in a production build** (`next build && next start`) before assuming production will behave like dev.

---

### Q41. How do you opt OUT of caching at various levels?

**Answer:**
```typescript
// 1. Per fetch call — opt out of Data Cache
const data = await fetch("https://api.example.com/data", {
  cache: "no-store",    // Next.js 15+ default for fetch
});

// 2. Route-level — force entire route to be dynamic
export const dynamic = "force-dynamic";
// or
export const revalidate = 0;

// 3. Dynamic APIs — using any of these automatically opts the route out:
import { cookies, headers } from "next/headers";
const cookieStore = await cookies(); // route becomes dynamic
const headerStore = await headers(); // route becomes dynamic

// 4. Route Handler — dynamic by default in Next.js 15+ for POST/PUT/DELETE
// For GET handlers, they're static by default unless:
export const dynamic = "force-dynamic";
```

---

### Q42. What is Partial Pre-Rendering (PPR)?

**Answer:**
**Partial Pre-Rendering (PPR)** is a Next.js rendering model that combines SSG and SSR in a single route — the **static shell** of a page (header, sidebar, layout) is pre-rendered and cached, while **dynamic "holes"** (e.g., a personalized feed, live stock price) are streamed in at request time using `<Suspense>` boundaries.

```mermaid
flowchart LR
    A[Request for /dashboard] --> B[Static shell served instantly from cache]
    B --> C[Dynamic <Suspense> holes streamed from server]
    C --> D[Complete interactive page]
```

```typescript
// app/dashboard/page.tsx — PPR in action
import { Suspense } from "react";

export default function Dashboard() {
  return (
    <>
      <StaticHeader />           {/* pre-rendered, served from cache instantly */}
      <StaticNavbar />           {/* pre-rendered */}

      <Suspense fallback={<Skeleton />}>
        <DynamicUserFeed />     {/* dynamic, streamed per-request */}
      </Suspense>

      <Suspense fallback={<Skeleton />}>
        <LivePriceWidget />     {/* dynamic, streamed per-request */}
      </Suspense>
    </>
  );
}
```

In Next.js 16, PPR is deeply integrated with Cache Components (`'use cache'` directive). With `cacheComponents: true`, components that are `use cache`-d form the static shell, and everything else is dynamic by default.

---

## 7. Performance & Optimization

### Q43. What automatic optimizations does Next.js provide out of the box?

**Answer:**
- **Automatic code splitting** — each route/page only loads the JS it needs.
- **Image Optimization** (`next/image`) — resizing, modern formats, lazy loading (see Q7).
- **Font Optimization** (`next/font`) — self-hosts Google/local fonts, eliminating extra network requests and layout shift from font loading.
- **Prefetching** — `<Link>` automatically prefetches linked pages in the viewport during idle time.
- **Streaming SSR** — sends HTML to the browser in chunks as it becomes ready (via Suspense), instead of waiting for the entire page to render.
- **Script Optimization** (`next/script`) — controls loading priority of third-party scripts (`beforeInteractive`, `afterInteractive`, `lazyOnload`).

```jsx
import { Inter } from "next/font/google";
const inter = Inter({ subsets: ["latin"] });

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={inter.className}>
      <body>{children}</body>
    </html>
  );
}
```

---

### Q44. What is Streaming SSR? How does `Suspense` integrate with it?

**Answer:**
Instead of waiting for **all** data on a page to be ready before sending any HTML, Next.js can **stream** the page in pieces — sending the parts that are ready immediately while slower parts "pop in" later, wrapped in `<Suspense>`.

```jsx
import { Suspense } from "react";

export default function Page() {
  return (
    <div>
      <Header /> {/* renders immediately */}
      <Suspense fallback={<p>Loading comments...</p>}>
        <Comments /> {/* slow data fetch — streamed in when ready */}
      </Suspense>
    </div>
  );
}
```

```mermaid
sequenceDiagram
    participant Server
    participant Browser
    Server->>Browser: Stream: Header HTML (ready immediately)
    Server->>Browser: Stream: Loading fallback for Comments
    Note over Server: Comments data fetch completes
    Server->>Browser: Stream: Actual Comments HTML (replaces fallback)
```

This improves **perceived performance** — users see meaningful content sooner instead of a blank screen while the slowest data dependency loads.

---

### Q45. What is the difference between `next export` (static export) and a regular Next.js deployment?

**Answer:**
- **`next build` + server deployment**: Supports the full feature set — SSR, ISR, API routes, Server Actions, middleware — requires a Node.js server (or platform like Vercel) to run.
- **`next export` (static export, `output: 'export'`)**: Generates a folder of pure static HTML/CSS/JS files that can be hosted anywhere (S3, GitHub Pages, any static host) — but **disables** SSR, ISR, API routes, and Server Actions, since there's no server to run them.

Use static export only for fully static sites with no server-dependent features.

---

## 8. Middleware, Auth & Deployment

### Q46. What is Next.js Middleware? Give a practical use case.

**Answer:**
Middleware runs **before a request completes**, at the edge, letting you modify the response, redirect, rewrite, or block requests based on conditions (auth, geolocation, A/B testing) — before the page/route is even rendered.

```js
// middleware.js (at project root)
import { NextResponse } from "next/server";

export function middleware(request) {
  const token = request.cookies.get("authToken");

  if (!token && request.nextUrl.pathname.startsWith("/dashboard")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"], // only run middleware on these paths
};
```

**Common use cases:** authentication/authorization guards, A/B testing, geolocation-based redirects, bot detection, rewriting URLs, setting custom headers.

---

### Q47. How is authentication typically handled in Next.js?

**Answer:**
There's no single built-in auth system — common approaches:

1. **NextAuth.js / Auth.js** — popular library handling OAuth providers, sessions, JWTs out of the box.
2. **Custom JWT/session cookies** — set an HTTP-only cookie on login, verify it in Middleware or Server Components.
3. **Third-party providers** — Clerk, Auth0, Firebase Auth, Supabase Auth.

```jsx
// Reading session in a Server Component (conceptual example with a cookie-based session)
import { cookies } from "next/headers";

export default async function ProfilePage() {
  const token = cookies().get("session")?.value;
  const user = token ? await verifySession(token) : null;

  if (!user) {
    redirect("/login");
  }

  return <p>Welcome, {user.name}</p>;
}
```

---

### Q48. What is the difference between Edge Runtime and Node.js Runtime in Next.js?

**Answer:**

| | Edge Runtime | Node.js Runtime |
|---|---------------|--------------------|
| Where it runs | Distributed at CDN edge locations, closer to users | Traditional server/serverless function |
| Startup time | Extremely fast (lightweight, no cold starts) | Slower cold starts (especially serverless) |
| API support | Limited subset of Web APIs (no full Node.js APIs like `fs`) | Full Node.js API access |
| Use case | Middleware, lightweight personalization/auth checks | Database connections, heavy computation, full npm package support |

```js
// Opting a Route Handler into the Edge runtime
export const runtime = "edge"; // or "nodejs" (default)

export async function GET() {
  return Response.json({ message: "Running at the edge!" });
}
```

---

### Q49. How does Next.js handle environment variables? What's the difference between `NEXT_PUBLIC_` prefixed and regular variables?

**Answer:**
- Variables in `.env.local` (or `.env`, `.env.production`, etc.) without a prefix are available **only on the server** — never exposed to the browser bundle. Safe for secrets (API keys, DB credentials).
- Variables prefixed with **`NEXT_PUBLIC_`** are **inlined into the client-side JS bundle** at build time, making them accessible in the browser — use only for non-sensitive values.

```bash
# .env.local
DATABASE_URL=postgres://...        # server-only, safe
NEXT_PUBLIC_GA_ID=G-XXXXXXX         # exposed to browser, must NOT be sensitive
```

```jsx
// Server Component or API route — works
console.log(process.env.DATABASE_URL);

// Client Component — only NEXT_PUBLIC_ vars are accessible
"use client";
console.log(process.env.NEXT_PUBLIC_GA_ID); // ✅ works
console.log(process.env.DATABASE_URL);       // ❌ undefined in the browser
```

⚠️ **Common interview gotcha:** Forgetting the `NEXT_PUBLIC_` prefix means the variable will be `undefined` on the client — a frequent real-world debugging scenario.

---

## 9. Quick Revision Cheatsheet

```mermaid
mindmap
  root((Next.js))
    Basics
      Framework on top of React
      File-based routing
      App Router vs Pages Router
    Rendering
      SSG - build time
      SSR - every request
      ISR - revalidate interval
      CSR - browser only
      Hydration & mismatches
      PPR - static shell + dynamic holes
    Routing
      Dynamic routes - slug
      Catch-all - dots-slug
      Nested layouts
      Route groups - parens
      Parallel routes - at-slot
    Components
      Server Components default
      Client Components - use client
      Composition rules
    Caching - FOUR LAYERS
      Request Memoization - per render
      Data Cache - persistent server
      Full Route Cache - HTML cache
      Router Cache - client memory
      unstable_cache for non-fetch
      use cache directive - v16
      cacheLife profiles
      revalidateTag on-demand
      revalidatePath on-demand
      Time-based ISR
    Data & Mutations
      async/await in Server Components
      Server Actions - use server
      API Routes - Route Handlers
    Performance
      next/image, next/font
      Streaming SSR + Suspense
      Code splitting
      Edge vs Node runtime
    Infra
      Middleware - proxy in v16
      Env variables - NEXT_PUBLIC
      Static export limitations
```

### 🔑 Most Important Things to Remember (0–5 yrs)

1. **Four caching layers** — Request Memoization, Data Cache, Full Route Cache, Router Cache. Know what each stores and how long.
2. **Caching defaults changed** — v13/14 cached `fetch()` by default; v15 reversed this (no cache by default); v16 introduces explicit `'use cache'` directive. This is a **very commonly asked question**.
3. **`revalidateTag` + `revalidatePath`** — know when and where to call them (inside Server Actions or Route Handlers after mutations).
4. **`unstable_cache`** is for non-`fetch` data (DB queries, ORMs) — same revalidation model as `fetch()` with tags.
5. **Server Components are the default in the App Router** — add `"use client"` only when you need interactivity, hooks, or browser APIs.
6. **Know all four rendering strategies cold** (SSG/SSR/ISR/CSR) — nearly every Next.js interview asks this.
7. **`next/image` and `next/font`** directly improve Core Web Vitals (LCP, CLS).
8. **Server Actions vs API Routes** — Server Actions for internal mutations, API Routes for public/external endpoints.
9. **`NEXT_PUBLIC_` prefix** — a small detail asked surprisingly often.
10. **PPR (Partial Pre-Rendering)** — the future model combining static shells with dynamic streaming holes.

---

## 📝 How to Use This File

- Read one section per day, attempt to answer **before** reading the explanation.
- For each "Answer", try writing your **own version of the code example** from scratch.
- Add new questions you encounter in real interviews to keep this growing as a personal reference.

---

## 10. 📋 Release-wise Major Changes (Quick Notes)

> Use this as a last-minute revision of what changed across major Next.js versions — interviewers at companies with older codebases often ask "what's new in Next.js X?" or "what changed between X and Y?"

---

### 🟢 Next.js 13 (October 2022) — The App Router Era Begins

- **App Router introduced** (`app/` directory) as beta alongside the existing Pages Router — the biggest architectural shift in Next.js history.
- **React Server Components** (RSC) — default in App Router; components render on the server, no JS shipped to browser.
- **Nested Layouts** (`layout.js`) — persistent UI that survives navigation without remounting.
- **Streaming + Suspense** — stream HTML in chunks to the browser as it becomes ready.
- **`loading.js` / `error.js`** — automatic loading/error UI conventions.
- **Turbopack** introduced as alpha (dev only).
- `next/image` updated to a simpler API; old image available at `next/legacy/image`.
- `<Link>` no longer requires a child `<a>` tag.
- **Caching default:** `fetch()` **cached by default** (indefinitely unless opted out).

---

### 🟡 Next.js 14 (October 2023) — Server Actions Stable + Performance

- **Server Actions** became stable — `'use server'` directive for mutations directly from Server Components/forms without a separate API route.
- **Partial Pre-Rendering (PPR)** introduced as experimental — static shell + dynamic streaming holes in a single route.
- **Turbopack** in dev mode: significant performance improvements, ~53% faster local server startup vs Webpack.
- `next/font` improvements — zero layout shift from Google Fonts.
- `useFormStatus`, `useFormState` hooks for Server Action integration.
- Better error messages and dev overlay.
- **Caching default:** still `fetch()` **cached by default** (same as v13).

---

### 🔴 Next.js 15 (October 2024) — Breaking: Caching Defaults Reversed + Async APIs

- **`fetch()` no longer cached by default** — biggest breaking change; must explicitly opt in with `{ cache: 'force-cache' }` or `{ next: { revalidate: N } }`.
- **Async Request APIs** — `cookies()`, `headers()`, `params`, `searchParams` are now **Promises** and must be `await`ed. Synchronous access deprecated (warning in v15, error in v16).
- **React 19 support** — React Compiler (optional automatic memoization), new `use()` hook, `useOptimistic`, `useActionState`.
- **Turbopack stable** for `next dev` (not build yet).
- **`staleTimes` config** — control Router Cache duration for static/dynamic segments.
- `next/after` introduced — run code after a response is sent (logging, analytics) without blocking the response.
- Hydration error overlay redesigned — shows diff of server vs client output.
- **Caching default:** `fetch()` **NOT cached by default**. ← Major reversal from v13/v14.

---

### 🔵 Next.js 16 (October 2025) — Cache Components + Turbopack Default

- **Cache Components** (`cacheComponents: true`) introduced — new explicit caching model using `'use cache'` directive, `cacheLife()`, and `cacheTag()`.
- **`'use cache'` directive** — mark files, components, or functions as cacheable explicitly (opt-in, at any granularity).
- **`cacheLife()`** — named cache profiles (`"seconds"`, `"minutes"`, `"hours"`, `"days"`, `"weeks"`, `"max"`) with configurable stale/revalidate/expire times.
- **Turbopack becomes the default bundler** for both `next dev` and `next build` — 2–5× faster builds, 10× faster HMR vs Webpack.
- **Async Request APIs fully enforced** — synchronous access to `cookies()`, `headers()`, `params` removed (was deprecated in v15).
- **`proxy.ts`** introduced — replaces `middleware.ts` (now deprecated) for routing/networking logic. Note: `proxy.ts` runs on Node.js only; `middleware.ts` still works for Edge Runtime use cases.
- **Stable Adapter API** — run Next.js on any platform (not just Vercel) with a stable adapter interface.
- **PPR (Partial Pre-Rendering)** integrated with Cache Components model — `use cache` components form the static shell.
- Minimum Node.js version: **20.9+**.
- Build logs redesigned — show per-step timing (compile, type-check, page data, etc.).
- **Caching default:** Dynamic by default, cache is entirely **opt-in** via `'use cache'`.

---

### 📌 Caching Evolution Summary Table (Interview Quick Reference)

| Version | `fetch()` default | Main caching API | Notes |
|---------|------------------|--------------------|-------|
| 13/14 | **Cached** (indefinitely) | `{ cache: 'no-store' }` to opt out | Caused silent over-caching bugs |
| 15 | **Not cached** | `{ cache: 'force-cache' }` to opt in | Breaking change; async APIs warning |
| 16 | **Not cached** | `'use cache'` directive (explicit) | Cache Components model; async APIs enforced |

---

## ⭐ Support This Repo

If you found this helpful for your Next.js interview prep, consider giving the repo a **star ⭐** — it helps others discover it too!

## 🤝 Contributing

This is a living document — found a mistake, have a better explanation, or want to add a new question?

- 🐛 **Found an error?** Open a PR with the fix, or raise an issue.
- ➕ **Want to add a question?** Fork the repo, add your question (with explanation + example, following the existing format), and submit a PR.
- 💡 **Suggestions/improvements** are always welcome — diagrams, real interview experiences, edge cases, etc.

### How to contribute
```bash
# 1. Fork this repository
# 2. Clone your fork
git clone https://github.com/<your-username>/<repo-name>.git

# 3. Create a new branch
git checkout -b add-new-question

# 4. Make your changes, then commit
git add .
git commit -m "Add: question on <topic>"

# 5. Push and open a Pull Request
git push origin add-new-question
```

Thanks for helping make this a better resource for everyone preparing for Next.js interviews! 🙌

---

*Happy interviewing! 🚀*
