# kasirpintar — Complete Project Documentation

> Scope terbaru: frontend-only React + Vite + TypeScript + Tailwind CSS, JSON in-memory. Ketentuan backend, database, Flutter, deployment dan sinkronisasi dalam PRD awal merupakan konteks historis, bukan scope implementasi saat ini. Design System di bawah menjadi acuan implementasi terbaru.

# Part 1 — Design System (active scope)

# kasirpintar — Design System & Frontend Implementation Guide

Version 1.0 · Frontend prototype · 11 December 2026

## 1. Scope and source of truth

Dokumen ini menjadi panduan visual dan implementasi frontend kasirpintar. Referensi visual adalah gambar POS yang diberikan pengguna: sidebar kiri, pencarian dan kategori di atas katalog, kartu makanan dengan foto, order panel kanan, dan antrean order di bawah. PRD.md versi 1.0 menjadi referensi fitur bisnis; instruksi terbaru menggantikan stack dan scope implementasinya untuk tahap ini.

**Confirmed:** React + Vite, TypeScript, Tailwind CSS, local JSON dan in-memory state, tanpa backend atau database. Nama produk kasirpintar. Desain terinspirasi referensi, bukan salinan merek CHILI POS. Bahasa Indonesia/English dan light/dark mode mengikuti PRD sebelumnya.

**Proposed defaults:** React Router, Context + useReducer, Lucide React, Plus Jakarta Sans, token warna dan ukuran di bawah. Seluruh ukuran/warna merupakan interpretasi desain, bukan hasil ekstraksi pixel presisi. Desktop browser adalah target utama; tablet/mobile responsive merupakan usulan adaptasi.

**Non-goals:** database, localStorage, IndexedDB, backend, network API, payment gateway, autentikasi nyata, device binding nyata, sinkronisasi, hardware driver, penyimpanan transaksi lima tahun, deployment native Windows/Android. Semua perubahan hilang saat refresh. Prototype tidak boleh dipakai sebagai kasir production atau sumber laporan keuangan aktual. PRD.md asli tidak diubah.

## 2. Visual principles

- Clean, warm, modern F&B dashboard; prioritaskan foto makanan, bukan dekorasi berlebihan.
- Green untuk primary action dan selected state; gunakan warna status hanya untuk makna yang jelas.
- Hierarki: nama produk → harga → quantity/action; total pembayaran harus paling menonjol pada panel order.
- Compact tetapi tidak sesak: whitespace konsisten, border halus, radius 12–16 px, shadow ringan.
- Hindari gradient mencolok, glassmorphism berlebihan, ilustrasi kartun, teks kecil, dan kartu yang terlalu kotak.
- Gunakan ikon outline konsisten, bukan emoji untuk navigasi. Semua kontrol memiliki label yang dapat diakses.

## 3. Design tokens

### Semantic color palette

| Token | Light | Dark | Usage |
|---|---|---|---|
| canvas | #F4F6F5 | #101713 | App background |
| surface | #FFFFFF | #19231D | Panels, cards |
| surface-muted | #F0F4F1 | #222E26 | Inputs, secondary areas |
| border | #E1E8E3 | #35443A | Dividers, outlines |
| text | #17251C | #F1F6F2 | Primary text |
| muted | #52665A | #AABDB0 | Secondary text |
| primary | #087C36 | #56D68A | Primary action |
| primary-hover | #06642C | #76E3A0 | Hover |
| on-primary | #FFFFFF | #10251A | Text on primary |
| primary-soft | #DDF3E5 | #203D2B | Selected background |
| primary-soft-text | #145B31 | #A5F1BE | Selected text |
| danger | #B42318 | #FF9A91 | Errors, destructive |
| warning | #8A5600 | #FFD18A | Pending, low stock |
| focus | #168A48 | #76E3A0 | Keyboard focus |

Status badges: success uses primary-soft; pending uses amber tint; failed uses red tint; neutral uses surface-muted. Pair color with text/icon. Check contrast in actual rendered states against WCAG AA (4.5:1 normal text, 3:1 large text and relevant UI boundaries); palette is proposed, not audited.

### Typography

Font: Plus Jakarta Sans, fallback system-ui, sans-serif. Bundle font locally if licensed; no external font dependency required. Use tabular numerals for prices and quantities.

| Style | Size / line height | Weight |
|---|---|---|
| Page title | 24/32 px | 700 |
| Section title | 18/26 px | 600 |
| Card title | 14/20 px | 600 |
| Body | 14/20 px | 400 |
| Label | 12/18 px | 500 |
| Caption | 12/18 px | 400 |
| Checkout total | 24/32 px | 700 |

### Spacing, radius, elevation

4 px base spacing; use 4, 8, 12, 16, 20, 24, 32, 40 px. Radius: 8 input/small control, 12 button/card, 16 panel, 999 pill. Shadow card: `0 2px 8px rgb(20 45 28 / 0.06)`; floating panel: `0 12px 32px rgb(20 45 28 / 0.12)`. Icon sizes 16/20/24 px. Minimum target 44×44 px for frequent touch actions. Motion 120–200 ms, respect reduced motion.

### Tailwind CSS v4 token implementation (proposed)

