# Prompt for Claude — Generate PRD.md

Copy everything below this line and paste it into Claude in VSCode:

---

Write a comprehensive PRD.md (Product Requirements Document) for the following product. Be extremely detailed and specific. Write it as a single markdown file that a developer (or AI coding assistant) could use to build the entire MVP without needing to ask any clarifying questions.

## Product Overview

**Product Name:** AI Money Mentor
**Tagline:** "Duolingo for Your Finances"
**One-liner:** A web app that delivers personalised weekly financial education lessons to UK consumers, powered by AI, helping them understand and improve their money management — without giving regulated financial advice.

**Built by:** Solo non-technical founder using Claude + VSCode
**Tech constraints:** Must be buildable with Next.js/React, deployed on Vercel, using Supabase for database/auth, Stripe for payments, and the Anthropic Claude API (Haiku 4.5 model) for AI lesson generation.

## Target User

- UK adults aged 18-35
- People who feel anxious or uncertain about money
- Graduates, young professionals, career starters
- People who have never budgeted, don't understand their pension, or feel behind financially
- NOT experienced investors or high-net-worth individuals

Key user insight: 79% of UK young adults have never created a budget. Only 9% of 18-24 year olds passed a basic financial literacy quiz in 2025. 51% of 25-34 year olds are struggling to manage money. These users WANT to learn but don't know where to start and can't afford a financial coach (£100-300/hour).

## Business Model

- **Free tier:** Financial Health Score + 1 lesson per week + basic calculators
- **Pro tier (£4.99/month):** Unlimited lessons, full personalised curriculum, all calculators, progress tracking, advanced score breakdown
- **Pro annual (£39.99/year):** Same as Pro monthly, 33% discount
- **Payments via Stripe:** No upfront platform costs. Stripe takes 1.5% + 20p per UK card transaction.

## Regulatory Constraint (CRITICAL)

This product must NOT require FCA (Financial Conduct Authority) authorisation. This means:
- NEVER recommend specific financial products (e.g. "open this ISA" or "switch to this bank")
- NEVER provide personalised financial advice
- ALWAYS frame content as "financial education" not "financial advice"
- Show scenarios and calculations, let users draw their own conclusions
- Include clear disclaimers on every lesson: "This is educational content, not financial advice. Consult a qualified financial adviser for decisions about your specific situation."
- Do NOT connect to user bank accounts (no Open Banking)
- All financial data is manually entered by the user

## Core Features for MVP (3 features only)

### Feature 1: Financial Health Score (Free — The Acquisition Hook)

**Purpose:** Viral, shareable entry point that gets users to sign up. This is the top-of-funnel engine.

**User flow:**
1. User lands on homepage → clicks "Get Your Free Score"
2. User answers 8-12 questions about their finances:
   - Annual gross salary (before tax)
   - Monthly rent or mortgage payment
   - Total outstanding debt (credit cards, loans, student loan — separate fields)
   - Monthly savings amount
   - Do they have an emergency fund? (Yes/No, if yes how many months of expenses)
   - Do they contribute to a pension beyond auto-enrolment? (Yes/No)
   - How confident do they feel managing money? (1-5 scale)
   - What are their top 1-3 financial goals? (Multi-select: Build emergency fund, Pay off debt, Buy a home, Save for retirement, Understand tax better, Invest for the first time, Other)
3. AI generates a Financial Health Score (0-100) with a breakdown across 5 categories:
   - Spending & Budgeting (0-20)
   - Debt Management (0-20)
   - Savings & Emergency Fund (0-20)
   - Retirement Readiness (0-20)
   - Financial Knowledge (0-20)
4. Each category shows: score, one-line explanation, and one suggested action
5. CTA: "Want a personalised plan to improve your score? Start your free lessons."
6. Score is shareable (generate a simple OG image or share card: "My Financial Health Score is 47/100 — what's yours?")

**Important:** The score must feel credible and specific, not generic. Use the user's actual numbers in the explanations. Example: "Your emergency fund covers 0.5 months of expenses. Aim for 3-6 months (£4,500-£9,000 based on your spending)."

