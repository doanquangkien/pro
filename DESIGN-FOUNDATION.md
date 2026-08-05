# 🎨 DESIGN FOUNDATION — UI Tiêu Chuẩn Cho Mọi Dự Án

> **Đọc trong 20 phút — áp dụng cho mọi dự án, từ landing page đến SaaS.**
>
> File này tổng hợp toàn bộ quy chuẩn UI/UX thực chiến, đã được battle-test qua nhiều dự án thực tế
> (Next.js 16 + Tailwind 4 + shadcn/ui, hàng trăm tests, hàng chục phiên làm việc và ADRs).
> Copy-paste vào dự án mới, đổi brand colors → dùng ngay.

---

## 0. Stack Khuyến Nghị Theo Loại Dự Án

### 0.1 Web Tĩnh / Landing Page / Catalogue

| Layer | Công nghệ | Version | Ghi chú |
|-------|-----------|---------|---------|
| Framework | **Next.js** | 16.x (App Router) | Static Export nếu thuần content |
| Ngôn ngữ | **TypeScript** | 5.7+ (Strict) | |
| Styling | **Tailwind CSS** | 4.x (CSS-first) | Oxide engine (Rust), OKLCH colors |
| UI Kit | **shadcn/ui** | latest | Base UI (headless, accessible) |
| Font | **Manrope** + mono | Google Fonts | Hiện đại, tối ưu readability, hỗ trợ tiếng Việt |
| Icons | **Lucide React** | latest | 1 icon library duy nhất |
| i18n | **next-intl** | 4.x | Nếu cần đa ngôn ngữ |
| Package mgmt | **pnpm** | 9.x+ | |

### 0.2 SaaS / Web App Đầy Đủ

| Layer | Công nghệ | Version |
|-------|-----------|---------|
| Frontend | Next.js 16 + TypeScript + Tailwind 4 + shadcn/ui | như trên |
| Backend | FastAPI (Python) / Next.js API routes | tùy team |
| Database | PostgreSQL 17+ / SQLite (light) | |
| Cache | Redis / KV | |
| State (server) | **TanStack Query** 5.x | React Query |
| State (form) | **React Hook Form + Zod** | |
| Real-time | WebSocket (same-origin) | |
| File storage | R2 / S3 | |
| Monorepo | **Turborepo** + pnpm workspaces | |

### 0.3 Mobile App

| Layer | Công nghệ |
|-------|-----------|
| Framework | React Native / Expo |
| Styling | NativeWind (Tailwind cho RN) |
| UI Kit | shadcn/ui (React Native port) |

---

## 1. Design Tokens — Trái Tim Của Hệ Thống

> **Nguyên tắc:** CSS custom properties trên `:root` → ghi đè bởi `.dark` class.
> **Mặc định:** Light theme (thân thiện người dùng mới).
> **Cơ chế:** Manual toggle, lưu localStorage, anti-flash script.

### 1.1 Bảng Màu Semantic — Mẫu Tham Khảo

