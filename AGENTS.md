# AGENTS.md — Claude Code Instructions
## Quiz Funnel Subscription Platform ("BrainRank")

> Read PRD.md for product requirements, TECH_DESIGN.md for architecture, and myiqwebsitebreakdown.md for the visual/UX reference that all pages should closely match. Read all three before starting any work.

---

## Project Overview

This is a Next.js quiz funnel platform that gates IQ test results behind a $1 trial → recurring subscription via Whop. Users take a free 39-question quiz, then hit a paywall. Payments and affiliates are handled by Whop.

---

## Tech Stack

- **Framework:** Next.js 14+ (App Router, TypeScript)
- **Styling:** Tailwind CSS
- **Database + Auth:** Supabase (Postgres, Supabase Auth, RLS)
- **Payments:** Whop (embedded checkout, webhooks, affiliate tracking)
- **Deployment:** Vercel
- **Puzzle Generation:** Node.js build script → static JSON

---

## Conventions

### Code Style
- TypeScript strict mode
- Functional components only (no class components)
- Use `"use client"` directive only where needed (quiz, timers, interactive elements)
- Server components by default
- Named exports for components, default exports for pages
- Use `@/` path alias for imports from `src/`

### File Naming
- Components: PascalCase (`QuizShell.tsx`)
- Utilities/libs: camelCase (`scoring.ts`)
- Routes: Next.js conventions (`page.tsx`, `route.ts`, `layout.tsx`)

### Component Pattern
```typescript
// Standard component pattern
interface Props {
  // explicit props, no "any"
}

export function ComponentName({ prop1, prop2 }: Props) {
  // hooks at top
  // handlers next
  // return JSX
}
```

### State Management
- React hooks only (useState, useReducer, useContext)
- No Redux or Zustand
- Quiz state lives in `useQuiz` custom hook
- Theme state lives in ThemeProvider context
- Session token stored in cookie (httpOnly for API, readable for client)

### API Routes
- Always validate input
- Always return consistent JSON shape: `{ data, error }`
- Use Supabase service role key for server-side DB operations
- Never expose service role key to client

### Database
- All DB access through Supabase client
- Use RLS policies — never bypass unless using service role intentionally
- Use `uuid_generate_v4()` for all IDs
- Store timestamps as TIMESTAMPTZ

---

## Build Sequence

Build in this exact order. Each phase should be fully working before moving to the next.

### Phase 1: Foundation
```
1. npx create-next-app@latest brainrank --typescript --tailwind --eslint --app --src-dir
2. Install: @supabase/supabase-js @supabase/ssr
3. Create src/lib/supabase/client.ts (browser client)
4. Create src/lib/supabase/server.ts (server client)
5. Create supabase/migrations/001_initial_schema.sql (copy from TECH_DESIGN.md Section 3)
6. Create src/app/layout.tsx with:
   - Inter font from next/font/google
   - Tailwind base styles
   - Navbar and Footer components
7. Create src/components/shared/Navbar.tsx
   - Logo left, "Log In" + "Start Test" right
8. Create src/components/shared/Footer.tsx
   - 4-column layout matching PRD Section 5.2
9. Create src/types/ (quiz.ts, user.ts, theme.ts, whop.ts)
```

### Phase 2: Landing Page
```
10. Build src/app/page.tsx (landing page)
    - Import and compose all landing sections
11. Build each landing section in src/components/landing/:
    - Hero.tsx (headline, CTA, social proof strip with avatars + counter)
    - HowItWorks.tsx (3-step flow)
    - AvailableTests.tsx (4-card grid)
    - BoostAbilities.tsx (3 feature blocks)
    - Testimonials.tsx (carousel of 3 cards)
    - PressLogos.tsx (scrolling marquee)
    - PricingCards.tsx (2 tier cards)
    - FAQ.tsx (6-item accordion)
12. Build src/app/start/page.tsx
    - Heading, 3 instruction bullets, gender selector
    - Gender click → navigate to /quiz
13. Build src/app/[slug]/page.tsx (affiliate landing)
    - Load theme from DB by slug
    - Pass theme to same landing components
    - Set affiliate cookie
```