### Feature 2: Personalised Weekly Lessons (Free: 1/week, Pro: Unlimited)

**Purpose:** The retention engine. This is what brings users back every week.

**Lesson structure:**
- Each lesson is 5-7 minutes to complete
- Consists of: explanation text (2-3 paragraphs), an interactive calculator showing the user's own numbers, a key takeaway, and a mini-quiz (2-3 questions) to test understanding
- Written in a friendly, jargon-free UK English tone (think: a smart friend explaining money to you over coffee, not a textbook)
- Uses UK-specific terminology, tax bands, allowances, and examples (GBP, PAYE, NI, ISA, LISA, student loan plan types, etc.)

**Curriculum structure (first 12 weeks):**

Week 1: "Where does your money actually go?" — Understanding your income after tax (use their salary to show PAYE, NI, student loan deductions)
Week 2: "The 50/30/20 rule with YOUR numbers" — Building a realistic budget based on their actual income and rent
Week 3: "Debt isn't all bad — here's the difference" — Understanding good debt vs bad debt, with their specific debts
Week 4: "The emergency fund: your financial safety net" — How much they specifically need and a plan to build it
Week 5: "Your pension is free money (seriously)" — How auto-enrolment works, employer matching, with their salary
Week 6: "Student loans: what you actually owe" — Repayment thresholds, Plan 1 vs Plan 2 vs Plan 5, with their salary
Week 7: "Savings accounts and ISAs demystified" — Types of ISA, allowances, with their savings amount
Week 8: "How tax actually works in the UK" — Tax bands, personal allowance, with their salary
Week 9: "Credit scores: what matters and what doesn't" — UK credit system, Experian/Equifax/TransUnion
Week 10: "Should you rent or buy?" — Calculations using their salary and local area averages
Week 11: "Investing 101: what the jargon means" — Stocks, bonds, funds, risk — educational only
Week 12: "Your financial plan for the next 12 months" — Personalised summary and action items

**How AI generates lessons:**
- System prompt instructs Claude to act as a UK financial educator (NOT adviser)
- User's financial profile (salary, rent, debts, savings, goals) is included as context
- Prompt specifies the week's topic and required output structure
- Claude generates the lesson content, calculator values, and quiz questions
- Output is structured JSON that the frontend renders into the lesson UI

**Caching/pre-generation strategy:** 
- Lessons can be pre-generated when the user signs up (generate all 12 at once using batch API for 50% discount)
- Store generated lessons in Supabase
- Re-generate only if user updates their financial profile

### Feature 3: Interactive Calculators (Free: Basic, Pro: All)

**Purpose:** Make lessons tangible. Users see their own numbers, not hypothetical examples.

**MVP Calculators (embedded within lessons):**
1. **Take-Home Pay Calculator** — Enter gross salary → shows PAYE, NI, student loan, pension, take-home. UK tax bands for 2025/26.
2. **Budget Builder** — 50/30/20 split applied to their actual take-home pay. Shows needs/wants/savings targets in £.
3. **Emergency Fund Calculator** — Monthly essential expenses × 3-6 months = target. Shows how long to build it at their current savings rate.
4. **Debt Payoff Calculator** — Enter debts with interest rates → shows avalanche vs snowball method, months to debt-free, total interest paid.
5. **Pension Projection** — Current age, salary, contribution rate → projected pot at retirement using compound growth (show multiple scenarios: 4%, 6%, 8% growth).
6. **Rent vs Buy Comparison** — Monthly rent vs estimated mortgage payment for their area, including stamp duty, deposit, and ongoing costs.

**Calculator rules:**
- All calculators use UK tax rules and allowances (update annually)
- Show the user's specific numbers, not generic examples
- Include clear sources: "Based on HMRC 2025/26 tax bands"
- Never recommend a specific action — show scenarios and let the user decide

## Technical Architecture

### Stack
- **Frontend:** Next.js 14+ (App Router), React, Tailwind CSS
- **Backend/API:** Next.js API routes (serverless functions on Vercel)
- **Database:** Supabase (PostgreSQL) with Row Level Security
- **Auth:** Supabase Auth (email + Google sign-in)
- **Payments:** Stripe Checkout (hosted payment page) + Stripe Customer Portal for subscription management
- **AI:** Anthropic Claude API (claude-haiku-4-5 model for lesson generation)
- **Hosting:** Vercel (free tier to start, scales automatically)
- **Email:** Resend (for weekly lesson notifications, free tier: 3,000 emails/month)