```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));
:root {
  --ui-canvas: #f4f6f5;
  --ui-surface: #ffffff;
  --ui-muted-surface: #f0f4f1;
  --ui-border: #e1e8e3;
  --ui-text: #17251c;
  --ui-muted: #52665a;
  --ui-primary: #087c36;
  --ui-primary-hover: #06642c;
  --ui-on-primary: #ffffff;
  --ui-primary-soft: #ddf3e5;
  --ui-primary-soft-text: #145b31;
  --ui-danger: #b42318;
  --ui-warning: #8a5600;
  --ui-focus: #168a48;
}
.dark {
  color-scheme: dark;
  --ui-canvas: #101713;
  --ui-surface: #19231d;
  --ui-muted-surface: #222e26;
  --ui-border: #35443a;
  --ui-text: #f1f6f2;
  --ui-muted: #aabdb0;
  --ui-primary: #56d68a;
  --ui-primary-hover: #76e3a0;
  --ui-on-primary: #10251a;
  --ui-primary-soft: #203d2b;
  --ui-primary-soft-text: #a5f1be;
  --ui-danger: #ff9a91;
  --ui-warning: #ffd18a;
  --ui-focus: #76e3a0;
}
@theme inline {
  --color-canvas: var(--ui-canvas);
  --color-surface: var(--ui-surface);
  --color-surface-muted: var(--ui-muted-surface);
  --color-border: var(--ui-border);
  --color-foreground: var(--ui-text);
  --color-muted: var(--ui-muted);
  --color-primary: var(--ui-primary);
  --color-primary-hover: var(--ui-primary-hover);
  --color-on-primary: var(--ui-on-primary);
  --color-primary-soft: var(--ui-primary-soft);
  --color-primary-soft-text: var(--ui-primary-soft-text);
  --color-danger: var(--ui-danger);
  --color-warning: var(--ui-warning);
  --color-focus: var(--ui-focus);
  --font-sans: "Plus Jakarta Sans", system-ui, sans-serif;
}
```

Use semantic classes (`bg-surface`, `text-foreground`, `bg-primary`, `text-on-primary`); avoid scattered hex values. Configure `@tailwindcss/vite` if using Tailwind v4.

## 4. POS screen blueprint

Desktop reference-inspired layout (target 1440×900, not fixed canvas):

```text
┌──────────────┬─────────────────────────────────────┬─────────────────────┐
│ kasirpintar  │ Search products...       Grid/List  │ Order # / Table      │
│              ├─────────────────────────────────────┤ Dine-in | Takeaway   │
│ POS          │ All | Coffee | Meals | Snacks | ... │                     │
│ Dashboard    ├─────────────────────────────────────┤ Item image/name     │
│ Products     │ Product    Product    Product       │ Variant · qty · Rp  │
│ Inventory    │ Product    Product    Product       │ Item ...            │
│ Transactions │ Product    Product    Product       │ Order note          │
│ Shifts       │                                     │ Subtotal / Discount │
│ Reports      │                                     │ Included tax        │
│ Settings     │                                     │ Rounding / Total    │
│              ├─────────────────────────────────────┤ Cash | QRIS          │
│ User/Logout  │ Held orders: T01 | T02 | Takeaway   │ Hold | Pay now       │
└──────────────┴─────────────────────────────────────┴─────────────────────┘
```

- Sidebar: 200 px desktop, 72 px collapsed. Logo top, active item green pill, user profile and logout bottom. Navigation based on mock role; no real authorization.
- Catalog: fluid center, padding 20–24 px; search 44 px, category tiles 92–112 px wide with icon/name/count, horizontal scroll; active mint background. Search by name/SKU, category filter and grid/list toggle combine.
- Product grid: 3 columns at typical desktop width, 4 when space permits; card min width ~170 px; image aspect 4:3, object-fit cover, rounded 10 px; name max 2 lines, price, variant/stock hint, Add to Order or quantity stepper. Out of stock disables add. Use local food photographs, consistent crop, no broken external links; placeholder if asset absent.
- Order panel: 340–380 px, independent item-list scrolling, sticky totals and checkout footer. Show thumbnail, name, variant, qty, line total, remove control. Dine-in requires table number (proposed); takeaway hides table input. Notes at order level. No delivery, reservations or credit cards (reference contains features outside PRD).
- Held orders strip: compact chips with table/order label, item count, status; click to restore. Hold does not deduct stock. Active cart replacement requires confirmation or explicit hold.
- Layout uses viewport height with scrollable content, not clipped fixed-height cards; checkout remains reachable at 200% zoom.

## 5. Responsive behavior

| Width | Layout |
|---|---|
| ≥1280 px | Full three-column layout, 200 px sidebar, 340–380 px order panel |
| 1024–1279 px | Icon rail 72 px, 2–3 product columns, order panel ~320 px |
| 768–1023 px | Collapsed navigation, catalog 2–3 columns, order drawer |
| <768 px | Top bar + compact nav, 1–2 product columns, sticky cart summary opening full-screen order sheet |

Use CSS grid/flex with `minmax(0,1fr)`, `min-w-0`, and container-aware product columns. Preserve cart when switching layout. Drawer traps focus, closes on Escape and restores focus. No horizontal page overflow except intentional category strip/table scroll.

## 6. Component library