> **⚠️ Đây là bảng màu MẪU — KHÔNG phải giá trị cố định.**
> Mỗi dự án sẽ có nhu cầu màu sắc khác nhau:
> - **Dự án đã có brand color** → thay `--color-accent` bằng màu thương hiệu, giữ nguyên surface/text nếu phù hợp
> - **Dự án mới, chưa có màu** → tham khảo bảng gợi ý ở §1.2, chọn accent theo cảm xúc thương hiệu
> - **Dự án có phong cách riêng** → điều chỉnh toàn bộ surface/text/semantic cho đồng bộ với identity
>
> **Nguyên tắc chung khi chọn màu:**
> - Surface: trung tính (gray), không cạnh tranh với brand color
> - Text: contrast ≥ 4.5:1 với surface (WCAG AA)
> - Semantic (success/warning/error): dùng màu chuẩn của hệ sinh thái (green/amber/red), không cần "brand hóa"
> - **Luôn verify contrast** bằng [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

```css
/* ═══════════════════════════════════════════
   LIGHT THEME — MẶC ĐỊNH (MẪU)
   ═══════════════════════════════════════════ */
:root {
  /* ─── Surface — trung tính, có thể đổi theo phong cách dự án ─── */
  --color-bg:          #fafafa;   /* gray-50  — nền trang */
  --color-surface:     #ffffff;   /* white    — nền card, dialog */
  --color-surface-2:   #f4f4f5;   /* gray-100 — nền hover, stripe */
  --color-border:      #e4e4e7;   /* gray-200 — viền nhẹ */
  --color-border-2:    #d4d4d8;   /* gray-300 — viền đậm */

  /* ─── Text — đảm bảo contrast ≥ 4.5:1 với surface ─── */
  --color-text:        #18181b;   /* gray-900 — text chính */
  --color-text-muted:  #71717a;   /* gray-500 — text phụ, caption */

  /* ─── Brand — 🔴 THAY ĐỔI THEO DỰ ÁN ─── */
  --color-accent:      #2563eb;   /* ← MẪU blue-600. ĐỔI THÀNH BRAND COLOR */
  --color-accent-hover:#1d4ed8;   /* ← MẪU blue-700. Accent + đậm hơn 1 bậc */

  /* ─── Semantic — thường giữ nguyên, ít khi cần đổi ─── */
  --color-success:     #16a34a;   /* green-600  — thành công, xác nhận */
  --color-warning:     #d97706;   /* amber-600  — cảnh báo, cần chú ý */
  --color-error:       #dc2626;   /* red-600    — lỗi, nguy hiểm */

  /* ─── Shadows — nhẹ, tinh tế ─── */
  --shadow-sm:  0 1px 2px rgba(0, 0, 0, 0.06);
  --shadow-md:  0 4px 12px rgba(0, 0, 0, 0.08);
  --shadow-lg:  0 8px 24px rgba(0, 0, 0, 0.12);
}

/* ═══════════════════════════════════════════
   DARK THEME — .dark trên <html> (MẪU)
   ═══════════════════════════════════════════ */
.dark {
  /* ─── Surface — tối, giữ tông lạnh ─── */
  --color-bg:          #0f0f0f;
  --color-surface:     #1a1a1a;
  --color-surface-2:   #242424;
  --color-border:      #2a2a2a;
  --color-border-2:    #3a3a3a;

  /* ─── Text — sáng, đảm bảo contrast với nền tối ─── */
  --color-text:        #f0f0f0;
  --color-text-muted:  #888888;   /* contrast 3.9:1 — CHỈ dùng cho text phụ */

  /* ─── Brand — 🔴 THAY ĐỔI THEO DỰ ÁN ─── */
  --color-accent:      #3b82f6;   /* ← MẪU. Dark mode accent thường sáng hơn light */
  --color-accent-hover:#2563eb;   /* ← MẪU. Hover = accent light mode */

  /* ─── Semantic — thường giữ nguyên ─── */
  --color-success:     #22c55e;
  --color-warning:     #f59e0b;
  --color-error:       #ef4444;

  /* ─── Shadows — nặng hơn trên nền tối ─── */
  --shadow-sm:  0 1px 2px rgba(0, 0, 0, 0.3);
  --shadow-md:  0 4px 12px rgba(0, 0, 0, 0.4);
  --shadow-lg:  0 8px 24px rgba(0, 0, 0, 0.5);
}
```

### 1.2 Cách Đổi Brand Color

1. **Chọn 1 màu chủ đạo** (accent) — phải đạt **WCAG AA 4.5:1** trên nền `--color-bg`
2. **Accent hover** = accent đậm hơn 1 bậc
3. **Light mode** accent đậm hơn dark mode 1 bậc (nền sáng cần contrast cao hơn)
4. Verify: dùng [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

| Dự án | Accent Light | Accent Dark | Cảm xúc |
|-------|-------------|-------------|---------|
| SaaS / Tech | `#2563eb` (blue) | `#3b82f6` | Tin cậy, chuyên nghiệp |
| Sang trọng / Premium | `#b45309` (amber) | `#d97706` | Ấm áp, đẳng cấp |
| Ẩm thực / F&B | `#dc2626` (red) | `#ef4444` | Ngon miệng, năng lượng |
| Sức khỏe / Wellness | `#16a34a` (green) | `#22c55e` | Tươi mới, an toàn |
| Sáng tạo / Studio | `#7c3aed` (violet) | `#8b5cf6` | Độc đáo, nghệ thuật |

### 1.3 Spacing & Border Radius

```css
@theme {
  /* ─── Border Radius — rem-based, bo nhẹ ─── */
  --radius-none:  0;
  --radius-sm:    0.125rem;  /* 2px  — code block, inline */
  --radius-md:    0.25rem;   /* 4px  — button, input, card (DEFAULT) */
  --radius-lg:    0.5rem;    /* 8px  — dialog, modal */
  --radius-xl:    0.75rem;   /* 12px — large card, hero */
  --radius-full:  9999px;    /* Pill button, badge */

  /* ─── Animation ─── */
  --duration-fast:   150ms;
  --duration-normal: 200ms;
  --duration-slow:   300ms;
  --ease-out:     cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out:  cubic-bezier(0.65, 0, 0.35, 1);
}
```

---

## 2. Typography — Chữ Là Linh Hồn

### 2.1 Font Stack

```css
/* globals.css — hoặc tailwind config */
:root {
  --font-sans: "Manrope", sans-serif;
  --font-mono: "JetBrains Mono", "Fira Code", "Cascadia Code", monospace;
}
```

```typescript
// styles/fonts.ts — Next.js: dùng next/font/google
import { Manrope, JetBrains_Mono } from 'next/font/google'

export const sans = Manrope({
  subsets: ['vietnamese', 'latin'],
  weight: ['400', '500', '600', '700'],
  display: 'swap',
  variable: '--font-sans',
})

export const mono = JetBrains_Mono({
  subsets: ['latin'],
  weight: ['400', '500'],
  display: 'swap',
  variable: '--font-mono',
})
```

> **Tại sao Manrope?** Font sans-serif hiện đại, thiết kế tối ưu cho readability trên màn hình,
> hỗ trợ đầy đủ dấu tiếng Việt, 5 weight (200-800), miễn phí trên Google Fonts.
> Là font chữ "geometric" thanh lịch — phù hợp cả brand cao cấp lẫn tech startup.

### 2.2 Type Scale

> **Quy tắc cứng: Font size tối thiểu 12px (0.75rem).** Không text nào nhỏ hơn 12px —
> dưới ngưỡng này mắt thường khó đọc, đặc biệt trên mobile.

| Bậc | Kích thước | Line-height | Dùng cho |
|-----|-----------|-------------|----------|
| `text-xs` | 0.75rem (12px) | 1rem | Caption, badge, helper text — **KHÔNG nhỏ hơn** |
| `text-sm` | 0.875rem (14px) | 1.25rem | Body phụ, label |
| `text-base` | 1rem (16px) | 1.5rem | Body chính |
| `text-lg` | 1.125rem (18px) | 1.75rem | Subtitle, card title |
| `text-xl` | 1.25rem (20px) | 1.75rem | Section title |
| `text-2xl` | 1.5rem (24px) | 2rem | Page title |
| `text-3xl` | 1.875rem (30px) | 2.25rem | Hero title |
| `text-4xl` | 2.25rem (36px) | 2.5rem | Hero headline |

---

## 3. Component Architecture — Xây Nhà Từ Móng

### 3.1 Cây Thư Mục Component

```
src/components/
├── ui/                    ← shadcn/ui (auto-generated)
│   ├── button.tsx
│   ├── card.tsx
│   ├── dialog.tsx
│   ├── input.tsx
│   ├── select.tsx
│   ├── badge.tsx
│   ├── progress.tsx
│   ├── dropdown-menu.tsx
│   ├── tabs.tsx
│   ├── switch.tsx
│   ├── slider.tsx
│   └── separator.tsx
│
├── layout/                ← Layout components
│   ├── header.tsx         ← Navbar / header
│   ├── footer.tsx         ← Footer
│   ├── shell.tsx          ← App shell (header + content)
│   ├── drawer-nav.tsx     ← Mobile drawer / desktop sidebar
│   ├── nav-items.ts       ← SINGLE SOURCE nav config
│   └── theme-toggle.tsx   ← Dark/Light switch
│
├── [feature]/             ← Feature-specific (1 folder = 1 feature)
│   ├── [feature]-card.tsx
│   ├── [feature]-list.tsx
│   ├── [feature]-form.tsx
│   └── [feature]-detail.tsx
│
├── hooks/                 ← Custom hooks
├── lib/                   ← Utilities (utils.ts, constants.ts, ws.ts)
└── styles/                ← Fonts, animations, print
```

### 3.2 Component Pattern Chuẩn

```typescript
// ✅ Component chuẩn — mọi component phải theo pattern này
'use client'  // ← ĐÁNH DẤU RÕ RÀNG

import { type FC } from 'react'
// import từ package trước, local sau

interface Props {
  /** Mô tả ngắn — JSDoc cho mọi prop */
  title: string
  /** Optional đánh dấu ? */
  variant?: 'default' | 'outline' | 'ghost'
  className?: string  // ← LUÔN có className cho override
  children?: React.ReactNode
}

export const MyComponent: FC<Props> = ({
  title,
  variant = 'default',
  className,
  children,
}) => {
  return (
    <div className={cn('base-classes', variantClasses[variant], className)}>
      <h2 className="text-lg font-semibold">{title}</h2>
      {children}
    </div>
  )
}

// KHÔNG export default — dùng named export
```

### 3.3 shadcn/ui Aliasing

```css
/* globals.css — alias shadcn vars về design tokens */
@theme inline {
  --background:        var(--color-bg);
  --foreground:        var(--color-text);
  --primary:           var(--color-accent);
  --primary-foreground:#ffffff;
  --border:            var(--color-border);
  --ring:              var(--color-accent);
  /* ... các vars khác */
}
```

> **Luật cứng:** Design tokens là NGUỒN SỰ THẬT DUY NHẤT về màu.
> Đổi theme = đổi tokens, shadcn ăn theo. Không maintain 2 bảng màu.

---

## 4. Responsive — Mobile-First Luôn Luôn

### 4.1 Breakpoints

| Name | Width | Class | Target |
|------|-------|-------|--------|
| Mobile (default) | 0–639px | — | Điện thoại dọc |
| Tablet | ≥ 640px | `sm:` | Điện thoại ngang, tablet dọc |
| Desktop | ≥ 1024px | `lg:` | Tablet ngang, laptop |
| Wide | ≥ 1280px | `xl:` | Desktop lớn, màn hình rộng |

### 4.2 Touch & Accessibility

```css
@layer base {
  /* Touch target tối thiểu 44px (WCAG 2.5.5) */
  button, [role="button"], select, input, a {
    min-height: 44px;
  }

  /*
   * ⚠️ CHỐNG IPHONE ZOOM — QUAN TRỌNG
   *
   * iOS Safari tự động zoom-in khi focus vào input có font-size < 16px.
   * Hậu quả: layout vỡ, user mất context, trải nghiệm tệ.
   *
   * Giải pháp: LUÔN set font-size tối thiểu 16px cho input/textarea/select.
   * Nếu thiết kế yêu cầu text nhỏ hơn (14px) → dùng 16px rồi scale bằng transform
   * HOẶC chấp nhận dùng 16px (khuyến nghị).
   *
   * Meta viewport "user-scalable=no" là vi phạm WCAG (1.4.4 Resize Text) —
   * CHỈ dùng khi bắt buộc và ghi nhận tradeoff.
   */
  input, textarea, select {
    font-size: 16px; /* ← KHÔNG BAO GIỜ hạ xuống dưới 16px */
  }
}
```

### 4.3 Mobile Navigation Pattern

```
┌────────────────────────────────┐
│  [☰]  Logo           [🌙] [⚙] │  ← Header (44px touch)
├────────────────────────────────┤
│                                │
│  Content                       │
│                                │
│                                │
├────────────────────────────────┤
│  (Mobile drawer — tap ☰ mở)   │
│  ┌──────────────────────────┐  │
│  │ 🏠 Trang chủ             │  │
│  │ 📋 Danh mục              │  │
│  │ 📞 Liên hệ               │  │
│  │ ⚙ Cài đặt               │  │
│  └──────────────────────────┘  │
└────────────────────────────────┘
```

- **Mobile (< 1024px):** Hamburger ☰ → drawer trượt từ trái
- **Desktop (≥ 1024px):** Sidebar cố định bên trái (240-280px)
- **KHÔNG dùng:** Bottom nav, FAB (trừ phi app thật sự cần)

---

## 5. State Management — Đúng Công Cụ Đúng Việc

| Loại state | Công cụ | Ví dụ |
|-----------|---------|-------|
| **Server state** | TanStack Query | Danh sách sản phẩm, user profile |
| **Form state** | React Hook Form + Zod | Form đăng ký, form tìm kiếm |
| **UI state** | React Context + useState | Drawer mở/đóng, tab đang chọn |
| **Real-time** | WebSocket + useReducer | Chat, notification, progress |
| **Client cache** | localStorage | Theme, last-tab, language pref |

> **KHÔNG fetch trong useEffect** — dùng TanStack Query.
> **KHÔNG lưu business logic trong localStorage** — server là source of truth.

---

## 6. API Integration — Same-Origin Pattern

```typescript
// lib/api.ts
const API_BASE = '/api/v1'  // relative, same-origin — KHÔNG CORS

class ApiError extends Error {
  constructor(
    public status: number,
    public code: string,     // i18n key, vd: "auth.invalid_credentials"
    public params: Record<string, unknown> = {},
  ) {
    super(code)
  }
}

async function fetchAPI<T>(path: string, opts?: RequestInit): Promise<T> {
  const res = await fetch(`${API_BASE}${path}`, {
    headers: { 'Content-Type': 'application/json', ...opts?.headers },
    credentials: 'include',
    ...opts,
  })
  if (res.status === 204) return undefined as T
  const body = await res.json().catch(() => null)
  if (!res.ok) {
    const err = body?.error
    throw new ApiError(res.status, err?.code ?? 'unknown', err?.params)
  }
  return body.data as T
}
```

**Dev:** Next.js rewrites `/api/*` → backend `localhost:8000`
**Prod:** Reverse proxy (Caddy/Nginx) route `/api/*` → backend service

---

## 7. 11 Quy Tắc Bất Biến — Không Bao Giờ Vi Phạm

| # | Quy tắc | Lý do |
|---|---------|-------|
| 1 | **Không emoji trong UI** — dùng Lucide React | Chuyên nghiệp, nhất quán, accessible |
| 2 | **Font Manrope** (400/500/600/700) — `font-family: "Manrope", sans-serif` | Hiện đại, readability cao, hỗ trợ tiếng Việt |
| 3 | **Mobile-first** — sm(≥640), lg(≥1024) | Người Việt xem trên điện thoại |
| 4 | **Touch target ≥ 44px** | WCAG 2.5.5, ngón tay cái người lớn |
| 5 | **Input luôn 16px** | Chống iPhone tự zoom (khó chịu) |
| 6 | **Bo góc rem-based** — sm=2px, md=4px, lg=8px, xl=12px | Nhất quán toàn hệ thống |
| 7 | **Dual theme — Light mặc định, manual toggle** | Thân thiện người mới, tôn trọng người dùng |
| 8 | **1 config nav duy nhất** — `NAV_ITEMS` có cờ `visible` | Tránh lạc giữa các file |
| 9 | **Server là source of truth** — localStorage chỉ cache UI | Không sync conflict |
| 10 | **TanStack Query cho server state** — không fetch trong useEffect | Cache, retry, refetch tự động |
| 11 | **TypeScript strict — không `any`** | Bắt lỗi lúc compile, không lúc runtime |

---

## 8. Icon System — Lucide React

```tsx
import { Menu, X, Sun, Moon, ChevronDown, ExternalLink, Search } from 'lucide-react'

// Kích thước chuẩn: 20px mobile, 24px desktop
<Menu className="w-5 h-5 sm:w-6 sm:h-6" aria-label="Mở menu" />

// Trong button: icon + text, không icon trần
<Button>
  <Search className="w-5 h-5" aria-hidden="true" />
  <span>Tìm kiếm</span>
</Button>
```

**Nguyên tắc:**
- Luôn có `aria-label` cho icon standalone
- Icon trong button: `aria-hidden="true"` + text label
- Stroke-width mặc định (2px), không chỉnh
- 1 icon library duy nhất — không trộn lẫn

---

## 9. Animation — Tinh Tế, Không Lố

```css
/* Transition chuẩn cho hover */
.button { transition: background-color var(--duration-fast) var(--ease-out); }

/* Fade in cho page load */
@keyframes fade-in {
  from { opacity: 0; transform: translateY(4px); }
  to   { opacity: 1; transform: translateY(0); }
}

.page-enter {
  animation: fade-in var(--duration-normal) var(--ease-out);
}
```

- Duration: 150ms (micro), 200ms (thường), 300ms (page)
- Không dùng animation > 500ms (làm chậm UX)
- `prefers-reduced-motion` — tôn trọng người dùng

---

## 10. Checklist Bootstrap Cho Dự Án Mới

### 30 Phút Đầu

- [ ] `npx create-next-app@latest` hoặc clone template
- [ ] Cài Tailwind 4: `pnpm add tailwindcss @tailwindcss/postcss`
- [ ] Cài shadcn/ui: `pnpm dlx shadcn@latest init` (Base UI, Neutral, CSS vars = YES)
- [ ] Cài font: `pnpm add @fontsource/manrope` (hoặc `next/font/google` — §2.1)
- [ ] Cài icons: `pnpm add lucide-react`
- [ ] Copy §1 (Design Tokens) vào `globals.css`
- [ ] Đổi `--color-accent` thành brand color của dự án
- [ ] Tạo `components/` theo §3.1

### 2 Giờ Đầu

- [ ] Setup responsive layout (header + drawer/sidebar)
- [ ] Tạo ThemeToggle + anti-flash script
- [ ] Tạo `nav-items.ts` — 1 config duy nhất
- [ ] Code 3-5 component theo pattern §3.2
- [ ] Test trên mobile thật (điện thoại)

---

## 11. Các Mô Hình Dự Án Thực Chiến Đã Áp Dụng Chuẩn Này

| Mô hình / Ví dụ | Loại hệ thống | Tech Stack tiêu biểu | Kết quả kiểm chứng |
|-----------------|--------------|---------------------|--------------------|
| **SaaS AI App** | Web App / SaaS AI | Next.js 16 + FastAPI + PostgreSQL + TanStack Query | Battle-test qua hàng trăm unit/e2e tests, UI mượt mà, zero CSS conflicts |
| **Catalogue / E-commerce** | Static & Responsive Web | Next.js 16 + Tailwind 4 (Static Export) + shadcn/ui | Landing page & Catalogue tĩnh tối ưu SEO, tốc độ render tức thì |

---

> **Nguồn:** Tổng hợp từ thực tiễn phát triển các hệ thống production (FRONTEND-SPEC.md, 04-stack.md, 03-conventions.md,
> design tokens và hàng loạt Quyết định Kiến trúc - ADRs được chốt hạ qua nhiều phiên thực chiến với hàng nghìn test cases).
>
> **Cách dùng:** Copy file này vào thư mục gốc dự án mới của bạn → đổi brand color ở §1.2 → tiến hành code tuân thủ tuyệt đối quy chuẩn tại §3 và §7.
