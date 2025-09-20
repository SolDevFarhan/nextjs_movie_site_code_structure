# Next.js Movie Site — Full project structure + code

> This document contains the folder/file structure and example code for a Next.js movie-video site with admin dashboard. It includes user accounts, search, rating, moderation, top-by-rating, latest releases, view counts, comments, tags, banner spotlight, watchlist, and upload requests (as comments). The site serves videos via externally-hosted links (embedded URL).

---

## Project tree

```
nextjs-movie-site/
├── package.json
├── tsconfig.json
├── next.config.js
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── .env
├── public/
│   └── images/
├── src/
│   ├── pages/
│   │   ├── _app.tsx
│   │   ├── index.tsx
│   │   ├── login.tsx
│   │   ├── register.tsx
│   │   ├── search.tsx
│   │   ├── watchlist.tsx
│   │   ├── movie/[id].tsx
│   │   └── dashboard/
│   │       └── admin.tsx
│   ├── pages-api/
│   │   └── (alias for matching src/pages/api in this doc)
│   ├── components/
│   │   ├── Header.tsx
│   │   ├── MovieCard.tsx
│   │   ├── RatingStars.tsx
│   │   ├── CommentList.tsx
│   │   ├── SpotlightBanner.tsx
│   │   └── AdminPanel.tsx
│   ├── lib/
│   │   ├── prisma.ts
│   │   └── auth.ts
│   ├── styles/
│   │   └── globals.css
│   └── types.d.ts
└── prisma/ (seed & schema above)
```

---

> **Notes**
> - This is a minimal but functional starter. It uses **Prisma + SQLite** for simplicity and local development. For production, switch to Postgres or MySQL and update `DATABASE_URL`.
> - Authentication is JWT stored in an HTTP-only cookie (simple example). In production, use `next-auth` or hardened session management.

---

## package.json

```json
{
  "name": "nextjs-movie-site",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "prisma:migrate": "prisma migrate dev --name init",
    "prisma:seed": "ts-node --transpile-only prisma/seed.ts"
  },
  "dependencies": {
    "next": "13.4.10",
    "react": "18.2.0",
    "react-dom": "18.2.0",
    "prisma": "5.8.0",
    "@prisma/client": "5.8.0",
    "bcryptjs": "2.4.3",
    "jsonwebtoken": "9.0.0",
    "swr": "2.1.0",
    "clsx": "1.2.1"
  },
  "devDependencies": {
    "typescript": "5.6.0",
    "ts-node": "10.9.1"
  }
}
```

---

## prisma/schema.prisma

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

model User {
  id        Int       @id @default(autoincrement())
  email     String    @unique
  name      String?
  password  String
  role      Role      @default(USER)
  createdAt DateTime  @default(now())
  comments  Comment[]
  watchlist Watchlist[]
}

model Movie {
  id          Int       @id @default(autoincrement())
  title       String
  description String?
  externalUrl String    // URL of externally hosted video
  bannerImage String?
  tags        String[]  @default([])
  createdAt   DateTime  @default(now())
  views       Int       @default(0)
  ratingSum   Int       @default(0)
  ratingCount Int       @default(0)
  comments    Comment[]
}

model Comment {
  id        Int      @id @default(autoincrement())
  content   String
  author    User     @relation(fields: [authorId], references: [id])
  authorId  Int
  movie     Movie    @relation(fields: [movieId], references: [id])
  movieId   Int
  createdAt DateTime @default(now())
  isRequest Boolean  @default(false) // true if user used comment to request upload
}

model Rating {
  id       Int   @id @default(autoincrement())
  userId   Int
  movieId  Int
  value    Int
  @@unique([userId, movieId])
}

model Watchlist {
  id      Int   @id @default(autoincrement())
  userId  Int
  movieId Int
  createdAt DateTime @default(now())
  @@unique([userId, movieId])
}

enum Role {
  USER
  MODERATOR
  ADMIN
}
```

---

## prisma/seed.ts (example seed)

```ts
import { PrismaClient } from '@prisma/client'
const prisma = new PrismaClient()

async function main(){
  await prisma.movie.createMany({
    data: [
      {title: 'Sample Movie A', description: 'Demo movie', externalUrl: 'https://sample-videos.com/video123/mp4/720/big_buck_bunny_720p_1mb.mp4', tags: ['action','demo']},
      {title: 'Sample Movie B', description: 'Demo movie 2', externalUrl: 'https://sample-videos.com/video123/mp4/720/big_buck_bunny_720p_1mb.mp4', tags: ['anime']}
    ]
  })
}