| Component | Variants / behavior |
|---|---|
| Button | primary, secondary, outline, ghost, destructive; default/hover/focus/disabled/loading |
| IconButton | 44 px touch target; accessible label and tooltip |
| Input / SearchInput | label, leading icon, error/help, clear button |
| Select / SegmentedControl | category, order type, payment method, language/theme |
| Badge | available, out of stock, held, completed, refunded, partial refund |
| ProductCard | default, selected, unavailable, image fallback |
| QuantityStepper | minus, count, plus; min 1, max available stock; remove separate |
| CategoryTile | icon, label, count, selected state |
| CartItem | thumbnail, name, variant, quantity, total, remove |
| OrderSummary | subtotal, discount, included tax, rounding, final total |
| PaymentDialog | cash input/change or static demo QRIS/manual confirmation |
| Modal / Drawer | focus trap, close, destructive confirmation |
| DataTable | sort/filter, pagination, empty state, responsive scroll |
| StatCard / RevenueChart | monthly revenue, accessible text/table alternative |
| Toast / Alert | success, warning, error; aria-live; no color-only status |
| EmptyState / Skeleton | empty cart, no products, no report data, simulated loading |
| ReceiptPreview | 58 mm preview, logo, business info, invoice, cashier, order type/table, items, totals |

Use composition and typed props; shared UI components do not import feature state. All user-visible strings through translation dictionary. Format currency using `Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 })`.

## 7. Pages and navigation

| Route | Page | Main content |
|---|---|---|
| /login | Demo login | Seed account selector or mock credentials; clearly labeled simulation |
| /pos | Point of Sale | Catalog, cart, hold, checkout |
| /dashboard | Dashboard | Monthly total revenue and line chart |
| /products | Product management | Search, category, variant, price, add/edit/soft delete; Excel import |
| /inventory | Inventory | Variant stock, Stock In/Out, movement history |
| /transactions | Transaction history | Date filter, detail, receipt preview, full/partial refund simulation |
| /shifts | Cashier shift | Opening cash, cash sales, actual closing cash, difference |
| /reports | Reports | Sales by cashier, stock movements, rounding, Excel export |
| /settings | Settings | Business profile, tax, discount cap, demo QRIS, theme, language, test print simulation |
| /users | User management | Six fixed roles; mock user creation/reset by Owner/Admin |
| /audit | Audit history | Login/logout and stock movements |

Routes and mock permission mapping are proposed; refund permissions remain TBD. No supplier/customer management, operational expenses, split bill, delivery or reservation modules. Device registration may be represented as a demo label only. HPP/profit views limited to mock Owner/Finance; no real data security. Unresolved features should be disabled with explanation rather than falsely represented as confirmed.

## 8. Project architecture (feature-first)

```text
kasirpintar/
├── public/
│   └── images/                  # Local product photos, logo, demo QRIS
├── src/
│   ├── app/
│   │   ├── App.tsx
│   │   ├── router.tsx
│   │   ├── providers.tsx
│   │   └── store/               # Root state, reducer, selectors, actions
│   ├── layouts/
│   │   ├── AppLayout.tsx
│   │   └── PosLayout.tsx
│   ├── components/
│   │   ├── ui/                  # Button, Input, Dialog, Badge, DataTable
│   │   └── navigation/          # Sidebar, Topbar, MobileNav
│   ├── features/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── products/
│   │   ├── inventory/
│   │   ├── pos/
│   │   │   ├── components/      # ProductGrid, ProductCard, CartPanel
│   │   │   ├── hooks/           # useCart, useProductFilters
│   │   │   ├── domain/          # Cart calculations and validation
│   │   │   └── pages/PosPage.tsx
│   │   ├── payments/
│   │   ├── transactions/
│   │   ├── shifts/
│   │   ├── reports/
│   │   ├── users/
│   │   ├── settings/
│   │   └── audit/
│   ├── data/
│   │   ├── seeds/               # JSON fixtures only
│   │   │   ├── products.json
│   │   │   ├── categories.json
│   │   │   ├── users.json
│   │   │   ├── transactions.json
│   │   │   ├── stock-movements.json
│   │   │   ├── shifts.json
│   │   │   └── settings.json
│   │   └── createInitialState.ts
│   ├── types/                  # Shared domain contracts
│   ├── lib/                    # Currency, date, ID, Excel utilities
│   ├── i18n/                   # id.ts, en.ts, translation hook
│   ├── styles/                 # tokens.css, globals.css
│   ├── test/                   # Shared test setup and fixtures
│   └── main.tsx
├── docs/
│   └── design system.md
├── index.html
├── vite.config.ts
├── tsconfig.json
└── package.json
```

Feature folders use `pages/`, `components/`, `hooks/`, `domain/` only as needed. App store coordinates cross-feature mutations. Dependency direction: app/layout → features → shared UI/lib/types; shared UI never imports features; pure domain functions never import React. Avoid circular imports, duplicate state, giant App.tsx and generic dumping-ground folders. Keep all code identifiers, comments and file names in English. Use strict TypeScript; no `any` for domain contracts.

## 9. JSON and in-memory state

JSON is read-only seed data bundled by Vite. Clone seed data once at app startup (e.g. `structuredClone`), then use immutable reducer updates. No `fetch`, persistence middleware, database SDK, localStorage, sessionStorage or IndexedDB. React Router navigation retains state while the provider remains mounted. Browser refresh resets all changes; show a persistent demo notice and optional Reset Demo action with confirmation.

Example `products.json` (fictional data):

```json
[
  {
    "id": "prod-001",
    "name": "Classic Beef Burger",
    "categoryId": "cat-meals",
    "sku": "BRG-001",
    "barcode": "DEMO-BRG-001",
    "image": "/images/products/beef-burger.webp",
    "unit": "portion",
    "isActive": true,
    "variants": [
      { "id": "var-001", "name": "Regular", "price": 35000, "cost": 18000, "stock": 24 },
      { "id": "var-002", "name": "Large", "price": 45000, "cost": 23000, "stock": 12 }
    ]
  }
]
```

