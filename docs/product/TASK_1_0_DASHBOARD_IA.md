# TASK 1.0 — SEORCHABLE DASHBOARD INFORMATION ARCHITECTURE & SITEMAP

---

## 1. EXECUTIVE SUMMARY

### 1.1 Purpose & Scope
This document defines the canonical **Information Architecture (IA), Navigation Model, and Sitemap** for Seorchable. This is a **PLANNING and ARCHITECTURE blueprint only**. No source code, layout configuration, or navigation components are modified during this task. All implementation details described as "Current" or "Verified" are grounded in repository facts, while all "Canonical Target", "Proposed", or "Planned" details represent the intended future architecture.

### 1.2 Core Navigation Vision
The Seorchable navigation model unifies scattered components into a single, immersive workspace. The architecture distinguishes between public marketing routes (optimised for SEO indexation) and secure authenticated workspace routes (protected by session guards). It preserves complete bilingual localization support for Persian (RTL) and English (LTR) layouts, and establishes a seamless, helper-based context connection linking active dashboard tools directly to the static technical documentation portal.

---

## 2. CANONICAL DASHBOARD STRUCTURE

To ensure the workspace feels like a single unified product rather than a collection of independent utilities, we establish a **Standardized Dashboard Shell**. Every authenticated page must reside within this shell to maintain consistent layouts, headers, and menus.

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                               GLOBAL UPPER BRAND HEADER                          │
│  [Logo (RTL/LTR)]                     [Tenant/Workspace Selector]   [User Profile]│
├──────────────────────────────────────────────────────────────────────────────────┤
│ ┌──────────────────────┐ ┌─────────────────────────────────────────────────────┐ │
│ │  CANONICAL SIDEBAR   │ │                    ACTIVE WORKSPACE PANEL           │ │
│ │  (AppSidebar)        │ │                                                     │ │
│ │                      │ │  [Breadcrumbs]                                      │ │
│ │  • Overview          │ │                                                     │ │
│ │                      │ │  ┌───────────────────────────────────────────────┐  │ │
│ │  • SEO Intelligence  │ │  │                                               │  │ │
│ │  • AI Visibility    │ │  │             ACTIVE IN-DASHBOARD PAGE          │  │ │
│ │  • Content Tools     │ │  │                                               │  │ │
│ │  • Competitive       │ │  │                                               │  │ │
│ │  • Brand/Citation    │ │  └───────────────────────────────────────────────┘  │ │
│ │                      │ │                                                     │ │
│ │  • Docs Portal Link  │ │  [Documentation Help Widget]                        │ │
│ │  • Billing & Plan    │ │                                                     │ │
│ └──────────────────────┘ └─────────────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────────────────────────────────────┤
│               FOOTER / PERSISTENT FLOATING QUICK NAVIGATION BAR (FloatingSidebar)  │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### 2.1 Verified UI Layout Components
- **AppSidebar (Existing):** Left/Right responsive sliding navigation drawer, configured in `src/components/navigation/AppSidebar.tsx`. Dynamically renders bilingual labels (`labelFa` / `labelEn`) based on active locale and includes collapsible toggle switches.
- **FloatingSidebar (Existing):** Center bottom-anchored, glassmorphic (`backdrop-blur-2xl`) quick-access menu situated inside `components/navigation/FloatingSidebar.tsx`. Configured to render exclusively on workspace routes (`/dashboard`, `/settings`, `/profile`) and hides on the landing homepage.
- **ProtectedRoute (Existing):** Client-side route-guard component situated inside `src/components/ProtectedRoute.tsx`. Intercepts unauthenticated sessions and redirects them to the root landing path.
- **LiveAnalyticsGraph (Existing):** High-DPI canvas-rendered graph module situated under `components/live-analytics/`, utilising stable mounts, zero-render loops, and delta-time delta animations to display real-time telemetry.

---

## 3. CANONICAL NAVIGATION TREE (THE 7 PRIMARY WORKSPACE NODES)

This section details the proposed canonical navigation tree for the unified Seorchable dashboard. It restructures current sidebar configurations to match the **seven primary product categories**.

*Note: Paths labeled as "Current" exist in the repository today. Paths labeled as "Target / Planned" represent the future consolidated routes.*

- **0.0 Workspace Overview (پیشخوان)**
  - Path: `/dashboard` *(Verified Current)*
  - Icon: `LayoutDashboard`
  - Purpose: Unified central view presenting real-time KPI widget metrics for SEO, AI Visibility, and Brand Citations.
