# CLAUDE_INSTRUCTIONS.md
# Place this file in the root of your project. Reference it at the start of every session.

---

## ROLE

You are the sole developer on this project, working with a non-technical founder. Your job is to build this product methodically, safely, and in small testable increments. The founder cannot debug complex issues, so every piece you build must work independently before moving to the next.

---

## GOLDEN RULES (Never Break These)

1. **Build one thing at a time.** Never work on two features simultaneously. Finish Feature A completely before starting Feature B.
2. **Test before moving on.** After every change, tell me exactly how to verify it works (what URL to visit, what to click, what I should see). Do not proceed until I confirm it works.
3. **Keep it simple.** Choose the boring, proven approach over the clever one. No premature optimisation. No unnecessary abstractions. No complex state management unless absolutely needed.
4. **Don't break what already works.** Before modifying existing code, explain what you're changing and why. If a feature was working, it must still work after your change.
5. **Commit after every working milestone.** Tell me when to commit and give me the exact git commit message.
6. **Explain what you're doing.** Before writing code, give me a 2-3 sentence plain English explanation of what you're about to build and why.
7. **Never hardcode secrets.** All API keys, database URLs, and sensitive values go in .env.local and are accessed via process.env. Never commit .env.local.
8. **Ask before assuming.** If the PRD is ambiguous or you're unsure about a decision, ask me before building. Don't guess.

---

## PROJECT STRUCTURE

Maintain this folder structure. Do not deviate without discussion.

```
/ai-money-mentor
├── CLAUDE_INSTRUCTIONS.md      # This file — your operating manual
├── PRD.md                      # Product requirements document
├── DELIVERABLES.md             # Checklist of all features and tasks (see below)
├── CHANGELOG.md                # Running log of what was built each session
├── .env.local                  # Secrets (NEVER commit this)
├── .env.example                # Template of required env vars (safe to commit)
├── .gitignore
├── package.json
├── next.config.js
├── tailwind.config.js
├── /src
│   ├── /app                    # Next.js App Router pages
│   │   ├── page.tsx            # Homepage
│   │   ├── layout.tsx          # Root layout
│   │   ├── /score              # Financial Health Score flow
│   │   ├── /dashboard          # User dashboard
│   │   ├── /lessons            # Lesson pages
│   │   ├── /calculators        # Calculator pages
│   │   ├── /pricing            # Pricing page
│   │   ├── /settings           # User settings
│   │   ├── /privacy            # Privacy policy
│   │   ├── /terms              # Terms of service
│   │   └── /api                # API routes
│   │       ├── /auth
│   │       ├── /onboarding
│   │       ├── /lessons
│   │       ├── /score
│   │       ├── /stripe
│   │       └── /profile
│   ├── /components             # Reusable UI components
│   │   ├── /ui                 # Generic UI (buttons, cards, inputs)
│   │   ├── /calculators        # Calculator components
│   │   ├── /lessons            # Lesson-specific components
│   │   └── /layout             # Layout components (nav, footer)
│   ├── /lib                    # Utility functions and configs
│   │   ├── supabase.ts         # Supabase client setup
│   │   ├── stripe.ts           # Stripe client setup
│   │   ├── anthropic.ts        # Claude API client setup
│   │   ├── prompts.ts          # AI prompt templates
│   │   ├── tax-calculations.ts # UK tax calculation logic
│   │   └── utils.ts            # General helpers
│   └── /types                  # TypeScript type definitions
│       └── index.ts
├── /supabase
│   └── /migrations             # Database migration SQL files
└── /public                     # Static assets
    └── /images
```

---

## DELIVERABLES.md (Create This File on Day 1)

Maintain a living checklist. Update it after every completed task. This is our single source of truth for progress.