```ts
export interface ProductVariant {
  id: string;
  name: string;
  price: number;
  cost: number;
  stock: number;
}
export interface CartItem {
  productId: string;
  variantId: string;
  quantity: number;
}
export type OrderType = 'dine-in' | 'takeaway';
export type PaymentMethod = 'cash' | 'qris';
export interface Cart {
  items: CartItem[];
  orderType: OrderType;
  tableNumber?: string;
  note: string;
  discountPercent: number;
}
```

Represent products without options as one Default variant. Use integer IDR amounts and integer quantities. Transaction snapshots store product/variant name, unit price, quantity, discount, included tax, rounding, payment method and cashier. Use `crypto.randomUUID()` for demo entity IDs; invoice date + sequence is session-local and not globally unique. Derive cart totals and reports via selectors, not duplicated state. Reducer actions include ADD_ITEM, UPDATE_QUANTITY, HOLD_ORDER, COMPLETE_SALE, STOCK_IN, STOCK_OUT, OPEN_SHIFT, CLOSE_SHIFT, RESET_DEMO. Complete sale validates and updates stock, transaction and cart together in one reducer transition; never deduct twice on rapid clicks.

## 10. Interaction and calculation rules

Confirmed business rules from PRD: open shift before sale, stock per variant, no negative stock, hold without deduction, payment before completion, Cash and QRIS static/manual, percentage discount capped by Owner, tax-inclusive pricing, round both payment methods to nearest Rp1,000, full/partial refund without restock, no mandatory refund reason.

Proposed demo calculation (not approved fiscal policy): subtotal = sum(price × quantity); discount = rounded subtotal × discount rate; discounted total = subtotal − discount; included tax = round(discounted total × taxRate / (100 + taxRate)); rounded total = Math.round(discounted total / 1000) × 1000; rounding adjustment = rounded total − discounted total. Tax is shown as included, not added again. Cash change = received − rounded total; reject insufficient cash. Example Rp35,000 + Rp18,500, 10% discount → Rp48,150; rounded Rp48,000; adjustment −Rp150; cash Rp50,000 → change Rp2,000. Define tax/discount allocation for refunds before enabling realistic partial refund calculations; otherwise clearly label simulation and prevent refunds exceeding original payment. No real QRIS code: use visibly marked non-payable placeholder. No card payment.

Printer integration: receipt and kitchen ticket previews only, optional browser print dialog for receipt; no USB/Bluetooth claim or silent printing. Test Print opens demo preview. Failed-print simulation supports reprint without new sale. Offline indicator is a demo toggle; offline mode allows cash only. No guarantee of app reload offline, durable storage or sync.

## 11. Implementation sequence

1. Scaffold Vite React TS, Tailwind, semantic tokens, strict linting; install routing/icons if accepted.
2. Implement layouts and UI primitives; seed JSON and root reducer; build POS screen first to match reference.
3. Implement search/filter, variant selection, quantity, cart, hold, shift and checkout simulations.
4. Add product/inventory/history/report pages, demo settings/users/audit, Excel import/export using a client-side library if selected. Validate imported rows before mutation.
5. Add bilingual dictionaries, dark mode, responsive behavior, accessibility and tests. All preferences remain in memory.

## 12. Acceptance checklist

- [ ] `npm run build` passes TypeScript and Vite production build.
- [ ] Desktop visual layout resembles reference: green active sidebar, category tiles, food grid, order panel and held-order strip.
- [ ] Search, category filter, grid/list, variant selection and quantity controls work with local JSON.
- [ ] Checkout blocked without open shift, empty cart, insufficient cash or stock; completed sale updates inventory exactly once.
- [ ] Cash and QRIS demo flows apply nearest-thousand rounding; tax-inclusive total does not double-charge tax.
- [ ] Held orders restore without losing data; reprint does not duplicate sale.
- [ ] All data mutations are in-memory; refresh restores seed; no API calls or database dependencies.
- [ ] Mobile/tablet layout has reachable checkout, keyboard focus, visible labels, readable contrast and no unintended overflow.
- [ ] Indonesia/English and light/dark work consistently; reports use same transaction state as POS.
- [ ] No misleading claim of real payment, auth, hardware, persistence or production readiness.

## 13. Open decisions and limitations

Exact font, photo assets, final palette, logo, chart/Excel library, role permissions, refund allocation, split payment, void, offline reporting and printer protocol remain unconfirmed. Use safe demo defaults only, clearly marked as proposed. Reference image is a single low-resolution screenshot, not a complete design specification; secondary screens and dark/mobile layouts are design extensions. This document is a design/implementation specification, not an implemented frontend or verified UI. Production requirements from original PRD require separate work if reinstated.


---

# Part 2 — Original PRD (historical requirements)

# Product Requirements Document — kasirpintar

Version: 1.0 | Date: 2026-12-11 | Status: Requirements baseline; technical decisions pending

## 01. Document Information
Dokumen berbahasa Indonesia dengan terminologi teknis Inggris. Status: **Confirmed** = keputusan pengguna; **Proposed** = rekomendasi belum disetujui; **TBD** = belum ditentukan; **Out of Scope** = fitur ditolak atau pengecualian eksplisit. ID requirement digunakan untuk traceability. Dokumen ini bukan persetujuan release production.

## 02. Executive Summary
kasirpintar adalah POS single business, single outlet, dengan satu perangkat kasir aktif, mendukung website, Windows dan Android, serta transaksi hybrid online/offline. Target jangka panjang universal lintas bisnis; tipe produk awal F&B. Pembayaran Cash dan QRIS statis dengan konfirmasi manual. Fokus pada transaksi, stok, shift, laporan sederhana dan pencetakan.

