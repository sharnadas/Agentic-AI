এখন project শুরু করার **exact commands** দিচ্ছি:

---

### 🚀 Project Init — এই Command গুলো Run করো

**Step 1 — Next.js Project তৈরি**
```bash
npx create-next-app@latest corporate-site \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --src-dir \
  --import-alias "@/*"
```

**Step 2 — সব Package Install**
```bash
cd corporate-site

# UI & Styling
npx shadcn@latest init
npm install framer-motion lucide-react

# Database
npm install prisma @prisma/client
npx prisma init

# Auth
npm install next-auth

# Form & Validation
npm install react-hook-form zod @hookform/resolvers

# Email
npm install resend

# Image Upload
npm install cloudinary
```

**Step 3 — Folder Structure সেট করো**
```
src/
├── app/
│   ├── (public)/          ← public pages
│   │   ├── page.tsx       ← Home
│   │   ├── about/
│   │   ├── services/
│   │   ├── blog/
│   │   └── contact/
│   ├── (admin)/           ← admin panel
│   │   └── dashboard/
│   └── api/               ← API routes
├── components/
│   ├── ui/                ← shadcn components
│   ├── layout/            ← Navbar, Footer
│   └── sections/          ← Hero, About, etc.
├── lib/
│   ├── db.ts              ← Prisma client
│   └── auth.ts            ← NextAuth config
└── prisma/
    └── schema.prisma      ← DB schema (আগের .md অনুযায়ী)
```

---

### 📋 Corporate Site-এর Pages (কী কী বানাতে হবে)

| Page | Feature |
|------|---------|
| `/` Home | Hero, Services, Stats, Testimonials, CTA |
| `/about` | Team, Mission, Timeline |
| `/services` | Service cards, Pricing |
| `/blog` | Post list, Search, Tags |
| `/blog/[slug]` | MDX content, TOC |
| `/contact` | Form, Map, Email send |
| `/admin` | Dashboard, CRUD panels |

---

*।