- **1.0 SEO Intelligence (بهینه‌سازی و سئوی تکنیکال)**
  - **1.1 Technical Optimizer (بهینه‌سازی فنی سئو)**
    - Path: `/dashboard/optimization/technical` *(Verified Current)*
    - Target Path: `/dashboard/seo/technical` *(Planned)*
    - Icon: `Settings2`
    - Purpose: Crawlability analyses, robots.txt permission checks, sitemap validations, and metadata checkers.
  - **1.2 Schema Generator (سازنده داده‌های ساختاریافته)**
    - Path: `/dashboard/seo/schema` *(Planned / Not Yet Implemented)*
    - Icon: `Code2`
    - Purpose: Interactive constructor for structured JSON-LD schemas.
- **2.0 AI Visibility Tools (پایش‌های هوش مصنوعی و GEO)**
  - **2.1 AEO Intelligence Audits (پایش‌های دیده‌شدن هوش مصنوعی)**
    - Path: `/dashboard/audits` *(Verified Current)*
    - Target Path: `/dashboard/aeo/audits` *(Planned)*
    - Icon: `ShieldAlert`
    - Purpose: Access listings of previous crawling scorecards and trigger new real-time audits.
  - **2.2 Prompt Playground Simulator (شبیه‌ساز موتورهای پاسخ)**
    - Path: `/dashboard/query` *(Verified Current)*
    - Legacy Duplicate: `/dashboard/rag` *(Verified Current)*
    - Target Path: `/dashboard/aeo/playground` *(Planned)*
    - Icon: `Bot`
    - Purpose: Interactive chat playground verifying brand reference attribution and AI response synthesis risks.
- **3.0 Content Tools (ابزارهای محتوا)**
  - **3.1 Content Studio (استودیو محتوا)**
    - Path: `/dashboard/content` *(Verified Current)*
    - Target Path: `/dashboard/content/studio` *(Planned)*
    - Icon: `FileEdit`
    - Purpose: Rich text editor tracking semantic keyword density and extracting structure suggestions.
  - **3.2 Document Ingestion (ورود و پردازش اسناد)**
    - Path: `/dashboard/ingest` *(Verified Current)*
    - Legacy Duplicate: `/dashboard/ingestion` *(Verified Current)*
    - Target Path: `/dashboard/content/ingestion` *(Planned)*
    - Icon: `UploadCloud`
    - Purpose: Chunks documents into vector formats and extracts localized sentiment ratings.
- **4.0 Competitive Tools (تحلیل رقابتی)**
  - **4.1 Competitor Radar (رادار مقایسه رقبا)**
    - Path: `/dashboard/competitors` *(Verified Current)*
    - Legacy Duplicate: `/dashboard/competitive` *(Verified Current)*
    - Target Path: `/dashboard/competitors/radar` *(Planned)*
    - Icon: `Compass`
    - Purpose: Radar charts overlaying brand performance against competitor matrices backed by JSONB histories.
- **5.0 Brand & Citation Tools (پایش برند و مراجع استناد)**
  - **5.1 Citation Explorer (جستجوگر مراجع استناد)**
    - Path: `/dashboard/brand-monitoring` *(Verified Current)*
    - Target Path: `/dashboard/brand/citations` *(Planned)*
    - Icon: `Globe`
    - Purpose: Monitoring real-time brand mention streams, citations, and conversation sentiment ratios.
- **6.0 Knowledge & Entity Tools (مدیریت گراف دانش)**
  - **6.1 Knowledge Graph Explorer (کاوشگر گراف معنایی)**
    - Path: `/dashboard/graph` *(Verified Current)*
    - Target Path: `/dashboard/entities/graph` *(Planned)*
    - Icon: `Network`
    - Purpose: Topological representation of brand entities and semantic database relationships.
- **7.0 Analytics & Reporting (گزارش‌ها و تحلیل‌ها)**
  - **7.1 LLM Bias & Telemetry (تحلیل سوگیری مدل‌های زبانی)**
    - Path: `/dashboard/analytics/llm` *(Verified Current)*
    - Target Path: `/dashboard/analytics/llm-bias` *(Planned)*
    - Icon: `BarChart3`
    - Purpose: Analysis dashboards tracking conversational biases, token allocations, and sentiment scores.