## 03. Product Vision
Menyediakan POS yang mudah digunakan dan tetap dapat melakukan penjualan tunai saat koneksi terputus, dengan integritas stok dan riwayat transaksi yang dapat dipercaya.

## 04. Product Objectives
- Mempercepat checkout dine-in dan takeaway.
- Menjaga stok per varian dan mencegah stok negatif.
- Mendukung rekonsiliasi kas dan laporan omzet bulanan.
- Menjaga konsistensi transaksi lokal dan pusat tanpa duplikasi.
- Menyediakan antarmuka Indonesia/English dan light/dark mode.

## 05. Target Users
Owner, Administrator, Manager, Cashier, Warehouse Staff, Finance Staff. Pelanggan walk-in tidak membutuhkan akun. Target awal operasional F&B; dukungan jenis bisnis lain belum dirinci.

## 06. Product Scope
Confirmed: single business/outlet, satu perangkat kasir aktif, fixed RBAC, katalog, inventory, POS, shift, refund, laporan, printer, Excel import/export. Tidak ada supplier management, customer management, payment gateway, split bill, barcode scanner, cash drawer fisik atau customer display. Purchasing independen, BOM, waste dan expiration masih TBD; usulan menunda purchasing pada versi pertama.

## 07. User Roles & Permissions
Akun hanya dibuat Owner/Administrator. Akses laporan HPP dan keuntungan hanya Owner/Finance Staff. Role fixed; permission matrix berikut **Proposed**, bukan otorisasi final. O=Owner, A=Administrator, M=Manager, C=Cashier, W=Warehouse, F=Finance.

| Permission | Proposed roles |
|---|---|
| Dashboard | O,A,M,F |
| Manage users/devices/settings | O,A |
| Manage products | O,A,M,W |
| Manage selling prices | O,A,M |
| Stock in/out | O,A,M,W |
| POS and shift | O,A,M,C |
| Transaction history | O,A,M,F; C own transactions |
| Refund | TBD (proposal O,A,M) |
| Sales report/export | O,A,M,F |
| Inventory report | O,A,M,W |
| HPP/profit report | O,F (Confirmed) |
| Reconciliation | O,A,M,F |
| Audit/backup management | O,A |

Permission export harus mengikuti pembatasan data sumber. Hak reset password O,A confirmed. Hak akses lainnya perlu sign-off.

## 08. Functional Requirements

| ID | Module | Confirmed requirement |
|---|---|---|
| AUTH-01 | Authentication | Username/password, minimal 8 karakter; reset oleh Owner/Admin; tanpa 2FA |
| AUTH-02 | Session | Tidak otomatis logout selama shift aktif |
| USR-01 | Users | Enam role fixed; pembuatan akun hanya Owner/Admin |
| DEV-01 | Devices | Hanya perangkat terdaftar; registrasi otomatis setelah login berhasil; satu perangkat kasir aktif |
| CFG-01 | Settings | Owner dapat mengatur batas diskon kasir; persentase pajak configurable; harga tax-inclusive |
| CFG-02 | Localization | Indonesia/English; light/dark mode |
| PRD-01 | Products | Nama produk, SKU/barcode otomatis, kategori sederhana, varian warna/ukuran/rasa, satu unit per produk, harga jual normal, HPP configurable per tipe produk |
| PRD-02 | Products | Import Excel dan soft delete |
| INV-01 | Inventory | Satu lokasi penyimpanan; stok terpisah per varian; Stock In/Out; stok tidak boleh negatif |
| POS-01 | Order | Dine-in/takeaway; katalog grid/list; nomor meja sederhana; walk-in |
| POS-02 | Cart | Tambah/kurangi jumlah, hapus item, pilih varian, catatan keseluruhan order, hold pending |
| POS-03 | Checkout | Diskon persentase; harga termasuk pajak; bayar sebelum diproses; completed segera setelah pembayaran berhasil |
| POS-04 | History | Invoice tanggal + nomor urut; filter riwayat berdasarkan tanggal; cetak ulang struk |
| PAY-01 | Payment | Cash dan QRIS statis, tanpa gateway; QRIS ditampilkan pada layar dan dikonfirmasi manual kasir |
| PAY-02 | Cash | Input nominal diterima; offline hanya Cash |
| PAY-03 | Rounding | Pembulatan ke Rp1.000 terdekat untuk Cash dan QRIS |
| REF-01 | Refund | Full dan partial refund berdasarkan produk; alasan tidak wajib; stok tidak dikembalikan |
| SHIFT-01 | Shift | Opening/closing shift; transaksi dilarang tanpa opening shift; total cash sales; selisih kas otomatis |
| FIN-01 | Reporting | Total Revenue, revenue trend line chart, periode bulanan, Sales by Cashier |
| FIN-02 | Reporting | Stock In History, Stock Out History, Payment Rounding Report; export Excel (.xlsx) |
| FIN-03 | Finance | Simple Financial Reporting; rekonsiliasi QRIS manual berdasarkan laporan merchant; tidak ada pengeluaran operasional atau pemasukan lain |
| HW-01 | Hardware | Thermal receipt 58mm USB; satu kitchen printer Bluetooth; otomatis cetak setelah pembayaran |
| HW-02 | Hardware | Test Print; tampilkan error dan cetak ulang manual bila gagal |
| HW-03 | Receipt | Logo, nama bisnis, alamat, telepon, nama kasir, order type dan nomor meja |
| AUD-01 | Audit | Login/logout dan Stock In/Out merupakan coverage eksplisit terbaru |
| DATA-01 | Retention | Simpan transaksi selama 5 tahun; tindakan setelahnya TBD |