main().catch(e => console.error(e)).finally(()=>process.exit())
```

---

## .env (example)

```
DATABASE_URL="file:./dev.db"
JWT_SECRET="replace_with_secure_secret"
NEXT_PUBLIC_SITE_NAME="MyMovieSite"
```

---

## src/lib/prisma.ts

```ts
import { PrismaClient } from '@prisma/client'

declare global {
  // eslint-disable-next-line no-var
  var prisma: PrismaClient | undefined
}

export const prisma = global.prisma ?? new PrismaClient()
if (process.env.NODE_ENV !== 'production') global.prisma = prisma
```

---

## src/lib/auth.ts

```ts
import jwt from 'jsonwebtoken'
import { NextApiRequest } from 'next'

const JWT_SECRET = process.env.JWT_SECRET || 'dev-secret'

export function signToken(payload: object){
  return jwt.sign(payload, JWT_SECRET, {expiresIn: '7d'})
}

export function verifyToken(token: string){
  try { return jwt.verify(token, JWT_SECRET) }
  catch(e){ return null }
}

export function getTokenFromReq(req: NextApiRequest){
  const cookie = req.headers.cookie
  if (!cookie) return null
  const m = cookie.match(/token=([^;]+)/)
  return m ? m[1] : null
}
```

---

## src/pages/api/auth/register.ts

```ts
import type { NextApiRequest, NextApiResponse } from 'next'
import { prisma } from '../../../lib/prisma'
import bcrypt from 'bcryptjs'

export default async function handler(req: NextApiRequest, res: NextApiResponse){
  if (req.method !== 'POST') return res.status(405).end()
  const { email, password, name } = req.body
  if (!email || !password) return res.status(400).json({error: 'Missing'})
  const existing = await prisma.user.findUnique({where:{email}})
  if (existing) return res.status(400).json({error:'Email used'})
  const hashed = await bcrypt.hash(password, 10)
  const user = await prisma.user.create({data:{email,password:hashed,name}})
  return res.json({ok:true, user:{id:user.id, email:user.email, name:user.name}})
}
```

---

## src/pages/api/auth/login.ts

```ts
import type { NextApiRequest, NextApiResponse } from 'next'
import { prisma } from '../../../lib/prisma'
import bcrypt from 'bcryptjs'
import { signToken } from '../../../lib/auth'

export default async function handler(req: NextApiRequest, res: NextApiResponse){
  if (req.method !== 'POST') return res.status(405).end()
  const { email, password } = req.body
  const user = await prisma.user.findUnique({where:{email}})
  if (!user) return res.status(401).json({error:'Invalid'})
  const ok = await bcrypt.compare(password, user.password)
  if (!ok) return res.status(401).json({error:'Invalid'})
  const token = signToken({id:user.id, role:user.role})
  res.setHeader('Set-Cookie', `token=${token}; HttpOnly; Path=/; Max-Age=${7*24*60*60}`)
  return res.json({ok:true, user:{id:user.id, email:user.email, name:user.name, role:user.role}})
}
```

---

## src/pages/api/movies/index.ts (list & create short)

```ts
import type { NextApiRequest, NextApiResponse } from 'next'
import { prisma } from '../../../lib/prisma'
import { getTokenFromReq, verifyToken } from '../../../lib/auth'

export default async function handler(req: NextApiRequest, res: NextApiResponse){
  if (req.method === 'GET'){
    const q = (req.query.q as string) || undefined
    const tag = (req.query.tag as string) || undefined
    const movies = await prisma.movie.findMany({
      where: q ? {title: {contains: q, mode: 'insensitive'}} : (tag ? { tags: { has: tag } } : undefined),
      orderBy: { createdAt: 'desc' }
    })
    return res.json(movies)
  }

  if (req.method === 'POST'){
    // create — restricted to moderators/admins
    const token = getTokenFromReq(req)
    const payload: any = token ? verifyToken(token) : null
    if (!payload || (payload.role !== 'ADMIN' && payload.role !== 'MODERATOR')) return res.status(403).json({error:'forbidden'})
    const {title, externalUrl, description, tags, bannerImage} = req.body
    const movie = await prisma.movie.create({data:{title, externalUrl, description, tags, bannerImage}})
    return res.json(movie)
  }
  res.status(405).end()
}
```

---

## src/pages/api/movies/[id].ts (get movie, increment view)

```ts
import type { NextApiRequest, NextApiResponse } from 'next'
import { prisma } from '../../../lib/prisma'