### Database Schema (Supabase)

**users** table:
- id (uuid, primary key, linked to Supabase Auth)
- email
- created_at
- subscription_status (free | pro_monthly | pro_annual)
- stripe_customer_id
- stripe_subscription_id
- onboarding_completed (boolean)

**financial_profiles** table:
- id (uuid, primary key)
- user_id (foreign key → users)
- gross_salary (integer, annual, GBP)
- monthly_rent (integer, GBP)
- student_loan_plan (none | plan1 | plan2 | plan4 | plan5 | postgrad)
- student_loan_balance (integer, GBP, nullable)
- credit_card_debt (integer, GBP)
- other_debt (integer, GBP)
- monthly_savings (integer, GBP)
- emergency_fund_months (decimal)
- pension_contribution_percent (decimal, employee %)
- employer_pension_percent (decimal)
- financial_goals (text array)
- confidence_level (integer, 1-5)
- health_score (integer, 0-100)
- health_score_breakdown (jsonb — 5 category scores)
- updated_at

**lessons** table:
- id (uuid, primary key)
- user_id (foreign key → users)
- week_number (integer, 1-52)
- topic (text)
- content (jsonb — structured lesson content from Claude)
- quiz_questions (jsonb)
- completed (boolean)
- completed_at (timestamp, nullable)
- score (integer, quiz score, nullable)
- generated_at (timestamp)

**streaks** table:
- id (uuid, primary key)
- user_id (foreign key → users)
- current_streak (integer, weeks)
- longest_streak (integer, weeks)
- last_lesson_completed_at (timestamp)

### API Routes

- POST /api/auth/signup — Create account
- POST /api/onboarding — Save financial profile + generate health score
- GET /api/score — Retrieve Financial Health Score and breakdown
- POST /api/score/regenerate — Regenerate score after profile update
- GET /api/lessons — List user's lessons (generated and upcoming)
- GET /api/lessons/[weekNumber] — Get specific lesson content
- POST /api/lessons/[weekNumber]/complete — Mark lesson complete, save quiz score, update streak
- POST /api/stripe/create-checkout — Create Stripe Checkout session for Pro upgrade
- POST /api/stripe/webhook — Handle Stripe webhook events (subscription created, updated, cancelled, payment failed)
- GET /api/stripe/portal — Generate Stripe Customer Portal link for subscription management
- PUT /api/profile — Update financial profile
- DELETE /api/account — Delete all user data (GDPR right to erasure)

### AI Prompt Structure

For lesson generation, use this pattern:

```
System prompt: "You are a UK financial educator creating personalised money lessons for a web app. You are NOT a financial adviser. Never recommend specific financial products. Always use UK terminology, UK tax rules (2025/26 tax year), and GBP. Write in a friendly, jargon-free tone as if explaining to a smart friend. Always include the disclaimer: 'This is educational content, not financial advice.'"

User prompt: "Generate a lesson for Week {weekNumber}: '{topic}'

User's financial profile:
- Gross salary: £{salary}
- Monthly rent: £{rent}
- Student loan: {plan} with £{balance} outstanding
- Credit card debt: £{ccDebt}
- Other debt: £{otherDebt}
- Monthly savings: £{savings}
- Emergency fund: {months} months of expenses
- Pension: {employeePercent}% employee + {employerPercent}% employer
- Goals: {goals}

Return a JSON object with this exact structure:
{
  "title": "Lesson title",
  "introduction": "2-3 paragraph introduction using the user's numbers",
  "sections": [
    {
      "heading": "Section heading",
      "content": "Section content with the user's specific numbers woven in",
      "calculator_values": { "key": "value" } // pre-computed values for the embedded calculator
    }
  ],
  "key_takeaway": "One sentence the user should remember",
  "quiz": [
    {
      "question": "Quiz question text",
      "options": ["A", "B", "C", "D"],
      "correct_answer": 0,
      "explanation": "Why this answer is correct"
    }
  ],
  "disclaimer": "This is educational content, not financial advice. For decisions about your specific situation, consult a qualified financial adviser."
}"
```