Catatan: kategori pengeluaran gaji, listrik/air, bahan baku, sewa, internet dipilih tetapi fitur pengeluaran ditolak; kategori tidak aktif dalam baseline. Net profit lengkap tidak dapat dihitung tanpa biaya operasional. Definisi omzet gross/net terhadap refund, pajak dan rounding masih perlu persetujuan. Audit semua aktivitas penting pernah diminta; perlu konfirmasi apakah coverage terbaru merupakan minimum atau pembatasan.

## 09. Non-Functional Requirements
Confirmed: production-ready, hybrid connectivity, single active cashier device, data retention 5 tahun. Proposed: atomic writes, durable local persistence, idempotent sync, responsive UI, accessibility, TLS, secure credential storage, observability, backup dan restore test. Target latency, throughput, availability, RPO/RTO dan kapasitas data belum ditentukan; ukur dengan perangkat nyata sebelum release.

## 10. Business Rules
- BR-01: transaksi penjualan memerlukan shift terbuka.
- BR-02: stok berkurang setelah pembayaran berhasil, bukan saat hold; stok negatif dilarang.
- BR-03: pembayaran offline hanya Cash; QRIS manual harus diverifikasi melalui laporan/notifikasi merchant (proposed kontrol verifikasi).
- BR-04: refund penuh/sebagian tidak menambah stok; alasan tidak wajib.
- BR-05: diskon persentase tunduk pada batas yang dikonfigurasi Owner.
- BR-06: Cash dan QRIS dibulatkan ke Rp1.000 terdekat. Proposed: simpan nilai sebelum pembulatan, adjustment bertanda, nilai final; tie Rp500 dibulatkan naik, perlu konfirmasi.
- BR-07: harga termasuk pajak; tarif configurable. Proposed: snapshot tarif, diskon, pajak dan HPP pada transaksi; urutan perhitungan, alokasi rounding/refund dan perlakuan pajak perlu sign-off.
- BR-08: satu perangkat kasir aktif; pergantian perangkat saat offline tidak boleh diasumsikan aman.
- BR-09: Proposed: transaksi selesai immutable; reprint tidak membuat transaksi atau stock movement baru; kegagalan printer tidak membatalkan pembayaran.
- BR-10: Proposed: expected cash = opening cash + cash receipts - cash refunds + cash adjustments yang diizinkan; selisih = actual closing cash - expected cash. Cash movements dan aturan refund masih TBD.

## 11. User Stories
| ID | As a user, I want | Trace |
|---|---|---|
| US-01 | Cashier: login dan membuka shift sebelum berjualan | AUTH-01, SHIFT-01 |
| US-02 | Cashier: memilih produk/varian, hold order, checkout | POS-01–03 |
| US-03 | Cashier: menerima Cash saat offline | PAY-02 |
| US-04 | Cashier: mengonfirmasi QRIS statis secara manual | PAY-01 |
| US-05 | Authorized user: refund sebagian atau seluruh produk | REF-01 |
| US-06 | Warehouse Staff: mencatat stok masuk/keluar per varian | INV-01; role proposed |
| US-07 | Owner: melihat omzet bulanan dan ekspor Excel | FIN-01–02 |
| US-08 | Finance Staff: melihat HPP dan rekonsiliasi | FIN-03 |
| US-09 | Cashier: mencetak struk dan kitchen ticket | HW-01–03 |
| US-10 | Owner/Admin: membuat akun dan reset password | USR-01, AUTH-01 |

## 12. Acceptance Criteria
| Test | Given / When / Then |
|---|---|
| AC-01 | Shift belum terbuka / checkout / ditolak |
| AC-02 | Stok varian A=3 / bayar 2 unit A / A=1, varian B tidak berubah |
| AC-03 | Stok A=1 / bayar 2 / transaksi ditolak tanpa stok negatif |
| AC-04 | Order di-hold / belum bayar / stok belum berkurang |
| AC-05 | Offline / pilih QRIS / ditolak; Cash tetap dapat digunakan pada platform offline yang disetujui |
| AC-06 | Total sebelum rounding Rp12.300 atau Rp12.700 / checkout / total Rp12.000 atau Rp13.000 untuk kedua metode |
| AC-07 | Transaksi berisi 3 unit / refund 1 unit / stok tidak bertambah; refund tercatat |
| AC-08 | Printer gagal setelah pembayaran / reprint manual / transaksi tidak digandakan (proposed integrity control) |
| AC-09 | Manager meminta laporan HPP / API dan UI / akses ditolak |
| AC-10 | Bulan dipilih / laporan diekspor / Excel berisi data periode yang sesuai |
| AC-11 | Opening cash Rp100.000, cash sales Rp50.000, tanpa refund/adjustment, actual Rp145.000 / close / selisih -Rp5.000 |
| AC-12 | Sync request dikirim ulang / server menerima event sama / hanya satu transaksi dan satu set stock movements (proposed) |
| AC-13 | Login/logout atau Stock In/Out / aksi berhasil / audit tercatat |
| AC-14 | Device kedua mencoba aktif / device pertama masih aktif / tidak ada dua sesi kasir aktif |
| AC-15 | Produk di-soft-delete / buka transaksi lama / riwayat tetap dapat dibaca (proposed snapshot) |
| AC-16 | Password 7 karakter / buat/reset akun / ditolak |