export default async function handler(req: NextApiRequest, res: NextApiResponse){
  const id = Number(req.query.id)
  if (req.method === 'GET'){
    const movie = await prisma.movie.findUnique({where:{id}, include:{comments:true}})
    if (!movie) return res.status(404).end()
    // increment views
    await prisma.movie.update({where:{id}, data:{views: {increment: 1}}})
    return res.json(movie)
  }
  res.status(405).end()
}
```

---

## src/pages/api/movies/rate.ts

```ts
import type { NextApiRequest, NextApiResponse } from 'next'
import { prisma } from '../../../lib/prisma'
import { getTokenFromReq, verifyToken } from '../../../lib/auth'

export default async function handler(req: NextApiRequest, res: NextApiResponse){
  if (req.method !== 'POST') return res.status(405).end()
  const token = getTokenFromReq(req)
  const payload: any = token ? verifyToken(token) : null
  if (!payload) return res.status(401).json({error:'login'})
  const { movieId, value } = req.body
  const userId = payload.id
  if (value < 1 || value > 5) return res.status(400).json({error:'range'})
  // upsert rating
  const existing = await prisma.rating.findUnique({where:{userId_movieId:{userId,movieId}}})
  if (existing){
    // adjust movie sums
    const diff = value - existing.value
    await prisma.rating.update({where:{id:existing.id}, data:{value}})
    await prisma.movie.update({where:{id:movieId}, data:{ ratingSum: {increment: diff} }})
    return res.json({ok:true})
  }
  await prisma.rating.create({data:{userId,movieId,value}})
  await prisma.movie.update({where:{id:movieId}, data:{ ratingSum: {increment: value}, ratingCount: {increment:1}}})
  return res.json({ok:true})
}
```

---

## src/pages/api/comments/create.ts

```ts
import type { NextApiRequest, NextApiResponse } from 'next'
import { prisma } from '../../../lib/prisma'
import { getTokenFromReq, verifyToken } from '../../../lib/auth'

export default async function handler(req: NextApiRequest, res: NextApiResponse){
  if (req.method !== 'POST') return res.status(405).end()
  const token = getTokenFromReq(req)
  const payload: any = token ? verifyToken(token) : null
  if (!payload) return res.status(401).json({error:'login'})
  const { movieId, content, isRequest } = req.body
  const c = await prisma.comment.create({data:{content, movieId, authorId: payload.id, isRequest: !!isRequest}})
  return res.json(c)
}
```

---

## src/pages/api/admin/moderate.ts

```ts
import type { NextApiRequest, NextApiResponse } from 'next'
import { prisma } from '../../../lib/prisma'
import { getTokenFromReq, verifyToken } from '../../../lib/auth'

export default async function handler(req: NextApiRequest, res: NextApiResponse){
  const token = getTokenFromReq(req)
  const payload: any = token ? verifyToken(token) : null
  if (!payload || (payload.role !== 'ADMIN' && payload.role !== 'MODERATOR')) return res.status(403).end()
  // sample: delete comment
  if (req.method === 'DELETE'){
    const id = Number(req.query.id)
    await prisma.comment.delete({where:{id}})
    return res.json({ok:true})
  }
  res.status(405).end()
}
```

---

## src/pages/index.tsx (home listing, spotlight)

```tsx
import type { NextPage } from 'next'
import useSWR from 'swr'
import Link from 'next/link'
import SpotlightBanner from '../components/SpotlightBanner'
import MovieCard from '../components/MovieCard'

const fetcher = (url:string) => fetch(url).then(r=>r.json())

const Home: NextPage = ()=>{
  const {data: movies} = useSWR('/api/movies', fetcher)
  return (
    <div>
      <SpotlightBanner />
      <h2>Latest Releases</h2>
      <div style={{display:'grid',gridTemplateColumns:'repeat(auto-fill,minmax(220px,1fr))',gap:16}}>
        {movies?.map((m:any)=>(<MovieCard key={m.id} movie={m} />))}
      </div>
    </div>
  )
}
export default Home
```

---

## src/components/MovieCard.tsx

```tsx
import Link from 'next/link'
import React from 'react'

