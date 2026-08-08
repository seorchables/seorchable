# TASK 1.0 — SEORCHABLE PRODUCT SURFACE & UX ARCHITECTURE

---

## 1. EXECUTIVE SUMMARY

### 1.1 Purpose & Scope
This document defines the canonical **Product Surface and UX Architecture** for Seorchable. This is a **PLANNING and ARCHITECTURE blueprint only**. No source code, database structures, billing gateways, or route configurations are modified as part of this task. All implementation details described as "Current" are verified repository facts, while all "Canonical Target" or "Proposed" details describe the intended future architecture.

### 1.2 Core Product Vision
Traditional search engine optimization (SEO) and modern artificial intelligence search optimization (AEO/GEO) are not mutually exclusive; they are deeply complementary. Seorchable positions both as first-class, equal-priority product capabilities. Traditional SEO secures crawlability, indexability, and clean schema references, while AI Search Optimization (AEO/GEO) manages brand visibility, synthesis risks, and response citations across generative AI systems.

The product vision transitions Seorchable into a unified, authenticated SaaS dashboard workspace:
- **Unauthenticated Users** land on explanatory, localized public marketing and product pages.
- **Authenticated Users** enter one unified, tenant-isolated dashboard workspace where Free capabilities are ready to use and Paid capabilities are visible but locked behind elegant glassmorphic overlays with upgrade CTAs.

---

## 2. PRODUCT TAXONOMY (THE SEVEN CANONICAL CATEGORIES)

To eliminate fragmented nomenclature and organize Seorchable’s features, we establish a unified taxonomy organized into **seven primary product categories**. Traditional "Technical SEO" is classified as a core capability within the broader **SEO Intelligence** category, ensuring a clean and consistent taxonomic hierarchy throughout the platform.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                   SEORCHABLE PLATFORM                                  │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │
         ┌──────────────────────────────────┴──────────────────────────────────┐
         ▼                                                                     ▼
┌─────────────────────────────────┐                                 ┌──────────────────────────────────┐
│      1. SEO INTELLIGENCE        │                                 │   2. AI VISIBILITY / AEO / GEO   │
├─────────────────────────────────┤                                 ├──────────────────────────────────┤
│ • [Verified] Technical Optimizer│                                 │ • [Verified] AEO Intel Audits    │
│ • [Planned] Schema Generator    │                                 │ • [Verified] AI Scorecard Detail │
│ • [Verified] Crawler Engine     │                                 │ • [Verified] Prompt Simulator    │
└─────────────────────────────────┘                                 └──────────────────────────────────┘
         ┌──────────────────────────────────┼──────────────────────────────────┐
         ▼                                  ▼                                  ▼
┌─────────────────────────────────┐ ┌─────────────────────────────────┐ ┌──────────────────────────────────┐
│     3. CONTENT INTELLIGENCE     │ │   4. COMPETITIVE INTELLIGENCE   │ │  5. BRAND & CITATION INTEL.      │
├─────────────────────────────────┤ ├─────────────────────────────────┤ ├──────────────────────────────────┤
│ • [Verified] Content Studio     │ │ • [Verified] Competitor Radar   │ │ • [Verified] Brand Auth Index    │
│ • [Verified] Document Ingestion │ │ • [Planned] Opp. Strategy Map   │ │ • [Verified] Citation Alerts     │
└─────────────────────────────────┘ └─────────────────────────────────┘ └──────────────────────────────────┘
         ┌──────────────────────────────────┴──────────────────────────────────┐
         ▼                                                                     ▼
