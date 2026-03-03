# Technical Design Document
## Quiz Funnel Subscription Platform — "BrainRank"

**Version:** 1.0
**Date:** March 3, 2026
**Status:** Pre-Development
**Companion:** PRD.md

---

## 1. Architecture Overview

### 1.1 System Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        VERCEL (Hosting)                         │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────────┐  │
│  │  Next.js App │  │  API Routes  │  │  Edge Functions       │  │
│  │  (App Router)│  │  /api/*      │  │  (geo, theme lookup)  │  │
│  └──────┬───────┘  └──────┬───────┘  └───────────┬───────────┘  │
│         │                 │                      │              │
└─────────┼─────────────────┼──────────────────────┼──────────────┘
          │                 │                      │
          ▼                 ▼                      ▼
┌──────────────────┐ ┌──────────────┐  ┌─────────────────────┐
│   Supabase       │ │   Whop API   │  │   Static Assets     │
│  ┌────────────┐  │ │              │  │  /public/puzzles/   │
│  │ Postgres   │  │ │  - Checkout  │  │  /public/themes/    │
│  │ Auth       │  │ │  - Members   │  │  /public/images/    │
│  │ Realtime   │  │ │  - Webhooks  │  └─────────────────────┘
│  │ Storage    │  │ │  - Payments  │
│  └────────────┘  │ │  - Affiliates│
└──────────────────┘ └──────────────┘
```

### 1.2 Key Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Framework | Next.js 14+ App Router | SSR for SEO on landing/blog, client-side for quiz interactivity |
| Database | Supabase (Postgres) | Free tier, built-in auth, real-time, row-level security |
| Auth | Supabase Auth (magic link + OAuth) | Passwordless by default, Google/Apple OAuth, zero-friction |
| Payments | Whop embedded checkout | Affiliate tracking, subscription management, dispute protection |
| Styling | Tailwind CSS | Rapid development, responsive by default |
| Deployment | Vercel | Instant deploys, edge functions, image optimization |
| Puzzle content | 40 pre-generated SVG puzzles via build script | Stored as static JSON, no runtime generation needed |

---

## 2. Project Structure

```
brainrank/
├── public/
│   ├── puzzles/                    # Generated puzzle SVGs and configs
│   │   └── bank.json              # Full question bank (40 visual + text questions)
│   ├── themes/                     # Affiliate theme assets
│   │   └── default/
│   │       └── logo.svg
│   └── images/                     # Static images (avatars, illustrations, press logos)
│       ├── avatars/
│       ├── illustrations/
│       └── press/
│
├── src/
│   ├── app/                        # Next.js App Router
│   │   ├── layout.tsx              # Root layout (global nav, footer, fonts)
│   │   ├── page.tsx                # Landing page (/)
│   │   ├── start/
│   │   │   └── page.tsx            # Start test page (/start)
│   │   ├── quiz/
│   │   │   └── page.tsx            # Quiz interface (/quiz) — client component
│   │   ├── calculating/
│   │   │   └── page.tsx            # Fake calculation screen (/calculating)
│   │   ├── email/
│   │   │   └── page.tsx            # Email capture (/email)
│   │   ├── results/
│   │   │   └── page.tsx            # Paywall/checkout (/results)
│   │   ├── dashboard/
│   │   │   ├── layout.tsx          # Dashboard layout (auth-gated)
│   │   │   ├── page.tsx            # Main dashboard (/dashboard)
│   │   │   ├── certificate/
│   │   │   │   └── page.tsx        # IQ certificate (/dashboard/certificate)
│   │   │   └── training/
│   │   │       └── page.tsx        # Brain training (/dashboard/training)
│   │   ├── sign-in/
│   │   │   └── page.tsx            # Sign-in page (/sign-in)
│   │   ├── pricing/
│   │   │   └── page.tsx            # Pricing page (/pricing)
│   │   ├── help/
│   │   │   └── page.tsx            # Help center (/help)
│   │   ├── blog/
│   │   │   └── page.tsx            # Blog listing (/blog)
│   │   ├── [slug]/
│   │   │   └── page.tsx            # Affiliate-branded landing pages (/brainy-dan)
│   │   └── api/
│   │       ├── quiz/
│   │       │   ├── start/route.ts      # POST: Create quiz session
│   │       │   ├── answer/route.ts     # POST: Submit answer
│   │       │   └── complete/route.ts   # POST: Finalize quiz, compute scores
│   │       ├── email/
│   │       │   └── capture/route.ts    # POST: Store email
│   │       ├── auth/
│   │       │   ├── magic-link/route.ts # POST: Send magic link
│   │       │   └── callback/route.ts   # GET: Verify magic link
│   │       ├── webhooks/
│   │       │   └── whop/route.ts       # POST: Whop webhook handler
│   │       └── theme/
│   │           └── [slug]/route.ts     # GET: Fetch affiliate theme config
│   │
│   ├── components/
│   │   ├── landing/                # Landing page sections
│   │   │   ├── Hero.tsx
│   │   │   ├── HowItWorks.tsx
│   │   │   ├── AvailableTests.tsx
│   │   │   ├── BoostAbilities.tsx
│   │   │   ├── Testimonials.tsx
│   │   │   ├── PricingCards.tsx
│   │   │   ├── FAQ.tsx
│   │   │   └── PressLogos.tsx
│   │   ├── quiz/                   # Quiz components
│   │   │   ├── QuizShell.tsx           # Layout: header, progress, nav, timer
│   │   │   ├── LikertQuestion.tsx      # Likert scale (green→pink bars)
│   │   │   ├── TextQuestion.tsx        # Text-based MC (mint-green buttons)
│   │   │   ├── MatrixQuestion.tsx      # Visual matrix (grid left, 2×3 answers right)
│   │   │   ├── InterstitialScreen.tsx  # Motivational break screen
│   │   │   ├── DemographicQuestion.tsx # Age/education questions
│   │   │   ├── ProgressBar.tsx         # Teal top progress line
│   │   │   └── QuizTimer.tsx           # Top-right counting timer
│   │   ├── funnel/                 # Post-quiz conversion flow
│   │   │   ├── SocialProofScreen.tsx   # "20 million people" screen
│   │   │   ├── CalculationScreen.tsx   # Fake progress + modals
│   │   │   ├── WarningModal.tsx        # "WARNING" modal
│   │   │   ├── MicroQuestionModal.tsx  # "Do you like puzzles?" modal
│   │   │   ├── EmailCaptureForm.tsx    # Email + terms + stats teasers
│   │   │   ├── PaywallHero.tsx         # Comparison cards + CTA
│   │   │   ├── PaymentSection.tsx      # Trust + Whop checkout
│   │   │   ├── BlurredReport.tsx       # Teaser report with lock overlay
│   │   │   ├── CountdownTimer.tsx      # Urgency timer
│   │   │   ├── SocialProofBanner.tsx   # Rotating "[Name] Just Bought..."
│   │   │   └── BenefitBoxes.tsx        # "How you'll benefit" / "Learn How To"
│   │   ├── dashboard/              # Dashboard components
│   │   │   ├── ScoreCard.tsx
│   │   │   ├── CategoryBreakdown.tsx
│   │   │   ├── Certificate.tsx
│   │   │   └── TrainingCard.tsx
│   │   └── shared/                 # Shared/global components
│   │       ├── Navbar.tsx
│   │       ├── Footer.tsx
│   │       ├── TestimonialCard.tsx
│   │       ├── AnswerButton.tsx
│   │       └── ThemeProvider.tsx
│   │
│   ├── lib/
│   │   ├── supabase/
│   │   │   ├── client.ts           # Browser Supabase client
│   │   │   ├── server.ts           # Server Supabase client
│   │   │   └── middleware.ts       # Auth middleware for protected routes
│   │   ├── whop/
│   │   │   ├── client.ts           # Whop API client
│   │   │   ├── checkout.ts         # Checkout session creation
│   │   │   └── webhooks.ts         # Webhook verification + handlers
│   │   ├── quiz/
│   │   │   ├── scoring.ts          # Score calculation algorithm
│   │   │   ├── questions.ts        # Question bank loader + randomizer
│   │   │   └── session.ts          # Quiz session management
│   │   ├── themes/
│   │   │   ├── registry.ts         # Theme config registry
│   │   │   └── default.ts          # Default theme config
│   │   └── utils/
│   │       ├── geo.ts              # Geolocation helpers (country, flag)
│   │       ├── social-proof.ts     # Random name/score/country generators
│   │       └── constants.ts        # App-wide constants
│   │
│   ├── hooks/
│   │   ├── useQuiz.ts              # Quiz state management hook
│   │   ├── useTimer.ts             # Timer hook (count up)
│   │   ├── useCountdown.ts         # Countdown timer hook
│   │   └── useTheme.ts             # Theme context hook
│   │
│   └── types/
│       ├── quiz.ts                 # Quiz-related types
│       ├── user.ts                 # User types
│       ├── theme.ts                # Theme config types
│       └── whop.ts                 # Whop API types
│
├── scripts/
│   └── generate-puzzles.ts         # Build script: generates 40 SVG puzzles → public/puzzles/
│
├── supabase/
│   └── migrations/
│       └── 001_initial_schema.sql  # Database schema
│
├── AGENTS.md                       # Claude Code instructions
├── PRD.md                          # Product requirements
├── TECH_DESIGN.md                  # This document
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 3. Database Schema

### 3.1 SQL Migration

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- ============================================
-- USERS (extends Supabase auth.users)
-- ============================================
CREATE TABLE public.profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    email TEXT NOT NULL,
    gender TEXT CHECK (gender IN ('male', 'female')),
    age_range TEXT CHECK (age_range IN ('under_18', '18-29', '30-44', '45-60', '61+')),
    education_level TEXT,
    geo_country TEXT,
    geo_city TEXT,
    whop_membership_id TEXT,
    subscription_tier TEXT CHECK (subscription_tier IN ('standard', 'premium')),
    subscription_status TEXT CHECK (subscription_status IN ('trial', 'active', 'cancelled', 'expired')) DEFAULT 'trial',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- ============================================
-- QUIZ SESSIONS
-- ============================================
CREATE TABLE public.quiz_sessions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    session_token TEXT UNIQUE NOT NULL,
    user_id UUID REFERENCES public.profiles(id),
    quiz_type TEXT NOT NULL DEFAULT 'iq' CHECK (quiz_type IN ('iq', 'personality', 'love_style')),
    gender TEXT,
    started_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ,
    total_time_seconds INTEGER,
    question_order JSONB NOT NULL,              -- Array of question IDs in order shown
    answers JSONB DEFAULT '[]'::jsonb,          -- Array of {question_id, answer, time_ms, correct}
    raw_score INTEGER,
    iq_score INTEGER,
    percentile INTEGER,
    category_scores JSONB,                      -- {memory, speed, reaction, concentration, logic}
    strongest_skill TEXT,
    weakest_skill TEXT,
    micro_answers JSONB DEFAULT '{}'::jsonb,    -- {likes_puzzles: bool, numbers_or_words: string}
    email_captured BOOLEAN DEFAULT FALSE,
    payment_completed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- ============================================
-- EMAIL CAPTURES (pre-auth, pre-payment)
-- ============================================
CREATE TABLE public.email_captures (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email TEXT NOT NULL,
    session_id UUID REFERENCES public.quiz_sessions(id),
    terms_accepted BOOLEAN DEFAULT FALSE,
    geo_country TEXT,
    source_affiliate TEXT,                      -- Affiliate slug that referred this user
    converted_to_payment BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index for email lookups and dedup
CREATE INDEX idx_email_captures_email ON public.email_captures(email);

-- ============================================
-- AFFILIATE THEMES
-- ============================================
CREATE TABLE public.affiliate_themes (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    slug TEXT UNIQUE NOT NULL,                  -- URL slug: /brainy-dan
    whop_affiliate_id TEXT,
    brand_name TEXT NOT NULL,
    logo_url TEXT,
    colors JSONB DEFAULT '{"primary": "#1a1a2e", "accent": "#16c79a", "cta": "#0d7377"}'::jsonb,
    hero_headline TEXT,
    hero_subheadline TEXT,
    hero_cta_text TEXT,
    social_platform TEXT,
    social_handle TEXT,
    active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- ============================================
-- WHOP EVENTS LOG (webhook audit trail)
-- ============================================
CREATE TABLE public.whop_events (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    event_type TEXT NOT NULL,                   -- payment.succeeded, membership.activated, etc.
    whop_event_id TEXT UNIQUE,
    payload JSONB NOT NULL,
    processed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- ============================================
-- ROW LEVEL SECURITY
-- ============================================
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.quiz_sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.email_captures ENABLE ROW LEVEL SECURITY;

-- Users can read/update their own profile
CREATE POLICY "Users can view own profile" ON public.profiles
    FOR SELECT USING (auth.uid() = id);
CREATE POLICY "Users can update own profile" ON public.profiles
    FOR UPDATE USING (auth.uid() = id);

-- Quiz sessions: public insert (pre-auth), owner reads
CREATE POLICY "Anyone can create quiz sessions" ON public.quiz_sessions
    FOR INSERT WITH CHECK (true);
CREATE POLICY "Session owner or token holder can read" ON public.quiz_sessions
    FOR SELECT USING (
        user_id = auth.uid()
        OR session_token = current_setting('app.session_token', true)
    );
CREATE POLICY "Anyone can update quiz sessions" ON public.quiz_sessions
    FOR UPDATE USING (true);

-- Email captures: server-side only (no RLS needed, use service role key)
-- Affiliate themes: public read
CREATE POLICY "Anyone can read themes" ON public.affiliate_themes
    FOR SELECT USING (active = true);
```

### 3.2 Key Relationships

```
auth.users (Supabase managed)
    │
    └──→ profiles (1:1, extends auth user with app data)
            │
            └──→ quiz_sessions (1:many, user can take multiple quizzes)

quiz_sessions
    │
    └──→ email_captures (1:1, email captured after quiz completion)

affiliate_themes (standalone, loaded by URL slug)
```

---

## 4. Authentication Flow

### 4.1 Pre-Auth (Quiz Taking)

Users take the quiz **without any authentication**. A `session_token` (UUID) is generated client-side when the quiz starts and stored in a cookie/localStorage. This token is used to:
- Track quiz progress across page navigations
- Associate answers with a session
- Link the session to an email at capture time
- Link the session to a user at payment time

### 4.2 Email Capture

At the `/email` page, the email is stored in `email_captures` and linked to the `quiz_session` via `session_id`. No Supabase auth account is created yet.

### 4.3 Payment & Account Creation

When the user completes payment via Whop:
1. Whop webhook fires `payment.succeeded`
2. Our webhook handler:
   a. Creates a Supabase auth user with the captured email (sends magic link for first login)
   b. Creates a `profiles` row
   c. Links the `quiz_session` to the new `user_id`
   d. Sets `subscription_status` and `whop_membership_id`
3. User is redirected to `/dashboard` with a session

### 4.4 Return Login

- Magic link: Enter email → receive link → click → authenticated
- OAuth: "Sign in with Google" / "Sign in with Apple"
- Supabase handles session management, refresh tokens, etc.

---

## 5. Quiz Engine Implementation

### 5.1 Question Bank Structure

All questions stored in `/public/puzzles/bank.json`:

```typescript
interface QuestionBank {
  likert: LikertQuestion[];           // 5-8 questions
  textLogic: TextLogicQuestion[];     // 10-15 questions
  numberSequence: NumberSequenceQuestion[];  // 10-15 questions
  visualMatrix: VisualMatrixQuestion[];     // 40 questions (generated)
  interstitials: InterstitialConfig[];      // 2-3 configs
  demographics: DemographicQuestion[];      // 2-3 questions
}

interface VisualMatrixQuestion {
  id: string;
  difficulty: 1 | 2 | 3 | 4 | 5;
  category: 'memory' | 'speed' | 'reaction' | 'concentration' | 'logic';
  patternType: string;              // e.g., "count_progression", "rotation", "fill_cycle"
  grid: string[];                   // 8 SVG strings for the 8 visible cells
  missingIndex: number;             // Which cell is the "?" (always 8 = bottom-right)
  correctAnswer: string;            // SVG string for correct answer
  distractors: string[];            // 5 SVG strings for wrong answers
}
```

### 5.2 Session Flow (Client-Side)

```typescript
// useQuiz.ts — Core quiz state management hook

interface QuizState {
  sessionToken: string;
  currentIndex: number;             // 0-38 (including interstitials)
  questions: QuizQuestion[];        // 39 items in sequence
  answers: Map<string, Answer>;     // questionId → answer
  startTime: number;                // Unix timestamp
  questionStartTime: number;        // Per-question timer
}

// On quiz start:
// 1. Generate session_token (UUID)
// 2. POST /api/quiz/start → creates DB session, returns randomized question IDs
// 3. Load questions from bank.json by ID
// 4. Render first question

// On answer:
// 1. Record answer + time_ms in local state
// 2. POST /api/quiz/answer → persists to DB (fire-and-forget, non-blocking)
// 3. Advance to next question with slide animation

// On complete (Q39 "Get My Results"):
// 1. POST /api/quiz/complete → server calculates scores, returns session summary
// 2. Navigate to /calculating (social proof screen first)
```

### 5.3 Scoring Algorithm

```typescript
// lib/quiz/scoring.ts

function calculateScores(session: QuizSession): ScoreResult {
  const scoredQuestions = session.answers.filter(a =>
    a.type === 'text_logic' || a.type === 'number_sequence' || a.type === 'visual_matrix'
  );

  // 1. Raw score: correct answers weighted by difficulty
  const rawScore = scoredQuestions.reduce((sum, a) => {
    if (!a.correct) return sum;
    const difficultyWeight = { 1: 1, 2: 1.5, 3: 2, 4: 2.5, 5: 3 };
    return sum + difficultyWeight[a.difficulty];
  }, 0);

  const maxPossible = scoredQuestions.reduce((sum, a) => {
    const difficultyWeight = { 1: 1, 2: 1.5, 3: 2, 4: 2.5, 5: 3 };
    return sum + difficultyWeight[a.difficulty];
  }, 0);

  // 2. Normalize to 0-1 range
  const normalized = rawScore / maxPossible;

  // 3. Map to IQ bell curve (mean 100, SD 15)
  // Shift distribution to cluster 95-125 (flattering but believable)
  const iqScore = Math.round(85 + (normalized * 50));
  // Clamp to 75-145 range
  const clampedIQ = Math.min(145, Math.max(75, iqScore));

  // 4. Speed bonus: fast completers get +2 to +5
  const avgTimePerQuestion = session.total_time_seconds / scoredQuestions.length;
  const speedBonus = avgTimePerQuestion < 8 ? 5 : avgTimePerQuestion < 12 ? 3 : avgTimePerQuestion < 16 ? 1 : 0;

  const finalIQ = Math.min(145, clampedIQ + speedBonus);

  // 5. Category scores (each 0-100)
  const categories = computeCategoryScores(scoredQuestions);

  // 6. Percentile (from IQ score using normal distribution)
  const percentile = iqToPercentile(finalIQ);

  return {
    rawScore,
    iqScore: finalIQ,
    percentile,
    categoryScores: categories,
    strongestSkill: getStrongest(categories),
    weakestSkill: getWeakest(categories),
  };
}
```

### 5.4 Puzzle Generation Script

```typescript
// scripts/generate-puzzles.ts
// Run once: npx ts-node scripts/generate-puzzles.ts
// Outputs: public/puzzles/bank.json

// Pattern categories (5 puzzles each = 40 total):
// 1. Count progression (shapes increase/decrease per row)
// 2. Rotation (shape rotates N degrees per cell)
// 3. Size scaling (shapes grow/shrink)
// 4. Fill cycling (black → white → striped)
// 5. Shape morphing (circle → square → triangle)
// 6. Grid density (lines increase creating denser grids)
// 7. Position shift (element moves within cell)
// 8. Multi-variable (shape + fill + size combined)

// Each puzzle:
// 1. Select a pattern rule
// 2. Select SVG primitives (circles, rects, lines, paths, polygons)
// 3. Generate 8 cells following the rule
// 4. Compute correct 9th cell
// 5. Generate 5 distractors (apply wrong rules, wrong attributes)
// 6. Assign difficulty (1-5) based on pattern complexity
// 7. Assign category (memory/speed/reaction/concentration/logic)
// 8. Export as SVG strings in JSON
```

---

## 6. Whop Integration

### 6.1 Setup (One-Time)

1. Create Whop company account
2. Create a Product ("BrainRank IQ Test")
3. Create Plans:
   - Plan A: $1.00 trial (7 days) → $9.99/week (Standard)
   - Plan B: $1.00 trial (7 days) → $29.99/month (Premium)
4. Create Checkout Configuration for embedded checkout
5. Set up webhook endpoint → `https://yourdomain.com/api/webhooks/whop`
6. Generate API key for server-side calls

### 6.2 Embedded Checkout on Paywall

```typescript
// On the /results paywall page:
// 1. Create a checkout session via Whop API (server-side)
// 2. Pass the checkout URL to an iframe or redirect
// 3. Include affiliate_id from URL params (?a=xxx) for attribution

// Whop checkout handles:
// - Payment collection (PayPal, Card, Google Pay, etc.)
// - Subscription creation
// - Trial period management
// - Affiliate commission attribution
```

### 6.3 Webhook Handler

```typescript
// api/webhooks/whop/route.ts

export async function POST(req: Request) {
  const payload = await req.json();
  const signature = req.headers.get('whop-signature');

  // 1. Verify webhook signature
  if (!verifyWhopSignature(payload, signature)) {
    return Response.json({ error: 'Invalid signature' }, { status: 401 });
  }

  // 2. Log event
  await supabase.from('whop_events').insert({
    event_type: payload.event,
    whop_event_id: payload.id,
    payload: payload,
  });

  // 3. Handle event
  switch (payload.event) {
    case 'payment.succeeded':
      await handlePaymentSuccess(payload);
      break;
    case 'membership.activated':
      await handleMembershipActivated(payload);
      break;
    case 'membership.deactivated':
      await handleMembershipDeactivated(payload);
      break;
  }

  return Response.json({ received: true });
}

async function handlePaymentSuccess(payload) {
  const email = payload.data.user.email;
  const sessionId = payload.data.metadata?.session_id;

  // Create Supabase auth user if not exists
  const { data: user } = await supabaseAdmin.auth.admin.createUser({
    email,
    email_confirm: true,
  });

  // Create/update profile
  await supabaseAdmin.from('profiles').upsert({
    id: user.user.id,
    email,
    whop_membership_id: payload.data.membership_id,
    subscription_status: 'trial',
    subscription_tier: payload.data.plan_id === 'plan_standard' ? 'standard' : 'premium',
  });

  // Link quiz session
  if (sessionId) {
    await supabaseAdmin.from('quiz_sessions').update({
      user_id: user.user.id,
      payment_completed: true,
    }).eq('id', sessionId);
  }
}
```

### 6.4 Access Gating

```typescript
// lib/supabase/middleware.ts
// Protects /dashboard/* routes

export async function middleware(req: NextRequest) {
  const supabase = createMiddlewareClient({ req });
  const { data: { session } } = await supabase.auth.getSession();

  if (!session) {
    return NextResponse.redirect(new URL('/sign-in', req.url));
  }

  // Check Whop membership status
  const { data: profile } = await supabase
    .from('profiles')
    .select('subscription_status')
    .eq('id', session.user.id)
    .single();

  if (!profile || !['trial', 'active'].includes(profile.subscription_status)) {
    return NextResponse.redirect(new URL('/results', req.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*'],
};
```

---

## 7. Key Page Implementations

### 7.1 Quiz Page (`/quiz`) — Client Component

The quiz is a fully client-side component. No SSR needed. State managed via `useQuiz` hook.

**Rendering logic:**
```typescript
function QuizPage() {
  const quiz = useQuiz();
  const current = quiz.questions[quiz.currentIndex];

  switch (current.type) {
    case 'likert':
      return <LikertQuestion question={current} onAnswer={quiz.submitAnswer} />;
    case 'text_logic':
    case 'number_sequence':
      return <TextQuestion question={current} onAnswer={quiz.submitAnswer} />;
    case 'visual_matrix':
      return <MatrixQuestion question={current} onAnswer={quiz.submitAnswer} />;
    case 'interstitial':
      return <InterstitialScreen config={current} onContinue={quiz.advance} />;
    case 'demographic':
      return <DemographicQuestion question={current} onAnswer={quiz.submitAnswer}
              isLast={quiz.currentIndex === quiz.questions.length - 1} />;
  }
}
```

### 7.2 Calculation Screen (`/calculating`)

Entirely client-side animation, no server calls:

```
Timeline (30-45 seconds):
0s      → Progress bar starts filling
~5s     → ☑ Memory checks off
~10s    → ☑ Speed checks off
~12s    → WARNING modal appears (background blurs)
         → User taps "I UNDERSTAND" → modal closes
~15s    → ☑ Reaction checks off
~20s    → "Do you like puzzles?" modal appears
         → User taps Yes/No → stored in session → modal closes
~25s    → ☑ Concentration checks off
~30s    → "Numbers or words?" modal appears
         → User taps → stored → modal closes
~35s    → ☑ Logic checks off
~40s    → Progress hits 100%
~42s    → Auto-redirect to /email
```

### 7.3 Paywall Page (`/results`)

**Social proof notification bar** — cycles through randomly generated names/countries/scores:

```typescript
const NAMES = ['Noah', 'Sophia', 'Carlos', 'Guadalupe', 'Emma', 'James', ...];
const COUNTRIES = [
  { name: 'United States', flag: '🇺🇸' },
  { name: 'Mexico', flag: '🇲🇽' },
  { name: 'United Kingdom', flag: '🇬🇧' },
  ...
];

function generateNotification() {
  const name = NAMES[Math.floor(Math.random() * NAMES.length)];
  const country = COUNTRIES[Math.floor(Math.random() * COUNTRIES.length)];
  const score = Math.floor(Math.random() * 40) + 80; // 80-120
  const gender = Math.random() > 0.5 ? 'his' : 'her';
  return `${name} Just Bought ${gender} IQ Score! ${country.flag} IQ ${score}`;
}
```

**Countdown timer:** Starts at 7:00, counts down. Stored in sessionStorage so refreshing doesn't reset it. If it reaches 0:00, it resets to 2:00 (never actually expires).

**Whop checkout integration:** Payment buttons trigger Whop's embedded checkout flow, passing:
- `plan_id` (standard or premium)
- `affiliate_id` (from URL param or cookie)
- `metadata.session_id` (to link quiz session after payment)

---

## 8. Affiliate Theme System

### 8.1 How It Works

1. Creator signs up as affiliate via Whop
2. Admin creates a row in `affiliate_themes` with their slug, branding, and copy
3. Creator shares `https://brainrank.com/brainy-dan` (or whatever their slug is)
4. The `[slug]/page.tsx` dynamic route:
   a. Looks up the theme from DB
   b. Passes theme config to the same landing page components
   c. Sets a cookie with `affiliate_id` for checkout attribution
5. The rest of the funnel uses the default theme but the affiliate cookie persists

### 8.2 Theme Config Shape

```typescript
interface ThemeConfig {
  slug: string;
  brandName: string;
  logoUrl: string;
  colors: {
    primary: string;    // Background/text
    accent: string;     // Highlights
    cta: string;        // Button color
  };
  hero: {
    headline: string;
    subheadline: string;
    ctaText: string;
  };
  socialProof: {
    testsTodayBase: number;   // Base number for "X tests taken today"
    trustStatement: string;
  };
  whopAffiliateId: string;
}
```

---

## 9. Environment Variables

```bash
# .env.local

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...

# Whop
WHOP_API_KEY=xxxxx
WHOP_WEBHOOK_SECRET=xxxxx
WHOP_COMPANY_ID=xxxxx
WHOP_STANDARD_PLAN_ID=plan_xxxxx
WHOP_PREMIUM_PLAN_ID=plan_xxxxx
WHOP_CHECKOUT_CONFIG_ID=xxxxx

# App
NEXT_PUBLIC_APP_URL=https://brainrank.com
NEXT_PUBLIC_APP_NAME=BrainRank
```

---

## 10. Deployment

### 10.1 Vercel Setup
- Connect GitHub repo
- Set environment variables
- Enable automatic deploys on push to `main`
- Custom domain when ready

### 10.2 Supabase Setup
- Create project on supabase.com
- Run migration SQL
- Enable Email auth provider + Google OAuth + Apple OAuth
- Configure email templates (magic link, welcome)
- Set up RLS policies

### 10.3 Whop Setup
- Create company, product, plans
- Configure embedded checkout
- Set webhook URL
- Invite affiliates with 50% commission

---

## 11. Build Sequence (for Claude Code)

### Phase 1: Foundation
1. `npx create-next-app` with TypeScript, Tailwind, App Router
2. Install dependencies: `@supabase/supabase-js`, `@supabase/ssr`
3. Set up Supabase client (browser + server)
4. Create database migration and run it
5. Set up basic layout (Navbar, Footer)
6. Create ThemeProvider

### Phase 2: Landing Page
7. Build all landing page sections (Hero, HowItWorks, etc.)
8. Create `/start` page
9. Build affiliate dynamic route `[slug]/page.tsx`

### Phase 3: Quiz Engine
10. Run puzzle generation script → create `bank.json`
11. Build `useQuiz` hook
12. Build all 6 question type components
13. Build QuizShell (progress, timer, nav)
14. Wire up quiz API routes (start, answer, complete)
15. Implement scoring algorithm

### Phase 4: Post-Quiz Funnel
16. Build social proof screen
17. Build calculation screen with modals
18. Build email capture page
19. Build paywall page (hero, payment section, blurred report)
20. Build social proof notification banner
21. Build countdown timer

### Phase 5: Payment & Dashboard
22. Integrate Whop embedded checkout
23. Build webhook handler
24. Build auth middleware (protect dashboard)
25. Build sign-in page (magic link + OAuth)
26. Build dashboard (score card, category breakdown, certificate)

### Phase 6: Polish
27. Animations and transitions
28. Mobile responsiveness pass
29. SEO (meta tags, OG images)
30. Legal pages (Privacy, Terms, Cookie)
31. Help center
32. Error handling and loading states
