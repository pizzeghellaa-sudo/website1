# CLAUDE.md: Video Site Clone (Case Studies & News)

## 🎯 Project Overview
Modern responsive site matching WhatsApp-Video-2026-03-08-at-07.42.34.mp4:
- Hero + sticky nav bar
- Case Studies: Card grid w/ parallax scroll, hover scale/glow (0:10-0:20 video timing)
- News: Vertical list w/ staggered fade-in on scroll (0:25-0:35 video timing)
- Visual effects: Smooth 0.6s easeOut transitions throughout

**Tech Stack**: Vite + React 18 + TypeScript + Tailwind CSS + Framer Motion + shadcn/ui

## 📁 File Structure
```
.
├── public/                   # Video screenshots, favicon
│   └── video-thumb.jpg
├── src/
│   ├── components/           # UI components
│   │   ├── ui/              # shadcn/ui components
│   │   │   ├── button.tsx
│   │   │   └── card.tsx
│   │   ├── Nav.tsx
│   │   ├── Hero.tsx
│   │   ├── CaseStudies.tsx
│   │   └── News.tsx
│   ├── hooks/
│   │   └── useScrollAnimation.ts
│   ├── lib/
│   │   ├── utils.ts
│   │   └── cn.ts            # Tailwind class merge
│   ├── types/
│   │   └── index.ts         # CaseStudy, NewsItem types
│   ├── App.tsx
│   ├── page.tsx
│   ├── globals.css          # Tailwind + custom animations
│   └── main.tsx
├── .eslintrc.cjs
├── tailwind.config.ts
├── tsconfig.json
├── vite.config.ts
├── package.json
├── README.md
└── CLAUDE.md ← You\'re reading it!
```

## ⚙️ NPM Commands
```bash
# Install dependencies
npm install

# Development (HMR on localhost:5173)
npm run dev

# Production build
npm run build

# Preview production build
npm run preview

# Lint & format
npm run lint
npm run format

# Type check
npm run type-check
```

**Initial Setup**:
```bash
npm create vite@latest video-site -- --template react-ts
cd video-site
npm install framer-motion lucide-react class-variance-authority tailwindcss postcss autoprefixer
npm install -D @types/node @typescript-eslint/eslint-plugin @typescript-eslint/parser eslint eslint-plugin-react @vitejs/plugin-react
npx shadcn-ui@latest init
npx shadcn-ui@latest add button card
npx tailwindcss init -p
```

## 🏗️ Architecture Rules

### Components
```
PascalCase, functional components only
1. Export type + default export
2. Use shadcn/ui primitives when possible
3. Co-locate styles (Tailwind + cvA)
4. ForwardRef for all interactive components
```

### State Management
- Local: `useState` + `useReducer`
- Shared: React Context (theme, nav state)
- No: Redux, Zustand (unless >5 components need it)

### Animations (Framer Motion - Match Video Exactly)
```tsx
// Case Studies parallax (0:15 video)
const caseVariants = {
  hidden: { opacity: 0, y: 60 },
  visible: { 
    opacity: 1, 
    y: 0, 
    transition: { duration: 0.6, ease: "easeOut" } 
  }
};

// News staggered fade (0:30 video)  
const newsVariants = {
  hidden: { opacity: 0, x: -30 },
  visible: (i: number) => ({
    opacity: 1,
    x: 0,
    transition: { 
      delay: i * 0.1, 
      duration: 0.5, 
      ease: "easeOut" 
    }
  })
};

// Hover effects (all cards)
const hoverVariants = {
  hover: { 
    scale: 1.05, 
    boxShadow: "0 20px 40px rgba(0,0,0,0.15)",
    transition: { duration: 0.3 }
  }
};
```

**Usage**:
```tsx
<motion.div 
  initial="hidden" 
  whileInView="visible" 
  viewport={{ once: true, margin: "-100px" }}
  variants={caseVariants}
  className="group"
  whileHover="hover"
  variants={hoverVariants}
/>
```

## 🎨 Styling System
**Tailwind Config** (`tailwind.config.ts`):
```ts
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {
      fontFamily: {
        sans: ["Inter", "ui-sans-serif", "system-ui"]
      },
      animation: {
        "fade-in": "fadeIn 0.6s ease-out",
        "slide-up": "slideUp 0.6s ease-out"
      }
    }
  },
  plugins: [require("@tailwindcss/typography")]
}
```

**Custom CSS** (`src/globals.css`):
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
@keyframes slideUp { from { transform: translateY(30px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }

html { scroll-behavior: smooth; }
```

## 📱 Responsive Breakpoints
```
Mobile First:
- Default: Mobile (< 640px)
- sm: 640px+ (mobile landscape/tablet small)  
- md: 768px+ (tablet)
- lg: 1024px+ (desktop small)
- xl: 1280px+ (desktop large)
```

**Case Studies Grid**:
```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  {/* Cards */}
</div>
```

## 🔧 TypeScript Types (`src/types/index.ts`)
```ts
export interface CaseStudy {
  id: string;
  title: string;
  description: string;
  image: string;
  category: string;
  date: string;
}

export interface NewsItem {
  id: string;
  title: string;
  excerpt: string;
  date: string;
  link: string;
}
```

## 🚀 Development Workflow
```
1. Describe change: "Add dark mode toggle to nav"
2. Claude plans: "Plan: 1) Context API 2) Tailwind dark: 3) Persist localStorage"
3. Confirm: "Looks good, implement"
4. Test: "Check localhost:5173 - nav toggle working?"
5. Commit: "feat(nav): add dark mode toggle"
```

## 🧪 Testing Commands
```bash
# Unit tests (Vitest)
npm test

# E2E (Playwright) 
npx playwright test

# Visual regression
npm run test:visual
```

## 🚢 Deployment
```
# Vercel (Recommended)
npm i -g vercel
vercel --prod

# Netlify
npm run build
# Drag dist/ to Netlify

# GitHub Pages
npm run build
# Deploy dist/ to gh-pages branch
```

## 📋 Git Conventions
```
feat(components): add case studies parallax
fix(animations): smooth news stagger timing  
refactor(styling): convert to Tailwind variants
docs(readme): add deployment instructions

Branches: feat/parallax, fix/news-fade, hotfix/nav-bug
```

## 🎥 Video Reference Timestamps
- 0:05-0:10: Hero section scroll reveal
- 0:15-0:20: Case studies parallax + hover  
- 0:25-0:35: News list staggered animation
- 0:40-0:50: Mobile navigation behavior

## 🔄 Self-Update
Run `/refresh-claude-md` or update file tree:
```bash
tree -I 'node_modules|dist' > src/lib/file-tree.txt && echo "File tree updated!"
```

---
*Last updated: March 8, 2026 | Regenerate with /init*