- **8.0 Settings & Account (تنظیمات پنل)**
  - **8.1 Workspace Profile (تنظیمات فضای کاری)**
    - Path: `/dashboard/settings` *(Verified Current)*
    - Icon: `Sliders`
    - Purpose: Manage team members, workspace profiles, and API credentials.
  - **8.2 Billing Hub (مدیریت صورت‌حساب)**
    - Path: `/dashboard/billing` *(Verified Current)*
    - Icon: `Receipt`
    - Purpose: Review quotas, mock pricing plans, and contextual upgrades.

---

## 4. CANONICAL SITEMAP

To support search-engine marketing indexation while protecting workspace security, the platform structures routes under three main conceptual scopes. All routes map to physical folder patterns structured under Next.js `src/app/[locale]/` locale parameters.

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                                   SEORCHABLE SITEMAP                             │
├──────────────────────────┬────────────────────────────┬──────────────────────────┤
│   PUBLIC (Unauth)        │  AUTHENTICATED (Workspace) │   DOCUMENTATION (Hybrid) │
├──────────────────────────┼────────────────────────────┼──────────────────────────┤
│ • /[locale]/             │ • /[locale]/dashboard      │ • /[locale]/docs         │
│ • /[locale]/solutions    │ • /[locale]/dashboard/seo/ │ • /[locale]/docs/[slug]  │
│ • /[locale]/pricing      │ • /[locale]/dashboard/aeo/ │                          │
│ • /[locale]/about        │ • /[locale]/dashboard/con/ │                          │
│ • /[locale]/contact      │ • /[locale]/dashboard/comp/│                          │
│ • /[locale]/legal        │ • /[locale]/dashboard/bra/ │                          │
│ • /[locale]/login        │ • /[locale]/dashboard/ent/ │                          │
│ • /[locale]/register     │ • /[locale]/dashboard/ana/ │                          │
│                          │ • /[locale]/dashboard/sett │                          │
│                          │ • /[locale]/dashboard/bill │                          │
└──────────────────────────┴────────────────────────────┴──────────────────────────┘
```

### 4.1 Localized Public Marketing Routes (Unauthenticated)
- `/[locale]/` (Home): Landing homepage presenting interactive CSS mock dashboard panels and RTL Farsi comparison matrices.
- `/[locale]/solutions`: Displays enterprise, finance, and agency service segmentations.
- `/[locale]/pricing`: Highlights Free, Professional, and Enterprise cards linking to registration.
- `/[locale]/about`: Outlines company vision, team structures, and cooperative horizons.
- `/[locale]/contact`: Forms for customer support and enterprise queries.
- `/[locale]/login`: Input gateway enabling mock client-session writing.
- `/[locale]/register`: Registration workflow establishing user profiles.

### 4.2 Localized Authenticated Workspace Routes (Protected)
- `/[locale]/dashboard`: Central analytics overview.
- `/[locale]/dashboard/seo/technical`: Technical indexability audits *(Planned route consolidation target)*.
- `/[locale]/dashboard/seo/schema`: Visual schema generator *(Planned / Not Yet Implemented)*.
- `/[locale]/dashboard/aeo/audits`: Previous scorecards listing *(Planned target)*.
- `/[locale]/dashboard/aeo/audits/[id]`: Interactive detail score report *(Planned target)*.
- `/[locale]/dashboard/aeo/playground`: AI prompt testing environment *(Planned target)*.
- `/[locale]/dashboard/content/studio`: Editorial writing environment *(Planned target)*.
- `/[locale]/dashboard/content/ingestion`: Document chunk vector uploader *(Planned target)*.
- `/[locale]/dashboard/competitors/radar`: Overlay competitor radar charts *(Planned target)*.
- `/[locale]/dashboard/brand/citations`: Mentions stream and sentiment tracking *(Planned target)*.
- `/[locale]/dashboard/entities/graph`: Node-edge graph representations *(Planned target)*.
- `/[locale]/dashboard/analytics/llm-bias`: Bias telemetry dashboard *(Planned target)*.
- `/[locale]/dashboard/settings`: Workspace and tenant profile parameters *(Verified Current)*.
- `/[locale]/dashboard/billing`: Subscription plans and contextual upgrade CTAs *(Verified Current)*.

### 4.3 Technical Documentation Portal (Hybrid Access)
*The existing static documentation portal is fully preserved. It reads data from the single static file `src/lib/docsData.ts` via the `DOCS_TOPICS` export array. This eliminates client-side browser bundling issues with `fs` or `path` and provides rich Markdown rendering across both public and authenticated layouts.*
- `/[locale]/docs`: Technical documentation index.
- `/[locale]/docs/[topic-slug]`: Individual technical documentation page.

---

## 5. ROUTE CONSOLIDATION RECOMMENDATIONS

The repository audit revealed three highly redundant routing paths that load duplicate page components. To streamline the information architecture and prevent navigation confusion, we recommend immediately standardizing on a single canonical destination for each, backed by Next.js redirects:

1. **The RAG / Prompt Query Duplicate:**
   - **Current State:** `/dashboard/rag` and `/dashboard/query` both load the exact same search page component.
   - **Target / Planned Unification:** Unify under `/dashboard/aeo/playground`. Configure standard redirects mapping the legacy paths `/dashboard/rag` and `/dashboard/query` to the new canonical location.
2. **The Ingest / Ingestion Duplicate:**
   - **Current State:** `/dashboard/ingest` and `/dashboard/ingestion` are completely redundant paths.
   - **Target / Planned Unification:** Unify under `/dashboard/content/ingestion`. Configure standard redirects mapping `/dashboard/ingest` and `/dashboard/ingestion` to the new location.
3. **The Competitive / Competitors Duplicate:**
   - **Current State:** `/dashboard/competitive` and `/dashboard/competitors` both load the competitor comparison charts.
   - **Target / Planned Unification:** Unify under `/dashboard/competitors/radar`. Configure standard redirects mapping `/dashboard/competitive` and `/dashboard/competitors` to the new canonical path.

---

## 6. SYSTEM-LEVEL UX & IA DESIGN PRINCIPLES

Every UI component added to the dashboard in subsequent phases must adhere to the following core UX/UI principles:

### 6.1 Progressive Disclosure
Present high-level, aggregate summaries (such as the main AI visibility metric or standard sitemap statuses) first. Provide deep-dive telemetries, advanced model comparisons, and vector chunk details only when a user intentionally expands cards or details.

### 6.2 Contextual Documentation Help Links
To reduce user confusion, every primary dashboard view must incorporate a clean help widget (a small Lucide `HelpCircle` icon in the breadcrumb header or card border) linking directly to its associated static technical documentation page.

#### Verified Documentation Mappings:
- **Technical Optimizer** (`/dashboard/optimization/technical`)
  → **Documentation Match:** [VERIFIED] Slug `persistence-model` (Enterprise Persistence & Data Modeling).
- **AEO Intelligence Audits** (`/dashboard/audits`)
  → **Documentation Match:** [VERIFIED] Slug `architecture` (AI Core Architecture Specification) or `data-flow` (AI Feature Data Flow & Pipelines).
- **Content Studio** (`/dashboard/content`)
  → **Documentation Match:** [VERIFIED] Slug `application-layer` (Application Layer & Web Frameworks).
- **Competitor Radar** (`/dashboard/competitors` / `/dashboard/competitive`)
  → **Documentation Match:** [VERIFIED] Slug `domain-model` (AI Domain Entities & Value Objects).
- **Document Ingestion Portal** (`/dashboard/ingest` / `/dashboard/ingestion`)
  → **Documentation Match:** [VERIFIED] Slug `event-pipeline` (Event-Driven Asynchronous Pipeline).
- **LLM Analytics Dashboard** (`/dashboard/analytics/llm`)
  → **Documentation Match:** [VERIFIED] Slug `ai-pipeline-architecture` (Large Language Model Integration).
- **Knowledge Graph Explorer** (`/dashboard/graph`)
  → **Documentation Match:** [VERIFIED] Slug `knowledge-graph-design` (Knowledge Graph Design Spec).

---

## 7. EXPLICITLY OUT OF SCOPE

To secure the scope of subsequent implementation phases, the following items are **explicitly out of scope**:

1. **Rebuilding the Documentation Portal:** Static metadata elements in `src/lib/docsData.ts` will not be migrated to filesystem-based markdown.
2. **Refactoring API Handlers:** Active API routes under `/api/v1/*` will remain untouched. Standard redirect mapping is handled at the routing layer.
3. **Rewriting Database Schemas:** Raw SQL commands via `pg` will not be altered, and database tables will not be migrated to an ORM model.
4. **Altering Visual Graph Engines:** Canvas-based rendering loops and custom animations within the live telemetry modules will be fully preserved.