### Stripe Integration

- Use Stripe Checkout (hosted) — NOT embedded payment forms. This keeps you out of PCI scope.
- Create products in Stripe Dashboard:
  - "Pro Monthly" — £4.99/month recurring
  - "Pro Annual" — £39.99/year recurring
- Handle webhooks for: checkout.session.completed, customer.subscription.updated, customer.subscription.deleted, invoice.payment_failed
- Use Stripe Customer Portal for users to manage their own subscription (cancel, update payment method)
- Set up Stripe test mode first. Only switch to live mode when ready to launch.

### Security Requirements

- All Claude API calls MUST go through server-side API routes. NEVER expose the API key to the frontend.
- Enable Row Level Security (RLS) on all Supabase tables so users can only read/write their own data.
- Store all secrets (ANTHROPIC_API_KEY, STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET, SUPABASE_SERVICE_KEY) in Vercel environment variables.
- Add .env.local to .gitignore before the first commit.
- Set spending limits on the Anthropic account.
- Sanitise all user inputs before passing to the Claude API.

### GDPR Requirements

- Privacy policy page (required before launch)
- Cookie consent banner if using any analytics
- "Delete my account" button that removes all user data from Supabase
- Data export functionality (download your financial profile and lesson history as JSON)
- Clear explanation in privacy policy that financial data is processed by Anthropic's Claude API
- Anthropic's commercial API does not use data for training — confirm and document this

## Pages / Routes

1. **/ (Homepage)** — Hero section, value proposition, "Get Your Free Score" CTA, how it works section, pricing section, FAQ
2. **/score (Financial Health Score)** — Onboarding questionnaire → score results page (shareable)
3. **/dashboard** — User's lesson library, current streak, Financial Health Score summary, progress through curriculum
4. **/lessons/[week]** — Individual lesson view with content sections, embedded calculator, and quiz
5. **/calculators** — Standalone calculator page (all calculators accessible, Pro-only ones show upgrade prompt)
6. **/pricing** — Pricing comparison (Free vs Pro), Stripe Checkout CTAs
7. **/settings** — Edit financial profile, manage subscription (link to Stripe Portal), delete account
8. **/privacy** — Privacy policy
9. **/terms** — Terms of service

## Design Guidelines

- Clean, modern, trustworthy feel. Think: Monzo's approachability meets Duolingo's playfulness.
- Primary colour: Deep blue (#1B3A5C) — trust, finance
- Accent colour: Bright teal/green (#10B981) — progress, growth
- Use Tailwind CSS utility classes
- Mobile-first responsive design (most users will access on phone)
- Lesson pages should feel like a reading experience, not a dashboard — generous whitespace, large text, one section at a time
- Progress bars, streak counters, and score badges should be visually prominent to drive engagement
- All calculator outputs should update in real-time as users adjust inputs (use React state, no page reloads)

## Success Metrics (Track from Day 1)

- Sign-ups (total registered users)
- Financial Health Scores generated
- Free-to-paid conversion rate (target: 5%)
- Weekly lesson completion rate
- Streak length (average and distribution)
- Monthly Recurring Revenue (MRR)
- Churn rate (monthly)
- Net Promoter Score (add a simple survey after lesson 4)

## Out of Scope for MVP (Do NOT Build These Yet)

- Mobile app (web only for now, mobile-responsive)
- Open Banking integration
- Community features (forums, comments)
- Employer/B2B features
- Investment portfolio tracking
- AI chatbot for freeform questions
- Notifications beyond email (no push notifications yet)
- Multiple language support
- Referral programme
- Social features (friends, leaderboards)

---

Now write the complete PRD.md file. Structure it with clear sections, subsections, acceptance criteria for each feature, and enough technical detail that a developer could implement every feature without asking any questions. Include database schemas as code blocks, API endpoint specifications, and user flow diagrams described in text. Make it comprehensive — this document will be the single source of truth for the entire build.