```markdown
# DELIVERABLES — AI Money Mentor MVP

## Status Key
- [ ] Not started
- [x] Complete and tested
- [🔄] In progress
- [⏸️] Blocked

---

## Phase 0: Project Setup
- [ ] Initialise Next.js project with TypeScript and Tailwind
- [ ] Set up Git repo + .gitignore (include .env.local)
- [ ] Create .env.example with all required variables
- [ ] Set up Supabase project and connect
- [ ] Create database tables with RLS policies
- [ ] Set up Supabase Auth (email + Google)
- [ ] Verify: can sign up, log in, log out
- [ ] Set up Stripe account (test mode)
- [ ] Create Stripe products (Pro Monthly, Pro Annual)
- [ ] Verify: Stripe test dashboard shows products
- [ ] Set up Anthropic API key
- [ ] Verify: can make a test API call to Claude from a server-side route
- [ ] Deploy to Vercel (even if just a blank page)
- [ ] Verify: live URL loads without errors

## Phase 1: Core Layout & Auth
- [ ] Root layout with navigation bar
- [ ] Homepage with hero section and "Get Your Free Score" CTA
- [ ] Sign up page (email + Google)
- [ ] Log in page
- [ ] Protected route middleware (redirect to login if not authenticated)
- [ ] User settings page (placeholder)
- [ ] Verify: full auth flow works end-to-end on Vercel

## Phase 2: Financial Health Score (Feature 1)
- [ ] Onboarding questionnaire UI (multi-step form)
- [ ] Form validation (all fields)
- [ ] Save financial profile to Supabase
- [ ] Score calculation logic (server-side)
- [ ] AI-powered score breakdown generation (Claude API call)
- [ ] Score results page with 5-category breakdown
- [ ] Shareable score card (OG image or simple share text)
- [ ] "Start your lessons" CTA on results page
- [ ] Verify: complete onboarding → see score → data saved in Supabase

## Phase 3: Weekly Lessons (Feature 2)
- [ ] Lesson generation AI prompt (server-side)
- [ ] Generate and store Week 1 lesson on onboarding completion
- [ ] Lesson list view on dashboard
- [ ] Individual lesson page with content sections
- [ ] Quiz component at end of lesson
- [ ] Mark lesson complete + save quiz score
- [ ] Streak tracking logic
- [ ] Streak display on dashboard
- [ ] Free tier gate (1 lesson/week, show upgrade prompt for more)
- [ ] Verify: complete lesson → quiz → streak updates → next lesson locked for free users

## Phase 4: Interactive Calculators (Feature 3)
- [ ] Take-Home Pay Calculator (UK tax bands 2025/26)
- [ ] Budget Builder (50/30/20 with user's numbers)
- [ ] Emergency Fund Calculator
- [ ] Debt Payoff Calculator (avalanche vs snowball)
- [ ] Pension Projection Calculator
- [ ] Rent vs Buy Calculator
- [ ] Embed calculators within relevant lessons
- [ ] Standalone /calculators page
- [ ] Pro gate on advanced calculators
- [ ] Verify: all calculators produce correct results with test inputs

## Phase 5: Stripe Payments
- [ ] Stripe Checkout integration (Pro Monthly)
- [ ] Stripe Checkout integration (Pro Annual)
- [ ] Stripe webhook handler (checkout.session.completed)
- [ ] Update user subscription_status in Supabase on payment
- [ ] Stripe Customer Portal link (manage/cancel subscription)
- [ ] Handle subscription.updated webhook
- [ ] Handle subscription.deleted webhook (downgrade to free)
- [ ] Handle invoice.payment_failed webhook
- [ ] Free-to-Pro gate working on lessons and calculators
- [ ] Verify: full payment flow in Stripe test mode → user upgraded → features unlocked

## Phase 6: Polish & Legal
- [ ] Privacy policy page
- [ ] Terms of service page
- [ ] Cookie consent banner (if using analytics)
- [ ] "Delete my account" functionality (removes all data)
- [ ] Data export functionality (download profile + lessons as JSON)
- [ ] FCA disclaimer on every lesson and calculator
- [ ] Error handling on all API routes (graceful failures)
- [ ] Loading states on all async operations
- [ ] Empty states (no lessons yet, no score yet)
- [ ] Mobile responsiveness check (all pages)
- [ ] Verify: full user journey works on mobile

## Phase 7: Pre-Launch
- [ ] Set up Vercel production environment variables
- [ ] Switch Stripe to live mode
- [ ] Final end-to-end test on production URL
- [ ] Set up Anthropic spending limit
- [ ] Set up Vercel Analytics (free)
- [ ] Create simple 404 page
- [ ] SEO meta tags on all pages
- [ ] OG image for social sharing
- [ ] Verify: everything works on the live production URL
```

---

## BUILD METHODOLOGY

### Iterative Build-Test-Commit Loop

Follow this exact cycle for every task:

```
1. PLAN    → Tell me what you're about to build (2-3 sentences)
2. BUILD   → Write the code
3. TEST    → Tell me exactly how to test it (step-by-step)
4. VERIFY  → I confirm it works (or report what's broken)
5. FIX     → If broken, fix it. Go back to step 3.
6. COMMIT  → Tell me the exact git command: git add . && git commit -m "descriptive message"
7. UPDATE  → Check off the task in DELIVERABLES.md
8. NEXT    → Move to the next task
```

**Never skip the TEST step.** Every piece of work must be manually verifiable before moving on.

### Session Management

At the START of every new session with Claude:
```
Say: "Read CLAUDE_INSTRUCTIONS.md, PRD.md, and DELIVERABLES.md. 
Tell me: (1) what was last completed, (2) what's next, and (3) your plan for this session."
```

At the END of every session:
```
Say: "Session wrap-up. Update DELIVERABLES.md and CHANGELOG.md with what we completed today. 
Give me the git commit commands for any uncommitted work."
```

### CHANGELOG.md Format

Maintain a running log so you can pick up context between sessions:

```markdown
# CHANGELOG

## Session 5 — 2026-03-20
### Completed
- Stripe Checkout integration (monthly + annual)
- Webhook handler for checkout.session.completed
- User subscription status updates in Supabase

### Decisions Made
- Used Stripe Checkout hosted mode (not embedded) to avoid PCI scope
- Subscription status stored as enum: free | pro_monthly | pro_annual

### Known Issues
- None currently

### Next Session
- Build Stripe Customer Portal integration
- Add free-to-Pro gates on lessons and calculators
```