## 13. User Flow
```mermaid
flowchart TD
 A[Login] --> B[Registered device validation]
 B --> C[Open shift]
 C --> D[Select order type and products]
 D --> E[Cart]
 E -->|Hold| H[Pending order]
 H --> E
 E --> F[Discount tax and rounding]
 F --> G{Payment method}
 G -->|Cash| I[Enter received amount]
 G -->|QRIS online| J[Manual confirmation]
 I --> K[Successful payment]
 J --> K
 K --> L[Complete sale and deduct stock]
 L --> M[Print receipt and kitchen ticket]
 M --> N[History or next sale]
 N --> O[Close shift and reconcile]
```
Flow merupakan rancangan; atomic commit, failure handling dan sync policy belum disetujui secara detail.

## 14. Application Pages
Proposed page inventory: Login, Dashboard, POS Catalog, Cart/Checkout, Held Orders, Transaction History/Detail, Refund, Open/Close Shift, Products/Variants/Categories, Excel Import, Inventory/Stock In/Out, Users, Devices, Business/Tax/Discount/QRIS Settings, Printer Test, Reports/Export, Reconciliation, Audit Logs, Sync Status, Profile/Language/Theme. Pembagian halaman per platform dan akses role menunggu finalisasi.

## 15. Technology Stack
| Layer | Confirmed | Proposed if TBD |
|---|---|---|
| Web | Next.js + TypeScript | — |
| Windows/Android | Flutter + Dart | Shared codebase |
| Web deployment | Vercel | — |
| Backend | TBD | NestJS + TypeScript |
| Central database/provider | TBD | PostgreSQL / Supabase |
| Local database | TBD | SQLite + Drift |
| ORM | TBD | Prisma |
| API | TBD | REST + OpenAPI |
| Backend architecture | TBD | Modular Monolith |
| Auth | TBD | JWT + refresh token + device binding |
| Sync | TBD | Custom engine + transactional outbox |
| Repository | TBD | Monorepo |
| Backend hosting | TBD | Docker + VPS |
| Environments | TBD | Local/Staging/Production |
| Infrastructure budget | TBD | Estimate after stack selection |

## 16. Proposed System Architecture
```mermaid
flowchart LR
 W[Next.js Web] --> A[Backend API]
 P[Flutter Windows / Android] --> L[Local database]
 L --> S[Sync engine]
 S <--> A
 A --> D[Central database]
 P --> H[Native hardware adapters]
 H --> R[USB receipt printer]
 H --> K[Bluetooth kitchen printer]
```
Proposed web online-only; actual offline platform coverage TBD. Hardware access web requires separate validation. Backend is authoritative for synchronized business data. Local commit must be durable for offline sales. Device registration is distinct from authorization to become active cashier.

## 17. Proposed Database Architecture
Logical entities, not final SQL schema. Proposed relational model, UUID, foreign keys, unique constraints and integer Rupiah amounts.

| Entity | Purpose / key relationships |
|---|---|
| users, roles, permissions, role_permissions | Fixed RBAC; user belongs to role |
| devices, refresh_tokens | Registered devices and sessions; token table conditional |
| business_settings, tax_settings, printer_settings | Business and device configuration |
| dining_tables | Optional simple table master |
| products, product_categories, product_variants | Category to products; product to variants |
| inventory_balances, stock_movements | Balance and ledger per sellable SKU/variant |
| stock_cost_layers | Conditional on costing method |
| cashier_shifts, cash_movements | Shift and cash adjustments (conditional) |
| transactions, transaction_items, payments | Sale header, item detail, payment |
| refunds, refund_items | Refund references original sale/items |
| payment_reconciliations | Cash/QRIS reconciliation |
| sync_events, audit_logs | Sync deduplication and audit |

Proposed constraints: unique SKU/barcode and invoice; nonnegative stock; cumulative refunded quantity/value cannot exceed original eligible quantity/value; atomic payment/stock commit; one active cashier device; soft delete products. Products without variants need a sellable SKU representation. Final schema, PK type, cardinality, indexes, costing and tax precision TBD.

### Proposed REST API contract
| Method | Path (prefix /api/v1) |
|---|---|
| POST | /auth/login, /auth/logout, /auth/refresh |
| GET / POST | /users, /products |
| POST | /devices/register, /products/import |
| PATCH / DELETE | /products/:id |
| GET | /inventory |
| POST | /inventory/stock-in, /inventory/stock-out |
| POST | /shifts/open, /shifts/:id/close |
| GET / POST | /transactions |
| GET | /transactions/:id |
| POST | /transactions/:id/refunds |
| GET | /reports/revenue, /reports/cashiers, /reports/rounding, /reports/export |
| POST / GET | /sync/push (POST), /sync/pull (GET) |
| GET | /audit-logs |

Endpoint list illustrative, not exhaustive; authentication, versioning, error contract, pagination and idempotency specification TBD.

## 18. Offline & Synchronization
Confirmed hybrid online/offline, Cash only offline, single active cashier. Proposed: cache product/price/tax/stock and shift; commit sale, stock change and outbox event in one local transaction; push with unique event ID; server validates and acknowledges atomically; pull versioned changes; retry without duplicate writes; expose pending/failed status. Never silently discard rejected paid sales. Reconcile exceptions manually with authorized user. Proposed reserve stock for active cashier and restrict conflicting server stock reductions; do not permit force takeover while offline unless safe fencing and recovery are defined. Invoice sequence allocation, master data edits, offline login, duration, reporting, printing and refund scope TBD. Single device alone does not prevent server-side stock conflicts.

