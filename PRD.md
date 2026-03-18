# PRD.md — AI Money Mentor
## Product Requirements Document (MVP)

> **For Claude:** This is the single source of truth for the entire build. Read this alongside `CLAUDE_INSTRUCTIONS.md` and `DELIVERABLES.md` at the start of every session. Build features in the order defined in `DELIVERABLES.md`.

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Target Users](#2-target-users)
3. [Business Model](#3-business-model)
4. [Regulatory Constraints](#4-regulatory-constraints-critical)
5. [Core Features](#5-core-features)
   - 5.1 [Financial Health Score](#51-feature-1-financial-health-score)
   - 5.2 [Personalised Weekly Lessons](#52-feature-2-personalised-weekly-lessons)
   - 5.3 [Interactive Calculators](#53-feature-3-interactive-calculators)
6. [Technical Architecture](#6-technical-architecture)
7. [Database Schema](#7-database-schema)
8. [API Route Specifications](#8-api-route-specifications)
9. [AI Prompt Structure](#9-ai-prompt-structure)
10. [Stripe Integration](#10-stripe-integration)
11. [Pages & Routes](#11-pages--routes)
12. [Design Guidelines](#12-design-guidelines)
13. [Security Requirements](#13-security-requirements)
14. [GDPR Requirements](#14-gdpr-requirements)
15. [Success Metrics](#15-success-metrics)
16. [Out of Scope for MVP](#16-out-of-scope-for-mvp)

---

## 1. Product Overview

| Field | Value |
|---|---|
| **Product Name** | AI Money Mentor |
| **Tagline** | "Duolingo for Your Finances" |
| **One-liner** | A web app that delivers personalised weekly financial education lessons to UK consumers, powered by AI, helping them understand and improve their money management — without giving regulated financial advice. |
| **Built by** | Solo non-technical founder using Claude + VSCode |

### Stack Constraints

Must be buildable with:
- **Frontend:** Next.js 14+ (App Router) + React + Tailwind CSS
- **Hosting:** Vercel
- **Database/Auth:** Supabase (PostgreSQL + Supabase Auth)
- **Payments:** Stripe Checkout (hosted)
- **AI:** Anthropic Claude API (`claude-haiku-4-5` model)
- **Email:** Resend (weekly lesson notifications)

---

## 2. Target Users

### Primary Audience
- UK adults aged 18–35
- People who feel anxious or uncertain about money
- Graduates, young professionals, career starters
- People who have never budgeted, don't understand their pension, or feel behind financially

### NOT the Target User
- Experienced investors
- High-net-worth individuals
- People seeking active financial advice

### Market Evidence
- 79% of UK young adults have never created a budget
- Only 9% of 18–24 year olds passed a basic financial literacy quiz in 2025
- 51% of 25–34 year olds are struggling to manage money
- A financial coach costs £100–300/hour — these users cannot afford that

---

## 3. Business Model

| Tier | Price | Features |
|---|---|---|
| **Free** | £0 | Financial Health Score + 1 lesson/week + basic calculators |
| **Pro Monthly** | £4.99/month | Unlimited lessons + full personalised curriculum + all calculators + progress tracking + advanced score breakdown |
| **Pro Annual** | £39.99/year | Same as Pro Monthly — 33% discount (~£3.33/month) |

### Payment Processing
- **Platform:** Stripe
- **UK card fee:** 1.5% + 20p per transaction
- **Stripe mode:** Test mode during development; live mode at launch

---

## 4. Regulatory Constraints (CRITICAL)

This product must **NOT** require FCA (Financial Conduct Authority) authorisation. Violating these rules is a legal risk.

### What Claude Must NEVER Do
- Recommend specific financial products (e.g., "open this ISA with Monzo")
- Provide personalised financial advice
- Connect to user bank accounts (no Open Banking)
- Suggest users take any specific financial action

### What Claude Must ALWAYS Do
- Frame all content as "financial education" not "financial advice"
- Show scenarios and calculations; let users draw their own conclusions
- Include the exact disclaimer on every lesson and calculator output:

> **"This is educational content, not financial advice. For decisions about your specific situation, consult a qualified financial adviser."**

### Data Handling
- All financial data is manually entered by the user (no bank feeds)
- Financial data is processed by Anthropic's Claude API (document this in privacy policy)
- Anthropic's commercial API does not use customer data for model training

---

## 5. Core Features

### 5.1 Feature 1: Financial Health Score

**Purpose:** Viral, shareable entry point. The top-of-funnel acquisition engine. Users can complete this without creating an account — account creation is prompted after they see their score.

#### 5.1.1 User Flow

```
Homepage → "Get Your Free Score" CTA
  → Multi-step onboarding questionnaire (8–12 questions)
  → [Server-side] Calculate score + generate AI breakdown
  → Score results page (shareable)
  → CTA: "Start your free lessons" → Sign up / Log in
```

#### 5.1.2 Questionnaire Fields

The questionnaire is a multi-step form. All fields are required unless marked optional.

| Step | Field | Type | Validation |
|---|---|---|---|
| 1 | Annual gross salary (before tax) | Number (integer, GBP) | Required, > 0 |
| 2 | Monthly rent or mortgage payment | Number (integer, GBP) | Required, ≥ 0 |
| 3 | Student loan plan | Select: None / Plan 1 / Plan 2 / Plan 4 / Plan 5 / Postgrad | Required |
| 3 | Student loan balance (if applicable) | Number (integer, GBP) | Required if plan selected, ≥ 0 |
| 4 | Credit card debt | Number (integer, GBP) | Required, ≥ 0 |
| 4 | Other debt (personal loans, etc.) | Number (integer, GBP) | Required, ≥ 0 |
| 5 | Monthly savings amount | Number (integer, GBP) | Required, ≥ 0 |
| 6 | Emergency fund? | Yes / No | Required |
| 6 | If yes: how many months of expenses? | Number (decimal) | Required if yes |
| 7 | Contribute to pension beyond auto-enrolment? | Yes / No | Required |
| 7 | Employee pension contribution % | Number (decimal) | Required if yes |
| 7 | Employer pension contribution % | Number (decimal) | Required if yes |
| 8 | Confidence managing money | Scale 1–5 | Required |
| 9 | Top financial goals (multi-select, choose 1–3) | Checkboxes | Required, 1–3 selections |

**Goal options for multi-select:**
- Build emergency fund
- Pay off debt
- Buy a home
- Save for retirement
- Understand tax better
- Invest for the first time
- Other

#### 5.1.3 Score Calculation Logic

Score is calculated **server-side** in `/api/onboarding`. The score is 0–100, split across 5 categories (0–20 each).

**Category 1: Spending & Budgeting (0–20)**

Use UK take-home pay calculation to determine disposable income:
- Calculate take-home pay from gross salary (use `tax-calculations.ts`)
- Rent-to-income ratio:
  - Rent ≤ 30% of take-home → 20 points
  - Rent 30–40% → 15 points
  - Rent 40–50% → 10 points
  - Rent > 50% → 5 points
- Adjust down 3 points if user selected "not confident" (1–2 on scale)

**Category 2: Debt Management (0–20)**

- No debt → 20 points
- Only student loan debt → 17 points (normalised; student loans are low-risk)
- Credit card debt:
  - £0 → no deduction
  - £1–£1,000 → −3 points
  - £1,001–£5,000 → −7 points
  - > £5,000 → −12 points
- Other debt:
  - £0 → no deduction
  - £1–£2,000 → −2 points
  - > £2,000 → −5 points
- Minimum score for this category: 0

**Category 3: Savings & Emergency Fund (0–20)**

- Monthly savings rate (savings ÷ take-home pay):
  - ≥ 20% → 10 points
  - 10–19% → 7 points
  - 5–9% → 4 points
  - < 5% → 1 point
  - £0 savings → 0 points
- Emergency fund months:
  - ≥ 6 months → 10 points
  - 3–5 months → 7 points
  - 1–2 months → 4 points
  - < 1 month → 1 point
  - No fund → 0 points

**Category 4: Retirement Readiness (0–20)**

- Contributes beyond auto-enrolment → 20 points
- Auto-enrolment only (3% employee, 3% employer minimum) → 12 points
- No pension at all → 5 points
- Bonus: employer matches > 5% → +3 points (cap at 20)

**Category 5: Financial Knowledge (0–20)**

- Confidence self-rating: multiply by 4 (1→4, 2→8, 3→12, 4→16, 5→20)

#### 5.1.4 AI-Generated Score Breakdown

After calculating the numeric score, make a Claude API call to generate personalised explanations. The Claude response augments the score with human-readable context using the user's actual numbers.

**Prompt to Claude for score breakdown:**

```
System: "You are a UK financial educator. Given a user's financial profile and their score breakdown, write short, specific, personalised explanations for each category. Use their actual numbers. Be encouraging but honest. Never recommend specific products. Always use GBP and UK terminology. Return valid JSON only."

User: "Generate score breakdown explanations for this user:

Scores:
- Spending & Budgeting: {score}/20
- Debt Management: {score}/20
- Savings & Emergency Fund: {score}/20
- Retirement Readiness: {score}/20
- Financial Knowledge: {score}/20
- Total: {total}/100

Financial profile:
- Gross salary: £{salary}
- Take-home pay (estimated): £{takeHome}/month
- Monthly rent: £{rent} ({rentPercent}% of take-home)
- Credit card debt: £{ccDebt}
- Other debt: £{otherDebt}
- Student loan: {plan}
- Monthly savings: £{savings} ({savingsPercent}% of take-home)
- Emergency fund: {months} months
- Pension: {employeePercent}% employee + {employerPercent}% employer

Return JSON:
{
  "overall_message": "2-sentence personalised summary using their numbers",
  "categories": [
    {
      "name": "Spending & Budgeting",
      "score": number,
      "max": 20,
      "explanation": "1-2 sentences using their actual rent and income numbers",
      "suggested_action": "One specific educational action they can take"
    }
  ]
}
"
```

#### 5.1.5 Score Results Page

The results page must show:
- Large, prominent score display: `{score}/100` with a colour ring (red < 40, amber 40–69, green ≥ 70)
- Score label: e.g., "Getting Started", "Making Progress", "On Track", "Strong Foundation"
- 5 category breakdown cards, each showing:
  - Category name
  - Category score (`{n}/20`) with mini progress bar
  - Personalised explanation (from Claude)
  - Suggested action
- Share button: generates share text — `"My Financial Health Score is {score}/100 — what's yours? Find out at [URL]"`
- CTA: **"Want a personalised plan to improve your score? Start your free lessons →"**

#### 5.1.6 Acceptance Criteria

- [ ] Questionnaire has form validation — cannot proceed without required fields
- [ ] Score calculates correctly for edge cases: £0 savings, high debt, no pension
- [ ] AI breakdown uses the user's actual numbers (not generic text)
- [ ] Score is saved to `financial_profiles.health_score` and `health_score_breakdown` in Supabase
- [ ] Share button copies/triggers native share with score text
- [ ] Results page loads in < 5 seconds (including AI call)
- [ ] If Claude API call fails, fallback to template-based explanations (no blank page)

---

### 5.2 Feature 2: Personalised Weekly Lessons

**Purpose:** The retention engine. Brings users back every week.

#### 5.2.1 Lesson Structure

Every lesson consists of:
1. **Title** — e.g., "Where does your money actually go?"
2. **Introduction** — 2–3 paragraphs using the user's numbers. Friendly, jargon-free UK English.
3. **Content sections** — 2–4 sections with headings, body text, and embedded calculator values
4. **Key takeaway** — Single sentence the user should remember
5. **Quiz** — 2–3 multiple choice questions with explanations
6. **Disclaimer** — Required on every lesson

**Estimated time to complete:** 5–7 minutes

**Tone:** "A smart friend explaining money over coffee" — NOT a textbook. NOT a financial adviser.

**Language rules:**
- UK English spelling throughout (e.g., "colour", "organisation", "personalised")
- UK terminology: PAYE, NI, ISA, LISA, SIPP, pension auto-enrolment, P60, P45
- UK student loan plan types (Plan 1, 2, 4, 5, Postgrad)
- UK tax bands and allowances (2025/26 tax year)
- Currency: GBP (£) only

#### 5.2.2 12-Week Curriculum

| Week | Title | Core Calculator |
|---|---|---|
| 1 | "Where does your money actually go?" | Take-Home Pay Calculator |
| 2 | "The 50/30/20 rule with YOUR numbers" | Budget Builder |
| 3 | "Debt isn't all bad — here's the difference" | Debt Payoff Calculator |
| 4 | "The emergency fund: your financial safety net" | Emergency Fund Calculator |
| 5 | "Your pension is free money (seriously)" | Pension Projection |
| 6 | "Student loans: what you actually owe" | Take-Home Pay (with repayment) |
| 7 | "Savings accounts and ISAs demystified" | Budget Builder (savings focus) |
| 8 | "How tax actually works in the UK" | Take-Home Pay Calculator |
| 9 | "Credit scores: what matters and what doesn't" | (No calculator — explanatory) |
| 10 | "Should you rent or buy?" | Rent vs Buy Comparison |
| 11 | "Investing 101: what the jargon means" | (No calculator — explanatory) |
| 12 | "Your financial plan for the next 12 months" | All calculators summary |

#### 5.2.3 Lesson Generation Strategy

**When to generate lessons:**
- Generate **Week 1** immediately when the user completes onboarding
- Generate remaining weeks lazily: generate Week N when the user completes Week N−1
- Alternatively (preferred for cost): pre-generate all 12 lessons using the Anthropic Batch API when onboarding completes (50% cost discount)
- Store generated lessons in `lessons` table in Supabase
- Re-generate a lesson only if the user updates their financial profile

**Generation method:**
- Server-side only (`/api/lessons` API route or server action)
- Use `claude-haiku-4-5` model
- `max_tokens: 2000`
- `temperature: 0.7`
- Parse JSON response with error handling; if parsing fails, retry once, then return a structured error

#### 5.2.4 Lesson Generation Prompt

See [Section 9: AI Prompt Structure](#9-ai-prompt-structure) for the full prompt template.

#### 5.2.5 Free vs Pro Gating

| Behaviour | Free User | Pro User |
|---|---|---|
| Lessons available | 1 per week (Week 1 unlocked immediately) | All 12 unlocked immediately |
| Accessing locked lessons | Show upgrade prompt modal | N/A |
| Lesson generation | Week 1 only at onboarding | All 12 at onboarding |
| Quiz and streak | Available | Available |

**Free user lesson unlock logic:**
- Week 1 is always available
- Week N unlocks 7 days after Week N−1 was completed
- If user hasn't completed Week N−1, Week N is locked regardless of time

#### 5.2.6 Quiz Component

Each quiz has 2–3 multiple choice questions. After submitting:
- Show which answers were correct/incorrect
- Show explanation for each question
- Calculate score (e.g., 2/3 correct)
- Only mark lesson as `completed = true` after quiz is submitted (even if score is 0)
- Save `score` and `completed_at` to `lessons` table

#### 5.2.7 Streak Tracking

- A streak increments when the user completes a lesson
- Streak is measured in weeks (not days)
- If 7+ days pass since `last_lesson_completed_at` without a completion, streak resets to 0
- Display: current streak on dashboard (e.g., "🔥 3 week streak")
- Show longest streak ever in settings/profile

#### 5.2.8 Acceptance Criteria

- [ ] Week 1 lesson generates successfully at onboarding completion
- [ ] Lesson content includes user's actual numbers (salary, rent, debts)
- [ ] Quiz submits and updates `completed = true`, `score`, `completed_at`
- [ ] Streak increments correctly after lesson completion
- [ ] Streak resets if 7+ days pass without completion
- [ ] Free users see upgrade prompt when trying to access Week 2+ before 7 days
- [ ] Pro users can access all lessons immediately
- [ ] Disclaimer is visible on every lesson page
- [ ] If lesson generation fails, show a "Lesson being prepared — check back shortly" state, not an error page

---

### 5.3 Feature 3: Interactive Calculators

**Purpose:** Make lessons tangible. Users see their own numbers, not hypothetical examples. All calculator outputs update in real-time using React state (no page reloads).

#### 5.3.1 Calculator 1: Take-Home Pay Calculator

**Access:** Free

**Inputs:**
- Gross annual salary (£)
- Student loan plan (None / Plan 1 / Plan 2 / Plan 4 / Plan 5 / Postgrad)
- Pension contribution % (employee)

**Outputs (all in £/month and £/year):**
- Income Tax (PAYE) — using 2025/26 tax bands
- National Insurance (NI) — using 2025/26 NI thresholds
- Student loan repayment (if applicable)
- Pension contribution (employee deduction)
- **Take-home pay (net)**

**UK Tax Bands 2025/26 (implement in `tax-calculations.ts`):**

```typescript
// Income Tax
const PERSONAL_ALLOWANCE = 12570;
const BASIC_RATE_THRESHOLD = 50270;  // Taxable income up to this → 20%
const HIGHER_RATE_THRESHOLD = 125140; // Taxable income up to this → 40%
// Above £125,140 → 45% additional rate
// Personal allowance tapers: reduced by £1 for every £2 above £100,000

// National Insurance (Employee, Class 1, 2025/26)
const NI_LOWER_THRESHOLD = 12570;    // Primary threshold (annual)
const NI_UPPER_THRESHOLD = 50270;    // Upper earnings limit (annual)
// Between thresholds: 8%
// Above upper threshold: 2%

// Student Loan Repayment Thresholds (annual, 2025/26)
const STUDENT_LOAN_THRESHOLDS = {
  plan1: 24990,   // 9% above threshold
  plan2: 27295,   // 9% above threshold
  plan4: 31395,   // 9% above threshold (Scotland)
  plan5: 25000,   // 9% above threshold
  postgrad: 21000, // 6% above threshold
};
```

**Source label on UI:** `"Based on HMRC 2025/26 tax bands"`

#### 5.3.2 Calculator 2: Budget Builder (50/30/20)

**Access:** Free

**Inputs:** Pre-populated from user's take-home pay (from profile). User can adjust.
- Monthly take-home pay (£) — auto-filled, editable
- Monthly rent/mortgage (£) — auto-filled from profile, editable

**Outputs:**
- **Needs (50%):** target £ / month → "Your rent (£{rent}) is {X}% of this"
- **Wants (30%):** target £ / month
- **Savings & Debt Repayment (20%):** target £ / month → "At this rate, you'd save £{annual} per year"
- Visual: horizontal bar chart showing current allocation vs target

#### 5.3.3 Calculator 3: Emergency Fund Calculator

**Access:** Free

**Inputs:**
- Monthly essential expenses (£) — default to rent + 40% of remaining income
- Target months of expenses (3 or 6, toggle)
- Current emergency fund amount (£) — from profile
- Monthly amount you can save (£) — from profile

**Outputs:**
- **Target fund:** £{target} ({months} months of expenses)
- **Current shortfall:** £{shortfall}
- **Time to reach target:** {N} months at current savings rate
- **Progress bar:** showing current vs target

#### 5.3.4 Calculator 4: Debt Payoff Calculator

**Access:** Pro (basic version free with 1 debt entry; full multi-debt version is Pro)

**Inputs:**
- List of debts: for each → name, balance (£), interest rate (%), minimum payment (£)
- Extra monthly payment (£)
- Method toggle: Avalanche (highest interest first) vs Snowball (lowest balance first)

**Outputs (per method):**
- Months to debt-free
- Total interest paid
- Month-by-month payoff schedule (collapsible table)
- **Comparison:** how much interest saved by choosing avalanche over snowball

**Algorithm:**
1. For each month, apply minimum payments to all debts
2. Apply extra payment to the priority debt (avalanche = highest rate; snowball = lowest balance)
3. When a debt reaches £0, roll its minimum payment into the extra payment pool
4. Repeat until all balances = 0

#### 5.3.5 Calculator 5: Pension Projection

**Access:** Pro

**Inputs:**
- Current age (years) — from profile (ask during onboarding if not captured)
- Target retirement age (default: 67, editable)
- Current pension pot value (£) (optional, default 0)
- Gross annual salary (£) — from profile
- Employee contribution % — from profile
- Employer contribution % — from profile

**Outputs (3 scenarios: 4%, 6%, 8% annual growth):**
- Projected pot at retirement (£)
- Estimated annual income from pension (using 4% drawdown rule)
- Estimated monthly income from pension (£)
- Note: "State pension adds approximately £11,500/year (2025/26 full new State Pension)"

**Source labels:** `"Projections use compound interest. Past performance does not indicate future returns. This is educational, not financial advice."`

#### 5.3.6 Calculator 6: Rent vs Buy Comparison

**Access:** Pro

**Inputs:**
- Monthly rent (£) — from profile
- Property price (£)
- Deposit available (£) — default 10% of property price
- Mortgage term (years) — default 25
- Interest rate (%) — default 4.5% (representative 2025 rate)
- Annual property price growth assumption (%) — default 3%

**Outputs:**
- Monthly mortgage payment (£) — using standard annuity formula
- Stamp Duty Land Tax (SDLT) — calculate using 2025/26 SDLT thresholds
- Upfront costs: deposit + SDLT + ~£2,000 legal/survey fees
- 5-year comparison table: total cost of renting vs buying over 5 years
- Break-even point: years until buying becomes cheaper than renting

**SDLT thresholds (England, 2025/26, residential):**
```typescript
// First-time buyer SDLT (up to £625,000 property)
const SDLT_FIRST_TIME_BUYER = [
  { threshold: 425000, rate: 0 },    // 0% up to £425,000
  { threshold: 625000, rate: 0.05 }, // 5% on £425,001–£625,000
  // Above £625,000: standard rates apply
];

// Standard SDLT rates
const SDLT_STANDARD = [
  { threshold: 250000, rate: 0 },    // 0% up to £250,000
  { threshold: 925000, rate: 0.05 }, // 5% on £250,001–£925,000
  { threshold: 1500000, rate: 0.10 },// 10% on £925,001–£1,500,000
  { above: true, rate: 0.12 },       // 12% above £1,500,000
];
```

**Source label:** `"Based on HMRC SDLT rates 2025/26. Property scenarios are illustrative only."`

#### 5.3.7 Calculator Acceptance Criteria

- [ ] All calculations produce correct results (write unit tests for each calculator function in `tax-calculations.ts`)
- [ ] Inputs update outputs in real-time (no submit button needed)
- [ ] Take-home pay calculator matches HMRC PAYE calculator within £1/month for common salary values (test at £20k, £30k, £45k, £60k, £100k)
- [ ] Pro-gated calculators show an upgrade prompt to free users (not an error)
- [ ] All calculators display source attribution
- [ ] Disclaimer is visible on all calculator outputs
- [ ] Calculators work correctly on mobile (inputs not obscured by keyboard)

---

## 6. Technical Architecture

### 6.1 Stack Summary

| Layer | Technology | Notes |
|---|---|---|
| Frontend | Next.js 14+ (App Router) | Server Components by default; `"use client"` only for interactive components |
| Styling | Tailwind CSS | Mobile-first; no custom CSS unless absolutely needed |
| Backend | Next.js API Routes (Vercel serverless) | All API calls server-side only |
| Database | Supabase (PostgreSQL) | Row Level Security enabled on all tables |
| Auth | Supabase Auth | Email/password + Google OAuth |
| Payments | Stripe Checkout (hosted) | NOT embedded forms; hosted checkout only |
| AI | Anthropic Claude API (`claude-haiku-4-5`) | Server-side only; never call from client |
| Hosting | Vercel | Free tier initially |
| Email | Resend | Free tier: 3,000 emails/month |

### 6.2 Folder Structure

```
/ai-money-mentor
├── CLAUDE_INSTRUCTIONS.md
├── PRD.md
├── DELIVERABLES.md
├── CHANGELOG.md
├── .env.local                  # NEVER commit
├── .env.example                # Safe to commit; lists required keys with empty values
├── .gitignore
├── package.json
├── next.config.js
├── tailwind.config.js
├── /src
│   ├── /app
│   │   ├── page.tsx            # Homepage
│   │   ├── layout.tsx          # Root layout with nav
│   │   ├── /score
│   │   │   ├── page.tsx        # Onboarding questionnaire
│   │   │   └── /results
│   │   │       └── page.tsx    # Score results (shareable)
│   │   ├── /dashboard
│   │   │   └── page.tsx
│   │   ├── /lessons
│   │   │   └── /[week]
│   │   │       └── page.tsx    # Individual lesson
│   │   ├── /calculators
│   │   │   └── page.tsx
│   │   ├── /pricing
│   │   │   └── page.tsx
│   │   ├── /settings
│   │   │   └── page.tsx
│   │   ├── /privacy
│   │   │   └── page.tsx
│   │   ├── /terms
│   │   │   └── page.tsx
│   │   └── /api
│   │       ├── /auth
│   │       │   └── /callback   # Supabase OAuth callback
│   │       ├── /onboarding
│   │       │   └── route.ts    # POST: save profile + generate score
│   │       ├── /score
│   │       │   ├── route.ts    # GET: retrieve score
│   │       │   └── /regenerate
│   │       │       └── route.ts # POST: regenerate score
│   │       ├── /lessons
│   │       │   ├── route.ts    # GET: list lessons
│   │       │   └── /[weekNumber]
│   │       │       ├── route.ts      # GET: get lesson content
│   │       │       └── /complete
│   │       │           └── route.ts  # POST: mark complete
│   │       ├── /stripe
│   │       │   ├── /create-checkout
│   │       │   │   └── route.ts
│   │       │   ├── /webhook
│   │       │   │   └── route.ts
│   │       │   └── /portal
│   │       │       └── route.ts
│   │       └── /profile
│   │           └── route.ts    # PUT: update profile; DELETE: delete account
│   ├── /components
│   │   ├── /ui
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Progress.tsx
│   │   │   ├── Badge.tsx
│   │   │   └── Toast.tsx
│   │   ├── /calculators
│   │   │   ├── TakeHomePayCalc.tsx
│   │   │   ├── BudgetBuilderCalc.tsx
│   │   │   ├── EmergencyFundCalc.tsx
│   │   │   ├── DebtPayoffCalc.tsx
│   │   │   ├── PensionProjectionCalc.tsx
│   │   │   └── RentVsBuyCalc.tsx
│   │   ├── /lessons
│   │   │   ├── LessonCard.tsx
│   │   │   ├── LessonContent.tsx
│   │   │   ├── QuizComponent.tsx
│   │   │   └── StreakBadge.tsx
│   │   ├── /score
│   │   │   ├── ScoreRing.tsx
│   │   │   ├── CategoryCard.tsx
│   │   │   └── ShareCard.tsx
│   │   └── /layout
│   │       ├── Navbar.tsx
│   │       ├── Footer.tsx
│   │       └── UpgradePrompt.tsx
│   ├── /lib
│   │   ├── supabase.ts         # Supabase client (browser + server)
│   │   ├── stripe.ts           # Stripe client setup
│   │   ├── anthropic.ts        # Claude API client setup
│   │   ├── prompts.ts          # All AI prompt templates
│   │   ├── tax-calculations.ts # UK tax logic (pure functions, unit-testable)
│   │   ├── score-calculations.ts # Health score calculation logic
│   │   └── utils.ts            # formatCurrency, formatPercent, etc.
│   └── /types
│       └── index.ts            # All TypeScript interfaces and types
├── /supabase
│   └── /migrations
│       └── 001_initial_schema.sql
└── /public
    └── /images
```

### 6.3 Environment Variables

Create `.env.example` with these keys (values empty):

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Anthropic
ANTHROPIC_API_KEY=

# Stripe
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_PRO_MONTHLY_PRICE_ID=
STRIPE_PRO_ANNUAL_PRICE_ID=

# Resend
RESEND_API_KEY=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

---

## 7. Database Schema

All migrations go in `/supabase/migrations/`. Enable Row Level Security on every table.

### 7.1 Full Schema SQL

```sql
-- Enable UUID extension
create extension if not exists "uuid-ossp";

-- ============================================================
-- USERS TABLE
-- Extends Supabase Auth users (auth.users)
-- ============================================================
create table public.users (
  id uuid primary key references auth.users(id) on delete cascade,
  email text not null,
  created_at timestamptz not null default now(),
  subscription_status text not null default 'free'
    check (subscription_status in ('free', 'pro_monthly', 'pro_annual')),
  stripe_customer_id text unique,
  stripe_subscription_id text unique,
  onboarding_completed boolean not null default false
);

-- RLS
alter table public.users enable row level security;

create policy "Users can read their own record"
  on public.users for select
  using (auth.uid() = id);

create policy "Users can update their own record"
  on public.users for update
  using (auth.uid() = id);

-- Service role can do anything (for webhook handlers)
create policy "Service role full access"
  on public.users for all
  using (auth.role() = 'service_role');


-- ============================================================
-- FINANCIAL PROFILES TABLE
-- ============================================================
create table public.financial_profiles (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid not null unique references public.users(id) on delete cascade,
  gross_salary integer not null check (gross_salary > 0),          -- Annual GBP
  monthly_rent integer not null check (monthly_rent >= 0),         -- Monthly GBP
  student_loan_plan text not null default 'none'
    check (student_loan_plan in ('none', 'plan1', 'plan2', 'plan4', 'plan5', 'postgrad')),
  student_loan_balance integer check (student_loan_balance >= 0),  -- GBP, nullable
  credit_card_debt integer not null default 0 check (credit_card_debt >= 0),
  other_debt integer not null default 0 check (other_debt >= 0),
  monthly_savings integer not null default 0 check (monthly_savings >= 0),
  emergency_fund_months decimal(4,1) not null default 0,
  pension_contribution_percent decimal(4,1) not null default 0,    -- Employee %
  employer_pension_percent decimal(4,1) not null default 0,        -- Employer %
  financial_goals text[] not null default '{}',
  confidence_level integer not null check (confidence_level between 1 and 5),
  health_score integer check (health_score between 0 and 100),
  health_score_breakdown jsonb,  -- { categories: [{name, score, max, explanation, suggested_action}], overall_message }
  updated_at timestamptz not null default now()
);

-- RLS
alter table public.financial_profiles enable row level security;

create policy "Users can CRUD their own profile"
  on public.financial_profiles for all
  using (auth.uid() = user_id);

create policy "Service role full access"
  on public.financial_profiles for all
  using (auth.role() = 'service_role');


-- ============================================================
-- LESSONS TABLE
-- ============================================================
create table public.lessons (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid not null references public.users(id) on delete cascade,
  week_number integer not null check (week_number between 1 and 52),
  topic text not null,
  content jsonb,               -- Structured lesson content from Claude (nullable until generated)
  quiz_questions jsonb,        -- Array of quiz question objects
  completed boolean not null default false,
  completed_at timestamptz,
  score integer,               -- Quiz score (number correct)
  generated_at timestamptz,
  unique(user_id, week_number)
);

-- RLS
alter table public.lessons enable row level security;

create policy "Users can read their own lessons"
  on public.lessons for select
  using (auth.uid() = user_id);

create policy "Users can update their own lessons"
  on public.lessons for update
  using (auth.uid() = user_id);

create policy "Service role full access"
  on public.lessons for all
  using (auth.role() = 'service_role');


-- ============================================================
-- STREAKS TABLE
-- ============================================================
create table public.streaks (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid not null unique references public.users(id) on delete cascade,
  current_streak integer not null default 0,
  longest_streak integer not null default 0,
  last_lesson_completed_at timestamptz
);

-- RLS
alter table public.streaks enable row level security;

create policy "Users can read their own streak"
  on public.streaks for select
  using (auth.uid() = user_id);

create policy "Service role full access"
  on public.streaks for all
  using (auth.role() = 'service_role');


-- ============================================================
-- TRIGGER: auto-create user record on auth signup
-- ============================================================
create or replace function public.handle_new_user()
returns trigger as $$
begin
  insert into public.users (id, email)
  values (new.id, new.email);

  insert into public.streaks (user_id)
  values (new.id);

  return new;
end;
$$ language plpgsql security definer;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute procedure public.handle_new_user();
```

### 7.2 TypeScript Types (src/types/index.ts)

```typescript
export type SubscriptionStatus = 'free' | 'pro_monthly' | 'pro_annual';
export type StudentLoanPlan = 'none' | 'plan1' | 'plan2' | 'plan4' | 'plan5' | 'postgrad';

export interface User {
  id: string;
  email: string;
  created_at: string;
  subscription_status: SubscriptionStatus;
  stripe_customer_id: string | null;
  stripe_subscription_id: string | null;
  onboarding_completed: boolean;
}

export interface FinancialProfile {
  id: string;
  user_id: string;
  gross_salary: number;
  monthly_rent: number;
  student_loan_plan: StudentLoanPlan;
  student_loan_balance: number | null;
  credit_card_debt: number;
  other_debt: number;
  monthly_savings: number;
  emergency_fund_months: number;
  pension_contribution_percent: number;
  employer_pension_percent: number;
  financial_goals: string[];
  confidence_level: number;
  health_score: number | null;
  health_score_breakdown: HealthScoreBreakdown | null;
  updated_at: string;
}

export interface HealthScoreBreakdown {
  overall_message: string;
  categories: HealthScoreCategory[];
}

export interface HealthScoreCategory {
  name: string;
  score: number;
  max: number;
  explanation: string;
  suggested_action: string;
}

export interface Lesson {
  id: string;
  user_id: string;
  week_number: number;
  topic: string;
  content: LessonContent | null;
  quiz_questions: QuizQuestion[] | null;
  completed: boolean;
  completed_at: string | null;
  score: number | null;
  generated_at: string | null;
}

export interface LessonContent {
  title: string;
  introduction: string;
  sections: LessonSection[];
  key_takeaway: string;
  disclaimer: string;
}

export interface LessonSection {
  heading: string;
  content: string;
  calculator_values?: Record<string, string | number>;
}

export interface QuizQuestion {
  question: string;
  options: string[];
  correct_answer: number;
  explanation: string;
}

export interface Streak {
  id: string;
  user_id: string;
  current_streak: number;
  longest_streak: number;
  last_lesson_completed_at: string | null;
}
```

---

## 8. API Route Specifications

All API routes follow this pattern (see `CLAUDE_INSTRUCTIONS.md` for code template):
1. Authenticate user via Supabase
2. Validate input
3. Business logic
4. Return response

### 8.1 POST /api/onboarding

**Auth:** Required

**Request body:**
```json
{
  "gross_salary": 35000,
  "monthly_rent": 1200,
  "student_loan_plan": "plan2",
  "student_loan_balance": 25000,
  "credit_card_debt": 500,
  "other_debt": 0,
  "monthly_savings": 300,
  "emergency_fund_months": 1.5,
  "pension_contribution_percent": 5,
  "employer_pension_percent": 3,
  "financial_goals": ["Build emergency fund", "Pay off debt"],
  "confidence_level": 3
}
```

**Logic:**
1. Validate all fields (types, ranges)
2. Upsert `financial_profiles` row
3. Calculate numeric health score (server-side, `score-calculations.ts`)
4. Call Claude API to generate score breakdown explanations
5. Update `financial_profiles` with score and breakdown
6. Set `users.onboarding_completed = true`
7. Trigger Week 1 lesson generation (async, do not block response)
8. Return score and breakdown

**Response:**
```json
{
  "data": {
    "health_score": 54,
    "health_score_breakdown": { ... }
  }
}
```

**Error responses:** 400 (validation), 401 (unauth), 500 (server error)

---

### 8.2 GET /api/score

**Auth:** Required

**Logic:** Fetch `financial_profiles` for authenticated user, return health_score and breakdown.

**Response:**
```json
{
  "data": {
    "health_score": 54,
    "health_score_breakdown": { ... },
    "updated_at": "2025-10-01T..."
  }
}
```

---

### 8.3 POST /api/score/regenerate

**Auth:** Required

**Logic:** Re-run score calculation and Claude breakdown generation using existing financial profile. Update DB. Return new score.

**Rate limit:** Maximum once per hour per user (store last regeneration time).

---

### 8.4 GET /api/lessons

**Auth:** Required

**Logic:**
1. Fetch all lesson rows for the user from `lessons` table
2. For each of the 12 weeks, determine status: `completed`, `available`, `locked`, `generating`
3. Return list with status

**Response:**
```json
{
  "data": {
    "lessons": [
      {
        "week_number": 1,
        "topic": "Where does your money actually go?",
        "status": "completed",
        "completed_at": "2025-10-01T...",
        "score": 2
      },
      {
        "week_number": 2,
        "topic": "The 50/30/20 rule with YOUR numbers",
        "status": "available",
        "completed_at": null,
        "score": null
      },
      {
        "week_number": 3,
        "topic": "Debt isn't all bad...",
        "status": "locked",
        "completed_at": null,
        "score": null
      }
    ]
  }
}
```

---

### 8.5 GET /api/lessons/[weekNumber]

**Auth:** Required

**Logic:**
1. Check user is allowed to access this week (not locked for free users)
2. Fetch lesson content from `lessons` table
3. If content is null (still generating), return `{ status: "generating" }`
4. Return full lesson content

**Response:**
```json
{
  "data": {
    "week_number": 1,
    "topic": "...",
    "content": { ... },
    "quiz_questions": [ ... ],
    "completed": false
  }
}
```

---

### 8.6 POST /api/lessons/[weekNumber]/complete

**Auth:** Required

**Request body:**
```json
{
  "quiz_answers": [0, 2, 1]
}
```

**Logic:**
1. Fetch lesson from DB; verify it belongs to this user
2. Score the quiz (compare answers to `correct_answer` fields)
3. Update lesson: `completed = true`, `completed_at = now()`, `score = N`
4. Update streak:
   - Fetch current streak from `streaks` table
   - If `last_lesson_completed_at` was within 7 days: increment `current_streak`
   - Else: reset `current_streak` to 1
   - Update `longest_streak` if `current_streak > longest_streak`
   - Set `last_lesson_completed_at = now()`
5. For Pro users: trigger generation of next week's lesson if not yet generated
6. Return result

**Response:**
```json
{
  "data": {
    "score": 2,
    "total_questions": 3,
    "current_streak": 4,
    "longest_streak": 4
  }
}
```

---

### 8.7 POST /api/stripe/create-checkout

**Auth:** Required

**Request body:**
```json
{
  "plan": "pro_monthly"
}
```

**Logic:**
1. Validate plan is `pro_monthly` or `pro_annual`
2. Get or create Stripe customer for this user (store `stripe_customer_id` in users table)
3. Create Stripe Checkout session with correct `price_id`
4. Set `success_url` and `cancel_url`
5. Return the Checkout session URL

**Response:**
```json
{
  "data": {
    "checkout_url": "https://checkout.stripe.com/..."
  }
}
```

---

### 8.8 POST /api/stripe/webhook

**Auth:** None (verified via Stripe webhook signature)

**Events to handle:**

| Event | Action |
|---|---|
| `checkout.session.completed` | Update `users.subscription_status` to `pro_monthly` or `pro_annual`; store `stripe_subscription_id`; trigger lesson pre-generation for all 12 weeks |
| `customer.subscription.updated` | Update `subscription_status` based on new plan |
| `customer.subscription.deleted` | Set `subscription_status = 'free'` |
| `invoice.payment_failed` | Log the failure; optionally send email via Resend |

**Critical:** Always verify `stripe.webhooks.constructEvent()` before processing. Return 400 if signature invalid.

---

### 8.9 GET /api/stripe/portal

**Auth:** Required

**Logic:** Generate Stripe Customer Portal URL for the authenticated user's `stripe_customer_id`. Return the URL.

**Response:**
```json
{
  "data": {
    "portal_url": "https://billing.stripe.com/..."
  }
}
```

---

### 8.10 PUT /api/profile

**Auth:** Required

**Request body:** Same structure as onboarding (partial updates allowed)

**Logic:**
1. Validate provided fields
2. Update `financial_profiles` row
3. Recalculate health score
4. Invalidate previously generated lessons (set `content = null` on all incomplete lessons)
5. Trigger regeneration of incomplete lessons

**Response:** Updated financial profile

---

### 8.11 DELETE /api/account

**Auth:** Required

**Logic (in this exact order to maintain referential integrity):**
1. Delete from `streaks` where `user_id = user.id`
2. Delete from `lessons` where `user_id = user.id`
3. Delete from `financial_profiles` where `user_id = user.id`
4. Delete from `users` where `id = user.id`
5. Cancel Stripe subscription if active (call Stripe API)
6. Delete Supabase Auth user (`admin.deleteUser(user.id)` using service role)

**Response:** `{ "data": { "deleted": true } }`

---

## 9. AI Prompt Structure

### 9.1 Lesson Generation Prompt

**File:** `src/lib/prompts.ts`

```typescript
export function buildLessonPrompt(weekNumber: number, topic: string, profile: FinancialProfile): string {
  return `Generate a lesson for Week ${weekNumber}: '${topic}'

User's financial profile:
- Gross salary: £${profile.gross_salary.toLocaleString('en-GB')}
- Monthly take-home pay (estimated): £${calculateMonthlyTakeHome(profile.gross_salary, profile.pension_contribution_percent, profile.student_loan_plan).toLocaleString('en-GB')}
- Monthly rent: £${profile.monthly_rent.toLocaleString('en-GB')}
- Student loan: ${profile.student_loan_plan === 'none' ? 'No student loan' : `${profile.student_loan_plan.toUpperCase()} with £${(profile.student_loan_balance ?? 0).toLocaleString('en-GB')} outstanding`}
- Credit card debt: £${profile.credit_card_debt.toLocaleString('en-GB')}
- Other debt: £${profile.other_debt.toLocaleString('en-GB')}
- Monthly savings: £${profile.monthly_savings.toLocaleString('en-GB')}
- Emergency fund: ${profile.emergency_fund_months} months of expenses
- Pension: ${profile.pension_contribution_percent}% employee + ${profile.employer_pension_percent}% employer
- Financial goals: ${profile.financial_goals.join(', ')}
- Financial confidence: ${profile.confidence_level}/5

Return ONLY a valid JSON object with this exact structure (no markdown, no code blocks, just raw JSON):
{
  "title": "Lesson title",
  "introduction": "2-3 paragraph introduction using the user's actual numbers. Friendly, UK English, jargon-free.",
  "sections": [
    {
      "heading": "Section heading",
      "content": "Section body text. Must use UK terminology and the user's specific numbers where relevant.",
      "calculator_values": {
        "key": "value"
      }
    }
  ],
  "key_takeaway": "One memorable sentence the user should take away from this lesson.",
  "quiz": [
    {
      "question": "Quiz question text",
      "options": ["Option A", "Option B", "Option C", "Option D"],
      "correct_answer": 0,
      "explanation": "Why this answer is correct, in 1-2 sentences."
    }
  ],
  "disclaimer": "This is educational content, not financial advice. For decisions about your specific situation, consult a qualified financial adviser."
}`;
}

export const LESSON_SYSTEM_PROMPT = `You are a UK financial educator creating personalised money management lessons for a web app called AI Money Mentor.

You are NOT a financial adviser. You NEVER recommend specific financial products (e.g. do not say "open a Marcus savings account" or "switch to Monzo"). You NEVER give personalised financial advice.

You ALWAYS:
- Use UK English spelling and terminology (PAYE, NI, ISA, LISA, SIPP, pension auto-enrolment, P60, council tax)
- Use UK tax rules and allowances for the 2025/26 tax year
- Use GBP (£) for all monetary values
- Write in a friendly, warm, jargon-free tone — as if you're a knowledgeable friend explaining things over coffee
- Use the user's actual numbers to make the lesson feel personal and relevant
- Keep the educational frame — show scenarios, let the user draw conclusions
- Return valid JSON only — no markdown formatting, no code blocks`;
```

### 9.2 Score Breakdown Prompt

**File:** `src/lib/prompts.ts`

```typescript
export function buildScoreBreakdownPrompt(scores: Record<string, number>, profile: FinancialProfile): string {
  const takeHome = calculateMonthlyTakeHome(profile.gross_salary, profile.pension_contribution_percent, profile.student_loan_plan);
  const rentPercent = Math.round((profile.monthly_rent / takeHome) * 100);
  const savingsPercent = Math.round((profile.monthly_savings / takeHome) * 100);
  const total = Object.values(scores).reduce((a, b) => a + b, 0);

  return `Generate score breakdown explanations for this user's Financial Health Score.

Scores:
- Spending & Budgeting: ${scores.spending}/20
- Debt Management: ${scores.debt}/20
- Savings & Emergency Fund: ${scores.savings}/20
- Retirement Readiness: ${scores.retirement}/20
- Financial Knowledge: ${scores.knowledge}/20
- Total: ${total}/100

Financial profile:
- Gross salary: £${profile.gross_salary.toLocaleString('en-GB')}
- Monthly take-home: £${takeHome.toLocaleString('en-GB')}
- Monthly rent: £${profile.monthly_rent.toLocaleString('en-GB')} (${rentPercent}% of take-home)
- Credit card debt: £${profile.credit_card_debt.toLocaleString('en-GB')}
- Other debt: £${profile.other_debt.toLocaleString('en-GB')}
- Student loan: ${profile.student_loan_plan}
- Monthly savings: £${profile.monthly_savings.toLocaleString('en-GB')} (${savingsPercent}% of take-home)
- Emergency fund: ${profile.emergency_fund_months} months
- Pension: ${profile.pension_contribution_percent}% employee + ${profile.employer_pension_percent}% employer

Return ONLY a valid JSON object (no markdown, no code blocks):
{
  "overall_message": "2 sentences. Personalised. Use specific numbers. Encouraging but honest.",
  "categories": [
    {
      "name": "Spending & Budgeting",
      "score": number,
      "max": 20,
      "explanation": "1-2 sentences using their actual rent and income figures.",
      "suggested_action": "One specific, actionable educational step (not advice — e.g. 'Try Week 2 to build your first budget with your actual numbers')"
    },
    { "name": "Debt Management", ... },
    { "name": "Savings & Emergency Fund", ... },
    { "name": "Retirement Readiness", ... },
    { "name": "Financial Knowledge", ... }
  ]
}`;
}

export const SCORE_BREAKDOWN_SYSTEM_PROMPT = `You are a UK financial educator. Generate personalised, specific explanations for a user's Financial Health Score. Use their actual numbers. Be encouraging but honest. Never recommend specific financial products. Always use GBP and UK terminology. Return valid JSON only.`;
```

### 9.3 Claude API Call Pattern

**File:** `src/lib/anthropic.ts`

```typescript
import Anthropic from '@anthropic-ai/sdk';

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

export async function generateLesson(
  weekNumber: number,
  topic: string,
  profile: FinancialProfile
): Promise<LessonContent> {
  const response = await anthropic.messages.create({
    model: 'claude-haiku-4-5',
    max_tokens: 2000,
    temperature: 0.7,
    system: LESSON_SYSTEM_PROMPT,
    messages: [
      {
        role: 'user',
        content: buildLessonPrompt(weekNumber, topic, profile),
      },
    ],
  });

  const text = response.content[0].type === 'text' ? response.content[0].text : '';

  try {
    return JSON.parse(text) as LessonContent;
  } catch {
    // Retry once with explicit JSON instruction
    throw new Error(`Failed to parse Claude response for week ${weekNumber}: ${text.slice(0, 200)}`);
  }
}
```

---

## 10. Stripe Integration

### 10.1 Setup Checklist

1. Create Stripe account (use test mode)
2. In Stripe Dashboard → Products:
   - Create product: **"AI Money Mentor Pro"**
   - Add price: **£4.99/month** recurring → copy Price ID → `STRIPE_PRO_MONTHLY_PRICE_ID`
   - Add price: **£39.99/year** recurring → copy Price ID → `STRIPE_PRO_ANNUAL_PRICE_ID`
3. In Stripe Dashboard → Webhooks:
   - Add endpoint: `https://your-domain.com/api/stripe/webhook`
   - Select events: `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.payment_failed`
   - Copy Webhook Signing Secret → `STRIPE_WEBHOOK_SECRET`
4. Enable Stripe Customer Portal in Dashboard → Settings → Customer portal

### 10.2 Stripe File (src/lib/stripe.ts)

```typescript
import Stripe from 'stripe';

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-06-20',
});
```

### 10.3 Webhook Verification (Critical)

```typescript
// In /api/stripe/webhook/route.ts
export async function POST(request: Request) {
  const body = await request.text(); // Must be raw text, not parsed JSON
  const signature = request.headers.get('stripe-signature')!;

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch (err) {
    console.error('Webhook signature verification failed:', err);
    return Response.json({ error: 'Invalid signature' }, { status: 400 });
  }

  // Process event...
}
```

### 10.4 Subscription Status Mapping

| Stripe event | `subscription_status` value |
|---|---|
| `checkout.session.completed` (monthly) | `pro_monthly` |
| `checkout.session.completed` (annual) | `pro_annual` |
| `customer.subscription.deleted` | `free` |
| `invoice.payment_failed` | Remain current status; log and email |

---

## 11. Pages & Routes

### 11.1 Route Map

| Route | Auth | Description |
|---|---|---|
| `/` | Public | Homepage |
| `/score` | Public | Onboarding questionnaire |
| `/score/results` | Public | Score results page |
| `/dashboard` | Required | Lesson library + progress |
| `/lessons/[week]` | Required | Individual lesson |
| `/calculators` | Required | All calculators |
| `/pricing` | Public | Pricing page |
| `/settings` | Required | Profile + subscription |
| `/privacy` | Public | Privacy policy |
| `/terms` | Public | Terms of service |

### 11.2 Page Specifications

#### `/` — Homepage

Sections (in order):
1. **Hero:** Headline, sub-headline, "Get Your Free Score" CTA (primary), "See how it works" (secondary)
2. **Social proof:** 3 stats about UK financial literacy
3. **How it works:** 3 steps with icons (Get your score → Get lessons → See progress)
4. **Feature highlights:** Score, Lessons, Calculators — each with brief description
5. **Pricing:** Free vs Pro comparison table with CTA
6. **FAQ:** 5–7 common questions (Is this financial advice? How is my data used? Can I cancel? etc.)
7. **Footer:** Links to Privacy, Terms, and email contact

#### `/score` — Questionnaire

- Multi-step form (one logical group per step)
- Progress indicator showing step N of N
- Back button on each step
- Input validation before proceeding to next step
- "Continue" button disabled if required fields empty
- Final step: "Calculate My Score" button
- On submit: loading state with message "Calculating your score..."

#### `/score/results` — Score Results

- Score ring animation (animates from 0 to score)
- Overall message
- 5 category cards
- Share button
- "Start My Free Lessons" CTA → redirects to sign-up if not authenticated

#### `/dashboard` — User Dashboard

- Welcome message with user's first name (from email)
- Financial Health Score summary card (score + last updated date + "Update profile" link)
- Streak badge: `🔥 {n} week streak`
- Lesson progress: `{n}/12 lessons complete`
- Lesson grid/list: 12 lesson cards showing status (completed, available, locked)
- Each lesson card: week number, title, status badge, completion date (if done)

#### `/lessons/[week]` — Lesson Page

- Lesson title
- Progress indicator (week N of 12)
- Introduction text
- Content sections (one at a time or scrollable — scrollable is simpler, use that)
- Embedded calculator component (from `/components/calculators/`)
- Key takeaway box (visually distinct)
- Quiz section
- Disclaimer (bottom of page, always visible)
- "Back to Dashboard" link

#### `/calculators` — Calculators Page

- Page title + brief description
- Grid of 6 calculator cards
- Each card: calculator name, brief description, free/Pro badge
- Clicking a card expands or navigates to the calculator
- Pro-gated calculators show upgrade prompt if user is free

#### `/pricing` — Pricing Page

- Free vs Pro comparison table
- Annual plan highlighted as "Best Value" with savings callout
- "Start Free" and "Upgrade to Pro" CTAs with Stripe Checkout links
- FAQ section specific to billing

#### `/settings` — Settings Page

- Profile section: display current financial profile data, "Edit profile" button
- Subscription section: current plan, next billing date, "Manage Subscription" button (links to Stripe Portal)
- Account section: "Delete my account" button (with confirmation modal)
- Data export: "Download my data (JSON)" button

---

## 12. Design Guidelines

### 12.1 Colour Palette

| Token | Hex | Usage |
|---|---|---|
| Primary | `#1B3A5C` | Headers, primary buttons, nav |
| Accent | `#10B981` | Progress bars, CTAs, success states, streak badges |
| Background | `#F8FAFC` | Page background |
| Surface | `#FFFFFF` | Cards |
| Text Primary | `#0F172A` | Body text |
| Text Secondary | `#64748B` | Sub-text, labels |
| Error | `#EF4444` | Errors, low scores |
| Warning | `#F59E0B` | Medium scores, warnings |

### 12.2 Typography

Use the system font stack (fast, no external font loading required):
```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
```

- H1: `text-4xl font-bold`
- H2: `text-2xl font-semibold`
- H3: `text-xl font-semibold`
- Body: `text-base leading-relaxed`
- Small/labels: `text-sm text-slate-500`

### 12.3 Component Patterns

- **Cards:** `bg-white rounded-2xl shadow-sm border border-slate-100 p-6`
- **Primary button:** `bg-[#1B3A5C] text-white rounded-lg px-6 py-3 font-medium hover:bg-[#15304e]`
- **Accent button:** `bg-[#10B981] text-white rounded-lg px-6 py-3 font-medium hover:bg-[#0d9e72]`
- **Input fields:** `border border-slate-300 rounded-lg px-4 py-2 focus:ring-2 focus:ring-[#1B3A5C] focus:border-transparent`

### 12.4 Responsive Design

- **Mobile-first** — design for 375px width first, then expand
- Breakpoints: `sm: 640px`, `md: 768px`, `lg: 1024px`
- Navigation collapses to hamburger menu on mobile
- Lesson content: single column on mobile, max-width `prose` container on desktop
- Calculators: inputs stack vertically on mobile

---

## 13. Security Requirements

| Requirement | Implementation |
|---|---|
| API key protection | All Anthropic, Stripe, Supabase service role keys in Vercel env vars only |
| Client-side safety | NEVER call Claude API from client; only from API routes |
| Database security | Row Level Security on every Supabase table |
| Auth | Supabase Auth manages all passwords; never store raw passwords |
| Input sanitisation | Validate and sanitise all user inputs before passing to Claude API |
| Webhook security | Verify Stripe webhook signatures on every request |
| Secrets in git | `.env.local` in `.gitignore`; only `.env.example` committed |
| Error leakage | Log full errors server-side; return generic messages to client |
| Rate limiting | Max 10 Claude API calls per user per day (prevent abuse) |
| Spending limit | Set hard spending limit on Anthropic account dashboard |

---

## 14. GDPR Requirements

| Requirement | Implementation |
|---|---|
| Privacy policy | `/privacy` page, required before launch |
| Cookie consent | Banner if using any analytics (Vercel Analytics uses no cookies — banner not required) |
| Right to erasure | `DELETE /api/account` removes all data from Supabase + cancels Stripe subscription |
| Data portability | "Download my data" in settings — returns profile + lessons as JSON |
| Data processing notice | Privacy policy must state: financial data is processed by Anthropic's Claude API; Anthropic's commercial API does not use data for model training (cite Anthropic's data processing addendum) |
| Lawful basis | Contractual necessity (providing the service); document this in privacy policy |

---

## 15. Success Metrics

Track from day one using Vercel Analytics (free, no cookies):

| Metric | Target | How to measure |
|---|---|---|
| Total sign-ups | — | Supabase users table count |
| Financial Health Scores generated | — | `financial_profiles` rows with `health_score != null` |
| Free-to-paid conversion rate | 5% | Pro users ÷ total users |
| Weekly lesson completion rate | 60% | Completed lessons ÷ started lessons (same week) |
| Average streak length | — | Average of `streaks.current_streak` |
| MRR | — | Calculate from Stripe dashboard |
| Monthly churn rate | < 5% | Cancelled subscriptions ÷ active subscriptions |
| NPS | > 40 | Add a simple 1-question survey after lesson 4: "How likely are you to recommend AI Money Mentor to a friend? (0-10)" |

---

## 16. Out of Scope for MVP

Do NOT build any of the following. If the user asks, acknowledge it's a great idea for v2 and document it, but do not implement it now.

- Mobile app (iOS/Android) — web only, mobile-responsive
- Open Banking integration — no bank account connections
- Community features — no forums, comments, or social feeds
- Employer / B2B features
- Investment portfolio tracking
- AI chatbot for freeform financial questions
- Push notifications — email only
- Multiple language or currency support
- Referral programme
- Social features — no friends, no leaderboards
- Automated lesson scheduling beyond week 1–12

---

*Last updated: 2026-03-16*
*Document owner: Non-technical founder (built with Claude Code)*
*Version: 1.0 — MVP*