### Phase 3: Quiz Engine
```
14. Create scripts/generate-puzzles.ts
    - Generate 40 visual matrix puzzles across 8 pattern categories
    - 5 puzzles per category, difficulty 1-5
    - Each puzzle: 8 grid SVGs + correct answer SVG + 5 distractor SVGs
    - Also include text logic and number sequence questions
    - Output to public/puzzles/bank.json
15. Run the script: npx ts-node scripts/generate-puzzles.ts
16. Create src/lib/quiz/questions.ts
    - Load bank.json
    - randomizeQuestionSet(): returns 39-item sequence per PRD Section 6.2
17. Create src/lib/quiz/scoring.ts
    - calculateScores() per TECH_DESIGN.md Section 5.3
18. Create src/hooks/useQuiz.ts
    - Full quiz state management
    - Track current question, answers, timing
    - Handle navigation (next, back, skip)
19. Create src/hooks/useTimer.ts
    - Count-up timer for quiz
20. Build quiz components in src/components/quiz/:
    - QuizShell.tsx (header with logo + timer, progress bar, nav footer)
    - LikertQuestion.tsx (5 color-graded bars: green→yellow→pink)
    - TextQuestion.tsx (5 mint-green full-width buttons)
    - MatrixQuestion.tsx (grid on left with blue "?" box, 2×3 answer grid on right)
    - InterstitialScreen.tsx (illustration, bold stat, continue button)
    - DemographicQuestion.tsx (mint-green buttons, "Get My Results" on Q39)
    - ProgressBar.tsx (teal line at top)
    - QuizTimer.tsx (top-right, counts up MM:SS)
21. Build src/app/quiz/page.tsx ("use client")
    - Initialize useQuiz hook
    - Render correct component based on current question type
    - Slide animation between questions
22. Create API routes:
    - src/app/api/quiz/start/route.ts (POST: create session, return question IDs)
    - src/app/api/quiz/answer/route.ts (POST: store answer)
    - src/app/api/quiz/complete/route.ts (POST: calculate scores, return summary)
```

### Phase 4: Post-Quiz Funnel
```
23. Build src/app/calculating/page.tsx (but first show social proof):
    - Social proof screen: "20 Million+ people" + testimonial + counter + Continue
    - On Continue → show calculation animation
24. Build src/components/funnel/CalculationScreen.tsx
    - Animated progress bar (0→100% over 35-40 seconds)
    - 5 checkboxes animate sequentially
    - Background blurs when modals appear
25. Build src/components/funnel/WarningModal.tsx
    - Red "WARNING" header, lock icon, "I UNDERSTAND" button
    - Appears at ~20% progress
26. Build src/components/funnel/MicroQuestionModal.tsx
    - Sparkle icon, binary question, two buttons
    - "Do you like solving puzzles?" at ~50%
    - "Numbers or words?" at ~80%
    - Store answers in session
27. After 100% → redirect to /email
28. Build src/app/email/page.tsx
    - "Discover Your IQ Potential!" heading
    - Results card with icons: "YOUR RESULTS ARE READY! Calculated: [date]"
    - Email input + terms checkbox + "See My Results" button
    - 3 stat teasers (completion time, percentile, strongest skill) from quiz session
29. Create src/app/api/email/capture/route.ts
    - Store email in email_captures table
    - Link to quiz session
    - After capture → redirect to /results
30. Build src/app/results/page.tsx (THE PAYWALL)
31. Build src/components/funnel/SocialProofBanner.tsx
    - Fixed top bar rotating "[Name] Just Bought [his/her] IQ Score! [Flag] IQ [score]"
    - New notification every 3-5 seconds with slide animation
32. Build src/components/funnel/CountdownTimer.tsx
    - Starts at 7:00, stored in sessionStorage
    - Turns red below 2:00
    - Resets to 2:00 if it hits 0:00
33. Build src/components/funnel/PaywallHero.tsx
    - "Congratulations! Your Score Is Ready!"
    - Three comparison cards (IQ 113 | You IQ ??? | IQ 160)
    - "Get My IQ Score Now" CTA
34. Build src/components/funnel/PaymentSection.tsx
    - Left: trust column (methodology, press logos, test count)
    - Right: value props + trial terms + promo code display + payment buttons
35. Build src/components/funnel/BlurredReport.tsx
    - First paragraph visible
    - Rest blurred with lock icon overlay: "To read the full report, you need full access"
36. Build src/components/funnel/BenefitBoxes.tsx
    - "How you'll benefit" + "Learn How To" side by side
37. Add FAQ accordion at bottom of paywall
38. Add sticky "Get My IQ Score Now" CTA fixed to bottom of viewport
```