## 19. Security Requirements
Confirmed password minimum 8 characters, Owner/Admin reset, no 2FA, no automatic logout during active shift, automatic device registration after login, fixed RBAC, audit login/logout and stock in/out. Proposed baseline: Argon2id, TLS, server-side permission checks, parameterized queries, rate limiting, secure OS credential storage, encryption at rest, session revocation, append-only audit, sanitized errors, secret management. Automatic registration must not bypass active-device restrictions. Offline revocation cannot take effect instantly; maximum offline validity and takeover policy are release blockers. No raw passwords or secrets in logs. Proposed audit expansion to payments, refunds, price changes, device and permission changes.

## 20. Testing Requirements
Proposed: unit tests for rounding, discount, tax, refund and stock; integration tests for auth/RBAC, shift, atomic transactions, import/export and reconciliation; E2E checkout online/offline; network interruption, retry, app crash and duplicate sync tests; device takeover conflict tests; Windows USB and Bluetooth printer tests, Android USB OTG/Bluetooth tests; test print and reprint; locale/theme tests; security and backup restore tests. Use actual selected printer models before production acceptance. Performance thresholds TBD.

## 21. Deployment Requirements
Confirmed web on Vercel. Proposed CI/CD, isolated staging/production, migration rollback strategy, environment secrets, monitoring, backup verification, signed Windows installer and Android distribution. Backend/database hosting, domains, distribution channel, backup cadence and budget TBD.

## 22. Development Roadmap
Proposed sequence (no committed dates): 1. Resolve blocking decisions and hardware proof of concept. 2. Identity, RBAC, devices, settings. 3. Products and inventory. 4. POS, shift, Cash/QRIS and rounding. 5. Refund, printing, reporting. 6. Offline sync and conflict recovery (design and prototype from phase 1). 7. Security hardening, E2E, UAT, deployment. Dependencies may require parallel work.

## 23. Out of Scope
Confirmed exclusions: supplier management, customer accounts/CRM, payment gateway, split bill, operational expense recording, other income, barcode scanner, physical cash drawer, customer display, 2FA, multi-business/multi-outlet, simultaneous active cashier devices. Full accounting not selected. Proposed defer supplier purchasing workflows; split payment is distinct from split bill and remains TBD. BOM/waste/expiration/minimum stock alerts not excluded until decided.

## 24. Risks & Dependencies
| Risk | Mitigation proposed |
|---|---|
| Offline sale conflicts with server stock | Allocation/reservation and controlled stock writes |
| Device takeover while disconnected | Fencing, sync before handover, offline expiry |
| Duplicate payment/stock on retry | Idempotency and atomic transactions |
| Manual QRIS false confirmation | Merchant verification and reconciliation |
| USB/Bluetooth compatibility unknown | Hardware PoC before purchase/release; ESC/POS candidate |
| Refund/rounding/tax ambiguity | Approve calculation contract and examples |
| Five-year retention may not satisfy applicable obligations | Validate legal/tax requirements before deletion |
| No expense data | Do not represent gross margin as complete net profit |
| Automatic device registration | Separate registration from active device authorization |
| Local device loss before sync | Durable storage, recovery strategy and explicit residual risk |

## 25. Open Technical & Business Decisions
All items below are TBD unless explicitly confirmed elsewhere. Proposed solutions do not constitute approval.

| Area | Decisions outstanding |
|---|---|
| Stack | Backend, central/local DB, provider, ORM, API, architecture, auth implementation, sync engine, repository, backend deployment, environments, budget |
| Data | PK, database model, ledger vs direct balance, BOM, batch/expiration, waste, minimum stock, costing method, price/HPP snapshot, completed transaction mutability, backup, API documentation, logo/QRIS storage |
| Purchasing | Independent purchase workflow, purchase types, payment, receipt, stock addition, price, returns, approval, evidence, history, payable and additional costs; supplier-specific fields not applicable if supplier module omitted |
| Offline | Platform coverage, sync trigger, data scope, master data edits, server stock changes, duplicate prevention, invoice numbering, offline reporting, offline printing, offline auth, max duration, offline refund |
| Payments | Split payment, void/reversal, refund roles and approval, refund disbursement method, cash movements, rounding tie/refund allocation, tax calculation, cash change validation |
| Security | Failed login protection, active device handover, remote revocation, final permission matrix, sensitive action approval, audit deletion and expanded coverage, local DB protection, backup/recovery |
| POS | Price override, table requirement, invoice formatting, held order lifecycle, receipt financial fields and kitchen ticket format |
| Reporting | Revenue definition, HPP/profit report details, report visibility and offline freshness, reconciliation workflow |
| Hardware | Printer protocol, printer models, offline printing, platform-specific compatibility |
| Retention | Archive/delete after 5 years, applicable legal obligations |
| Operations | Performance targets, SLA, RPO/RTO, deployment/distribution, support process |

Release blockers: final authorization matrix; offline stock/device conflict policy; transaction/payment/refund calculation contract; secure offline authentication; hardware compatibility; tested backup/recovery; retention compliance. Resolve before production, not necessarily before prototyping.

## 26. Definition of Done
Proposed release gate: confirmed requirements implemented and traced to passing acceptance tests; blocking TBD decisions approved; no critical security or data integrity defects; actual hardware tested; offline recovery and duplicate prevention verified; RBAC tested server-side; backup restore validated; deployment and rollback documented; UAT signed off. Requirements gathering complete does not mean implementation or production readiness has been achieved.