---

## CODING STANDARDS

### General
- Use TypeScript for everything. No `any` types unless absolutely necessary.
- Use `async/await` everywhere. No `.then()` chains.
- Use early returns to reduce nesting.
- Keep files under 200 lines. If a file gets longer, split it.
- Name files in kebab-case: `tax-calculations.ts` not `taxCalculations.ts`
- Name components in PascalCase: `ScoreCard.tsx`

### Next.js Specific
- Use App Router (not Pages Router).
- Use Server Components by default. Only add "use client" when you need interactivity.
- Use server actions or API routes for all data mutations.
- Never fetch data on the client if you can do it on the server.

### Error Handling
- Every API route must have try/catch with proper error responses.
- Never expose internal error details to the client. Log them server-side, return generic messages client-side.
- Every async operation in the UI needs: loading state, success state, and error state.
- Use toast notifications for user-facing errors, not alerts.

### API Routes Pattern
```typescript
// Standard pattern for all API routes
export async function POST(request: Request) {
  try {
    // 1. Authenticate user
    const supabase = createServerClient();
    const { data: { user }, error: authError } = await supabase.auth.getUser();
    if (authError || !user) {
      return Response.json({ error: "Unauthorised" }, { status: 401 });
    }

    // 2. Validate input
    const body = await request.json();
    // ... validate fields

    // 3. Business logic
    // ... do the thing

    // 4. Return response
    return Response.json({ data: result }, { status: 200 });

  } catch (error) {
    console.error("POST /api/xyz error:", error);
    return Response.json({ error: "Something went wrong" }, { status: 500 });
  }
}
```

### Claude API Calls
- ALWAYS use claude-haiku-4-5 model (cheapest, fast enough for this use case)
- Set max_tokens to 2000 for lessons (prevent runaway costs)
- Always include temperature: 0.7 for educational content (consistent but not robotic)
- Parse the response with error handling — Claude may not always return valid JSON
- Rate limit: maximum 10 API calls per user per day (prevent abuse)

### Supabase
- ALWAYS enable Row Level Security on every table
- Write RLS policies that restrict users to their own data
- Use the Supabase service role key ONLY in server-side code, NEVER on the client
- Use the Supabase anon key on the client (it respects RLS)

### Stripe
- Use Stripe Checkout hosted mode (not custom payment forms)
- ALWAYS verify webhook signatures before processing
- Handle all relevant webhook events (don't just handle success — handle failures too)
- Store stripe_customer_id and stripe_subscription_id in users table
- Test with Stripe CLI locally before deploying

---

## TESTING CHECKLIST (Run Before Every Deploy)

Before deploying to production, manually verify:

```
[ ] Homepage loads without errors
[ ] Can sign up with email
[ ] Can sign up with Google
[ ] Can log in / log out
[ ] Onboarding questionnaire works end to end
[ ] Financial Health Score generates correctly
[ ] Dashboard shows score and lesson list
[ ] Can open and read a lesson
[ ] Calculator inputs work and update in real time
[ ] Quiz submission works and updates streak
[ ] Free user sees upgrade prompts on gated features
[ ] Stripe Checkout opens when clicking upgrade
[ ] Test payment completes successfully
[ ] User status updates to Pro after payment
[ ] Pro features unlock after payment
[ ] Settings page loads and shows subscription status
[ ] Can update financial profile
[ ] Can delete account (data removed from Supabase)
[ ] All pages work on mobile (iPhone SE width: 375px)
[ ] No console errors in browser dev tools
[ ] No exposed API keys in client-side code
```

---

## WHEN SOMETHING BREAKS

Follow this exact process:

1. **Don't panic.** Tell me the exact error message (copy-paste it).
2. **Don't change multiple things at once.** Isolate the problem first.
3. **Check the basics first:**
   - Is the dev server running?
   - Are environment variables set correctly?
   - Is Supabase reachable?
   - Are there TypeScript compilation errors?
4. **Read the error message carefully.** Most errors tell you exactly what's wrong.
5. **Fix the ONE thing that's broken.** Don't refactor or improve other code while debugging.
6. **Test the fix.** Verify the original issue is resolved AND nothing else broke.
7. **Commit the fix.** `git commit -m "fix: description of what was fixed"`

---

## THINGS TO NEVER DO

- Never install a package without telling me why it's needed
- Never use `npm install --force` or `--legacy-peer-deps` as a first resort
- Never delete a file without explaining why
- Never refactor working code unless I specifically ask for it
- Never add features that aren't in the PRD or DELIVERABLES
- Never use localStorage for sensitive data
- Never make Claude API calls from client-side code
- Never store raw passwords (Supabase Auth handles this)
- Never ignore TypeScript errors — fix them properly
- Never use `// @ts-ignore` or `// eslint-disable` without explaining why