### Phase 5: Payment & Dashboard
```
39. Create src/lib/whop/client.ts (Whop API client)
40. Create src/lib/whop/checkout.ts (create checkout session)
41. Create src/lib/whop/webhooks.ts (verify signature, parse events)
42. Wire payment buttons on /results to trigger Whop checkout
    - Pass session_id in metadata
    - Pass affiliate_id from cookie
43. Create src/app/api/webhooks/whop/route.ts
    - Verify signature
    - Log event to whop_events
    - Handle payment.succeeded → create user, link session
    - Handle membership.activated / deactivated → update profile
44. Create src/lib/supabase/middleware.ts
    - Protect /dashboard/* routes
    - Check auth session
    - Check subscription status
45. Build src/app/sign-in/page.tsx
    - Email input → magic link
    - Google / Apple OAuth buttons
    - "Don't have account? Start a quiz" link
46. Build src/app/dashboard/layout.tsx
    - Auth-gated layout
    - Dashboard navigation sidebar/tabs
47. Build src/app/dashboard/page.tsx
    - IQ score display (large number)
    - Category breakdown (Memory, Speed, Reaction, Concentration, Logic)
    - Percentile ranking
    - Color-coded score cards
48. Build src/app/dashboard/certificate/page.tsx
    - Branded IQ certificate
    - Download button (generate as image/PDF client-side)
49. Build src/app/dashboard/training/page.tsx
    - Placeholder cards for brain training games
    - "Coming Soon" for unreleased features
```

### Phase 6: Polish
```
50. Add page transitions (slide animations between quiz questions)
51. Add answer selection feedback (highlight/pulse)
52. Mobile responsiveness pass on ALL pages
53. SEO: meta tags, OG images for each page
54. Create legal pages:
    - src/app/privacy/page.tsx
    - src/app/terms/page.tsx
    - src/app/cookie/page.tsx
55. Create src/app/help/page.tsx (help center)
56. Create src/app/pricing/page.tsx (full tier comparison)
57. Loading states and error boundaries
58. 404 page
59. Favicon and app icons
```

---

## Critical Implementation Notes

### Quiz Flow Data Persistence
The quiz session must survive page navigations without auth. Use this strategy:
1. Generate `session_token` (UUID) on `/start` gender selection
2. Store in a cookie: `brainrank_session=<token>` (7 day expiry)
3. All API routes read this cookie to find the session
4. After payment, the session gets linked to the auth user

### Visual Matrix Rendering
- Puzzle SVGs are stored as string data in bank.json
- Render using `dangerouslySetInnerHTML` inside sized containers
- The "?" cell uses a blue-bordered box with a large blue "?" character
- Answer grid is 2 columns × 3 rows on light gray card backgrounds

### Social Proof Numbers
- "tests taken today" = base number (15000-20000) + random daily offset + time-of-day factor
- "average IQ score" = always between 105-115
- Never use real user data for the rotating notification bar — always generated

### Paywall Promo Code
- The promo code is always "auto-applied" — not a real code
- Display: "[BRAND]-85 Applied — You save 85%"
- Show crossed-out anchor price ($6.99) → actual price ($1.00)
- This is purely visual — Whop handles the actual $1.00 pricing

### Whop Checkout Flow
- When user clicks a payment button, create a Whop checkout session server-side
- Redirect user to Whop's checkout page OR embed it in an iframe
- After successful payment, Whop redirects back to our callback URL
- Webhook fires asynchronously to confirm and provision access

### Email Capture Timing
- Email is captured BEFORE payment, at the /email page
- This means even users who don't pay are added to the email list
- The email is the primary asset — even non-converters have value

---

## Do NOT

- Do not use Redux, Zustand, or any state management library
- Do not use any CSS-in-JS (styled-components, emotion) — Tailwind only
- Do not use class components
- Do not hardcode colors — use Tailwind theme + CSS variables for reskinning
- Do not make real API calls in the puzzle generation script — it runs offline
- Do not store payment info — Whop handles all payment processing
- Do not create a real-time procedural puzzle generator — use the pre-generated bank
- Do not skip the entertainment disclaimer on any page that shows IQ scores