export default function MovieCard({movie}:{movie:any}){
  return (
    <div style={{border:'1px solid #ddd',padding:12,borderRadius:8}}>
      <img src={movie.bannerImage || '/images/default.jpg'} alt={movie.title} style={{width:'100%',height:120,objectFit:'cover'}}/>
      <h3><Link href={`/movie/${movie.id}`}>{movie.title}</Link></h3>
      <div>Views: {movie.views} • Rating: {movie.ratingCount ? (movie.ratingSum / movie.ratingCount).toFixed(1) : 'N/A'}</div>
      <div>Tags: {movie.tags?.join(', ')}</div>
    </div>
  )
}
```

---

## src/pages/movie/[id].tsx (player, comments, rate, request)

```tsx
import { useRouter } from 'next/router'
import useSWR from 'swr'
import React, { useState } from 'react'

const fetcher = (u:string)=>fetch(u).then(r=>r.json())

export default function MoviePage(){
  const {query} = useRouter()
  const id = query.id
  const {data: movie} = useSWR(id ? `/api/movies/${id}` : null, fetcher)
  const [comment, setComment] = useState('')

  async function postComment(isRequest=false){
    await fetch('/api/comments/create', {method:'POST', headers:{'content-type':'application/json'}, body:JSON.stringify({movieId:Number(id), content:comment, isRequest})})
    setComment('')
  }

  return (
    <div>
      {movie && (
        <>
          <h1>{movie.title}</h1>
          <video src={movie.externalUrl} controls style={{width:'100%',maxHeight:600}}/>
          <p>{movie.description}</p>
          <div>
            <h3>Comments</h3>
            <div>
              {movie.comments?.map((c:any)=> (<div key={c.id}><strong>{c.authorId}</strong>: {c.content} {c.isRequest ? '(upload request)' : ''}</div>))}
            </div>
            <textarea value={comment} onChange={e=>setComment(e.target.value)} placeholder="Write a comment or request an upload" />
            <div>
              <button onClick={()=>postComment(false)}>Comment</button>
              <button onClick={()=>postComment(true)}>Request Upload</button>
            </div>
          </div>
        </>
      )}
    </div>
  )
}
```

---

## src/pages/dashboard/admin.tsx (admin dashboard)

```tsx
import React from 'react'
import useSWR from 'swr'

const fetcher = (u:string)=>fetch(u).then(r=>r.json())

export default function Admin(){
  const {data: comments} = useSWR('/api/comments/pending', fetcher)
  return (
    <div>
      <h1>Admin Dashboard</h1>
      <section>
        <h2>Pending upload requests / comments</h2>
        <ul>
          {comments?.map((c:any)=>(<li key={c.id}>{c.content} — <button>Delete</button></li>))}
        </ul>
      </section>
    </div>
  )
}
```

---

## src/pages/api/comments/pending.ts

```ts
import type { NextApiRequest, NextApiResponse } from 'next'
import { prisma } from '../../../lib/prisma'
import { getTokenFromReq, verifyToken } from '../../../lib/auth'

export default async function handler(req: NextApiRequest, res: NextApiResponse){
  const token = getTokenFromReq(req)
  const payload: any = token ? verifyToken(token) : null
  if (!payload || (payload.role !== 'ADMIN' && payload.role !== 'MODERATOR')) return res.status(403).end()
  const pending = await prisma.comment.findMany({where:{isRequest:true}})
  return res.json(pending)
}
```

---

## src/pages/register.tsx and login.tsx

Simple forms posting to `/api/auth/register` and `/api/auth/login`. (See pattern in previous files.)

---

## src/components/SpotlightBanner.tsx

```tsx
export default function SpotlightBanner(){
  // For demo: fetch top-rated movie and render large banner
  return (
    <div style={{padding:20, background:'#111', color:'#fff', borderRadius:8, marginBottom:20}}>
      <h2>Spotlight</h2>
      <p>Top picks and rotating banner here — implement fetching /api/movies?top=true</p>
    </div>
  )
}
```

---

## src/components/CommentList.tsx and RatingStars.tsx

Small utilities to render comments and rating UI. (Left abbreviated here.)

---

## Additional notes / next steps

- To run locally:
  1. `npm install`
  2. create `.env` with `DATABASE_URL="file:./dev.db"` and `JWT_SECRET`
  3. `npx prisma migrate dev --name init`
  4. `npm run prisma:seed`
  5. `npm run dev`

- Security & production: replace the simple JWT cookie scheme with `next-auth` or a more hardened session approach. Add rate-limiting on APIs, sanitize inputs, and validate uploaded external URLs.

- Features you may want next: thumbnails extraction, resumable playback, video embedding preview (YouTube/Vimeo), email verification, password reset, and pagination for lists.

---

If you'd like, I can generate this as a downloadable zip or push it into a GitHub repo structure next — tell me which files you want expanded into full production-ready code and I will flesh them out.