┌─────────────────────────────────┐                                 ┌──────────────────────────────────┐
│   6. KNOWLEDGE & ENTITY INTEL.  │                                 │     7. ANALYTICS & REPORTING     │
├─────────────────────────────────┤                                 ├──────────────────────────────────┤
│ • [Verified] Interactive Graph  │                                 │ • [Verified] LLM Bias Analytics  │
│ • [Planned] Schema Exports      │                                 │ • [Verified] Sentiment Trackers  │
└─────────────────────────────────┘                                 └──────────────────────────────────┘
```

### 2.1 Taxonomic Definitions & Scope

1. **SEO Intelligence (including Technical SEO):** Core technical crawls, robot permissions, indexability diagnostics, sitemap verification, and JSON-LD schema audits.
2. **AI Visibility / AEO / GEO:** Analytics measuring visibility across leading AI models (Gemini, Claude, GPT-4, Perplexity), simulated user prompts, synthesis risks, and response attribution scorecard reporting.
3. **Content Intelligence:** AI-assisted editorial environments mapping document chunking, semantic word checks, terminology optimization, and vector ingestion.
4. **Competitive Intelligence:** Multi-competitor analytics comparing brand performance on multi-metric radar views and storing comparative historical metrics.
5. **Brand & Citation Intelligence:** Mention alerts, brand authority indexes, web citation streams, and AI conversation sentiment tracking.
6. **Knowledge Graph / Entity Intelligence:** Topological node-edge graph maps representing organization entity networks and structured data connections.
7. **Analytics & Reporting:** Live analytics presenting model bias counters, token consumption trackers, usage reports, and scheduling exports.

---

## 3. COMPLETE CURRENT-SERVICE MIGRATION MATRIX

The following matrix maps Seorchable's **10 user-facing services** from their current repository layouts to their proposed canonical targets in the unified dashboard.

*Note: All current routes are verified to exist in the codebase today. Proposed routes represent the planned target locations.*

| Service ID | Current Service Name (UI) | Verified Current Route | Current Implementation Maturity | Proposed Category | Proposed Canonical Target Route | Type | Proposed Free / Paid Entitlement | Existing Public Page Disposition | Migration Priority | Dependencies & Blockers |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SRV-001** | **AEO Intelligence Audits** | `/dashboard/audits` | PRODUCTION IMPLEMENTED | AI Visibility / AEO / GEO | `/dashboard/aeo/audits` | Standalone Page | **FREE:** 3 audits per month (Proposed limit).<br>**PAID:** Unlimited audits, recursive site-wide crawls (Planned). | Transformed into an educational product introduction landing page. | **HIGH** | None. Backend is highly stable. |
| **SRV-002** | **AEO Scorecard / Audit Detail** | `/dashboard/audits/[id]` | PRODUCTION IMPLEMENTED | AI Visibility / AEO / GEO | `/dashboard/aeo/audits/[id]` | Standalone Page | **FREE:** View aggregate score, 3 Recommendations (Proposed limit).<br>**PAID:** Access full detailed scorecard, complete AI recommendations. | Simulated on root home landing page using interactive mock views. | **HIGH** | Consolidating SRV-001 target routing. |
| **SRV-003** | **Brand & Citation Monitoring** | `/dashboard/brand-monitoring` | MOCK / SIMULATION | Brand & Citation Intelligence | `/dashboard/brand/citations` | Standalone Page | **FREE:** View latest 5 citations, basic Brand Authority (Proposed limit).<br>**PAID:** Real-time stream alerts, full sentiment index, CSV downloads. | Product marketing landing page detailing "AI Citation Management". | **MEDIUM** | Ingestion feeds integration for live citation crawls. |
| **SRV-004** | **AEO RAG Query Dashboard** | `/dashboard/query` (Duplicate: `/dashboard/rag`) | PARTIALLY IMPLEMENTED (Real chat with mock DB fallback) | AI Visibility / AEO / GEO | `/dashboard/aeo/playground` | Standalone Tool | **FREE:** 10 queries per day (Proposed limit).<br>**PAID:** Unlimited queries, full RAG retrieval node sources trace view. | Public landing page displaying interactive mock prompts and CTAs. | **HIGH** | Merge redundant `/dashboard/query` and `/dashboard/rag` routes. |
| **SRV-005** | **Content Studio** | `/dashboard/content` | PRODUCTION IMPLEMENTED | Content Intelligence | `/dashboard/content/studio` | Standalone Tool | **FREE:** Basic text editor, Persian terms check (Proposed limit).<br>**PAID:** Competitor URL outline scraping, automated outline creation. | Explains "AEO Copywriting workflows" to unauthenticated users. | **MEDIUM** | Firecrawl API key configurations. |
| **SRV-006** | **Competitive Analysis** | `/dashboard/competitive` (Duplicate: `/dashboard/competitors`) | PRODUCTION IMPLEMENTED | Competitive Intelligence | `/dashboard/competitors/radar` | Dashboard Widget & Standalone View | **FREE:** Compare 1 competitor on Radar (Proposed limit).<br>**PAID:** Compare up to 5 competitors, store historical JSONB metrics. | Static competitive comparison table on root pricing page. | **MEDIUM** | Unify duplicate `/dashboard/competitive` and `/dashboard/competitors` routes. |
| **SRV-007** | **Knowledge Graph Explorer** | `/dashboard/graph` | PARTIALLY IMPLEMENTED (Interactive radar canvas) | Knowledge & Entity Intelligence | `/dashboard/entities/graph` | Standalone Page | **FREE:** Read-only graph, max 20 entities (Proposed limit).<br>**PAID:** Full interactive graph, add/delete nodes, JSON-LD export. | Visual interactive marketing animation illustrating "Brand Graphing". | **MEDIUM** | Syncing GraphStore with active PostgreSQL schema tables. |
| **SRV-008** | **Technical SEO Optimization** | `/dashboard/optimization/technical` | PRODUCTION IMPLEMENTED | SEO Intelligence | `/dashboard/seo/technical` | Standalone Tool | **FREE:** Analyze robots.txt, sitemap syntax (Proposed limit).<br>**PAID:** Full structured data extractor, depth crawling errors. | Public sub-page outlining technical health diagnostic crawlers. | **HIGH** | Layout adjustment within the unified shell. |
| **SRV-009** | **Document Ingestion Portal** | `/dashboard/ingest` (Duplicate: `/dashboard/ingestion`) | PRODUCTION IMPLEMENTED | Content Intelligence | `/dashboard/content/ingestion` | Module inside Content Studio | **FREE:** Upload up to 3 files, max 1MB each (Proposed limit).<br>**PAID:** Unlimited ingestion, bulk drag-and-drop, full chunk tuner. | Integrated as a feature highlight within Content Studio solutions. | **LOW** | Consolidate duplicate `/dashboard/ingest` and `/dashboard/ingestion` routes. |
| **SRV-010** | **LLM Analytics Dashboard** | `/dashboard/analytics/llm` | PRODUCTION IMPLEMENTED | Analytics & Reporting | `/dashboard/analytics/llm-bias` | Dashboard Widget & Standalone View | **FREE:** Aggregate model response count chart (Proposed limit).<br>**PAID:** Bias matrices, multi-model sentiment trends, token calculator. | Listed in marketing tiers as "Conversational Bias Telemetry". | **LOW** | Underlying sentiment extraction services must be configured. |

---

## 4. FREE / PAID UX MODEL (THE PREMIUM GATEWAY)

### 4.1 progressive Disclosure and Non-Intrusive Gating
Rather than blocking workspace access with intrusive alert modals, Seorchable adopts a **progressive disclosure model** where paid features are elegantly integrated into the visual layout but marked as premium:

- **Glassmorphic Blur Overlay:** Premium charts (such as detailed multi-competitor comparison lines or multi-model bias matrices) are rendered using sample data obscured with a light, theme-aware CSS filter:
  ```css
  .premium-blur-overlay {
    backdrop-filter: blur(8px);
    background: rgba(var(--background-rgb), 0.35);
  }
  ```
- **Call-to-Action Card:** A card centered over the blurred visualization displaying a clear business-benefit description (e.g., *"Unlock real-time Google Gemini search tracking to monitor brand citation indexes daily."*) and a direct action button linking to `/dashboard/billing` (`ارتقا به پنل حرفه‌ای` / "Upgrade to Professional").
- **Visual Badges & Lock Icons:** Paid sidebar links and button states feature a subtle lock icon (Lucide `Lock` or `Sparkles` gradient icon) alongside the "Premium" label, preparing the user for the contextual upgrade flow.

### 4.2 Proposed SaaS Pricing Tier Alignments

*Note: All pricing, quotas, and limits listed below are **Proposed Entitlements** for planning the product surface and do not represent active codebase locks.*

1. **Free Tier (رایگان) — Proposed Entitlements:**
   - Single-site crawl, maximum 3 basic audits per month.
   - 10 test prompt simulator queries per day.
   - Technical SEO crawler limited to standard homepage meta tags and basic robots.txt parsing.
   - Read-only Knowledge Graph and single competitor radar comparison.
2. **Professional Tier (حرفه‌ای) — Proposed Entitlements:**
   - 100 deep crawls and detailed scorecard audits per month.
   - Unlimited prompt simulator queries and custom corpus loading.
   - Complete technical SEO crawler with full JSON-LD structured schema validation.
   - Interactive Knowledge Graph modeling and up to 5 concurrent competitor radar comparisons.
   - Full CSV/PDF report downloads.
3. **Enterprise Tier (سازمانی) — Proposed Entitlements:**
   - Unlimited high-volume site-wide crawls and priority scheduling.
   - Fully dedicated LLM Analytics dashboard, bias trackers, and sentiment extraction.
   - Bulk document ingestion with optimized chunk parsing.
   - Multi-user workspace administration with RBAC configurations.

---

## 5. PUBLIC-PAGE ↔ SECURE DASHBOARD RELATIONSHIP

The application maintains a clear boundary between the Public Marketing Layer (indexed by search engines) and the Authenticated Dashboard Layer (protected by session guards).

### 5.1 Route Localization Mappings
Seorchable operates on Next.js App Router localization patterns where all user-visible routes are prefixed with the locale parameter `/[locale]/` (e.g., `/fa/` or `/en/`). The layout dynamically assigns the reading layout (`dir="rtl"` for Persian, `dir="ltr"` for English) based on this parameter:

- **Public Marketing Transition:**
  Unauthenticated visits to `/about`, `/pricing`, or `/solutions` are handled natively at `src/app/[locale]/about/page.tsx`, `src/app/[locale]/pricing/page.tsx`, and `src/app/[locale]/solutions/page.tsx`. These pages present static feature explanations and direct users to register or log in.
- **Authentication Handshake:**
  The login (`/[locale]/login`) and registration (`/[locale]/register`) pages capture user inputs and set client-side credentials (`auth_session_user` in `localStorage`) while setting secure, httpOnly cookies via server actions (`loginAction` in `src/app/actions/auth.ts`) to maintain server-side tenant-context parsing.
- **Authenticated Guarding:**
  All workspace routes are nested under `/dashboard` (e.g., `/[locale]/dashboard/*`). The client-side `<ProtectedRoute>` interceptor reads the authentication status:
  - Unauthenticated requests are redirected back to the root landing page (`/[locale]/`).
  - Authenticated sessions are permitted access, with database requests wrapped in `TenantContextManager.runWithTenantContext` to guarantee PostgreSQL row-level security boundaries.
  - Authenticated users attempting to view the landing homepage are automatically redirected to `/[locale]/dashboard` to preserve workflow continuity.

---

## 6. MIGRATION PHASES (FUTURE TARGET ROADMAP)

This section details the proposed five-phase migration timeline to consolidate Seorchable's interface into the target unified workspace.

*Note: Phase 1 is currently underway. Phases 2 through 5 represent planned target states.*

### Phase 1: Planning and IA Blueprint (Current State)
- Establish canonical taxonomy, current-service inventory, and sitemaps.
- Draft technical UX plans with zero code modifications to ensure database and schema stability.

### Phase 2: Route Harmonization & Consolidation (Target / Planned)
- Physical convergence of redundant duplicate folders in `src/app/[locale]/dashboard/`.
- Merge `/dashboard/rag` and `/dashboard/query` under a single target folder `/dashboard/aeo/playground`.
- Merge `/dashboard/ingest` and `/dashboard/ingestion` under `/dashboard/content/ingestion`.
- Merge `/dashboard/competitive` and `/dashboard/competitors` under `/dashboard/competitors/radar`.
- Configure Next.js server-side redirects in `next.config.ts` to redirect old routes seamlessly to new targets.

### Phase 3: Shell and Navigation Consolidation (Target / Planned)
- Update the `AppSidebar` and `FloatingSidebar` menus to match the canonical 7-category taxonomy.
- Clean up any mixed marketing links within the authenticated drawer.
- Implement responsive drawer transitions and preserve contrast ratios in Light and Dark themes.

### Phase 4: Free/Paid UI Gates Integration (Target / Planned)
- Introduce theme-aware CSS blur filters to premium-tier workspace cards.
- Integrate "Upgrade to Professional" CTA panels linking to `/dashboard/billing`.
- Incorporate simple localized entitlement state variables inside client-side context hooks.

### Phase 5: Verification, Validation, and Documentation Sync (Target / Planned)
- Execute comprehensive Playwright end-to-end tests to verify RTL/LTR rendering, responsive layouts, and authentication guards.
- Sync helper document cards and help buttons with static metadata slugs stored in `src/lib/docsData.ts`.

---

## 7. EXPLICITLY OUT OF SCOPE

To secure the scope of subsequent implementation phases, the following items are **explicitly out of scope**:

1. **Active Stripe/Payment Gateways Integration:** No real credit-card transactions, webhook handlers, or actual merchant payment integrations will be implemented.
2. **Database Engine Refactoring:** The raw SQL driver model (`pg`) will not be replaced with Drizzle ORM, and the underlying tenant row-level security logic will not be altered.
3. **Session State Server migration:** The client-side `localStorage` authentication model will remain as-is for local development, backed by secure cookie synchronization during server actions.
4. **Scraping SDK Rewriting:** No modifications will be made to Firecrawl's extraction parameters or Cheerio-based metadata parser loops.
5. **Theme Design Overhaul:** Existing Tailwind parameters, custom glassmorphic gradient definitions, and brand variables will be fully preserved.
