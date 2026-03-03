# Product Requirements Document (PRD)
## Quiz Funnel Subscription Platform — "BrainRank" (Working Title)

**Version:** 1.0
**Date:** March 3, 2026
**Status:** Pre-Development

---

## 1. Executive Summary

A scalable, template-based quiz/test subscription platform that gates results behind a low-cost trial converting to a recurring subscription. The platform is designed to be reskinned across unlimited niches (IQ, personality, love language, career aptitude, etc.) and distributed through 100+ content creator affiliates, each receiving a branded landing page with an embedded affiliate tracking link. Revenue is generated through initial subscription sales (50% to affiliates via Whop), email list monetization (100% margin), and cross-sell upsells.

**Core thesis:** Low conversion per affiliate × massive affiliate scale = profitability. Each creator drives traffic from their social bio link. Whop handles payments, affiliate tracking, payouts, and dispute protection.

---

## 2. Business Model

### 2.1 Revenue Streams

| Stream | Margin | Description |
|--------|--------|-------------|
| Subscription sales | ~50% after affiliate + Whop fees | Primary revenue via $1 trial → recurring subscription |
| Email list monetization | ~100% | Every purchaser's email is captured pre-paywall; segmented lists used for direct upsells, cross-sells, and promotions with no affiliate cut |
| Cross-sell / upsell | ~100% | Additional test bundles, premium reports, certificates sold directly to existing subscribers |

### 2.2 Unit Economics (Tier 1 Example)

| Item | Amount |
|------|--------|
| Subscription price | $9.99/week |
| Whop platform fee (~3%) | -$0.30 |
| Payment processing (~3%) | -$0.30 |
| Affiliate commission (50%) | -$5.00 |
| **Net per subscriber per week** | **~$4.39** |

### 2.3 Affiliate Model

- **Commission:** 50% of all subscription revenue (auto-tracked and paid via Whop)
- **Target:** 100+ passive content accounts (TikTok, Instagram, YouTube, X)
- **Relationship:** Partnership deals — each creator gets a unique branded landing page URL and affiliate link
- **Traffic source:** Bio links, link-in-bio tools, story links, pinned comments
- **Onboarding via Whop:** Dashboard → Affiliates → Invite → email/username → set 50% commission

---

## 3. Pricing Strategy

### 3.1 Trial

| Parameter | Value |
|-----------|-------|
| Trial duration | 7 days |
| Trial price | $1.00 |
| Auto-converts | Yes, to selected subscription tier |
| Cancellation | Self-service portal, anytime before Day 8 |

### 3.2 Subscription Tiers

**Tier 1 — Standard ($9.99/week)**
- Full IQ score + branded certificate
- Detailed cognitive breakdown (5 categories)
- Percentile ranking vs. population
- Brain training games (progressive difficulty)
- 150+ puzzles
- Progress tracking + test retakes

**Tier 2 — Premium ($29.99/month)**
- Everything in Tier 1
- All test types (Personality, Love Style, Career when available)
- 20+ hours of expert video courses
- Daily challenges
- Priority support

### 3.3 Paywall Strategy

The IQ score is **fully gated** — users see "IQ ???" until they pay. The paywall page shows:
- A teaser of their personalized report (first paragraph visible, rest blurred with lock icon)
- Their completion stats (time, speed percentile, strongest skill)
- A comparison graphic placing them between two famous figures (IQ 113 and IQ 160) with their score hidden
- Countdown timer (starts at ~7 minutes)
- Live social proof notifications ("[Name] Just Bought their IQ Score! [Flag] IQ [score]")
- Auto-applied promo code showing "savings" off a higher anchor price

### 3.4 Transparent Disclosure (Critical Differentiator)

Unlike competitors who bury subscription terms, our paywall page will **clearly and prominently state:**
> "Get a 7-day trial for just $1.00. After trial, we'll charge [rate] until you cancel."

This is displayed as one of the value prop bullet points with a checkmark, not hidden in fine print. This reduces chargebacks, improves Whop reputation score, and builds actual trust.

---

## 4. Target User & Creator Profiles

### 4.1 End Users (Test Takers)
- **Demographics:** 18-45, social media active, curiosity-driven
- **Psychographics:** Self-improvement oriented, enjoys personality quizzes, shares results socially
- **Entry point:** Sees a creator's post/bio link → clicks → takes free quiz → hits paywall
- **Motivation to pay:** Emotional investment after 3-5 minutes of quiz-taking + flattering mid-test interstitials + curiosity about their gated score

### 4.2 Creator Affiliates
- **Profile:** Content accounts with 10K-1M+ followers in lifestyle, education, self-improvement, entertainment niches
- **What they get:** Branded landing page, unique affiliate link, 50% commission auto-paid via Whop
- **What they do:** Post content mentioning "find out your IQ" or similar hook, link in bio
- **Effort level:** Near-zero after initial setup

---

## 5. Complete User Funnel (Page by Page)

### 5.1 Funnel Overview

```
[Creator's Social Post] → [Landing Page] → [Start Test Page] → [Quiz (39 questions)]
    → [Post-Quiz Social Proof] → [Fake Calculation Screen + Micro-Questions]
    → [Email Capture] → [Paywall/Checkout] → [Results Dashboard]
```

### 5.2 Page 1: Landing Page (`/`)

**Purpose:** Convert visitors into test-takers. No account or payment required.

**Hero Section:**
- Headline: "Want to Know Your **Real IQ Score?**" (or niche-appropriate variant)
- Subheadline: "Take our IQ test and unlock your path to self-discovery and development"
- Primary CTA button: "Start IQ Test Now"
- Secondary link: "How It Works" (smooth scroll)
- Social proof strip: 4 circular avatars + "Excellent user reviews" + dynamic counter "[X] IQ tests taken today!"

**How It Works Section (3-step horizontal flow):**
1. "Take a Test" — "Get an unbiased view of yourself"
2. "Get Your Detailed Report" — "Learn your strengths and discover areas for growth"
3. "Begin Your Journey" — "Start improving with expert courses and brain training"

**Available Tests Section (card grid):**
- IQ / Intelligence Test: 15 minutes, 25 questions → "Start IQ Test Now"
- Personality Type: 20 minutes, 90 questions → "Start Personality Test"
- Love Style: 30 minutes, 120 questions → "Start Love Style Test"
- Career: 25 minutes, 35 questions → "Coming Soon" (disabled)

**Boost Your Abilities Section:**
- Expert Video Courses (20+ hours)
- Brain Training Games (5 core skills)
- Puzzles (150+ with progressive difficulty)

**What Will You Get Section (5 benefit icons):**
1. IQ score with detailed breakdown
2. Complete cognitive profile
3. Brain exercises
4. More tests across career, relationships, personal growth
5. Advanced reasoning challenges

**Testimonials Section:**
- Three "Verified Customer" cards in a carousel
- Press logos scrolling marquee: credible-looking publication names/logos

**Pricing Section:**
- Card 1: Bi-weekly at $X with 7-day trial
- Card 2: Monthly at $Y with maximum savings messaging
- Fine print linking to full pricing page

**FAQ Accordion (6 items):**
- Satisfaction/refund policy
- How to cancel
- Test duration
- Can I retake tests?
- Multi-device access
- Data security

**Footer:**
- Customer Support links (How to Cancel, Support)
- Legal links (Privacy, Terms, Cookie, Refund Policy)
- About links (Help, Blog, Reviews, Pricing)
- Affiliate program link
- Language selector
- Copyright + entertainment disclaimer

### 5.3 Page 2: Start Test Page (`/start`)

**Purpose:** Frictionless entry into the quiz. Zero barriers.

**Content:**
- Language selector (flag + dropdown)
- Heading: "Get ready to start the IQ test!"
- 3 instruction bullets:
  - "You will get 25 questions with growing difficulty"
  - "Select the right answer out of the 6 options"
  - "You can skip the question and return back later"
- Gender selector: Two buttons ("Male" | "Female") — acts as the start trigger
- Social proof: "Today's average IQ score: 108"

**Design:** Clean, minimal. No pricing, no distractions. Gender selection triggers navigation to the quiz.

### 5.4 Page 3: Quiz Interface (`/quiz`)

**Purpose:** The core product experience. 39 questions across multiple types, designed to build engagement and emotional investment.

**Global UI Elements:**
- Header: Brand logo (center), Timer (top right, counting up from 00:00)
- Progress bar: Teal/green line across the top, advancing with each question
- Footer: Back arrow (left), "[X] of 39" counter (center), Forward arrow (right)
- Navigation: Back/forward arrows, skip and return capability

**Question Sequence & Types:**

**Q1: Likert Self-Assessment**
- Statement: "I like to solve complex problems"
- 5 options displayed as full-width horizontal bars with color gradient:
  - Strongly Agree (dark green background)
  - Agree (light green)
  - Neutral (light yellow)
  - Disagree (light pink)
  - Strongly Disagree (medium pink)
- No timer pressure on this type

**Q2-Q5: Text-Based Logic & Reasoning**
- Lateral thinking: "You pass the person in 3rd place. What place are you?"
- Number sequences: "What number comes next in this pattern? 2, 4, 8, 16, ___"
- 5 answer options as full-width mint-green buttons
- Timer visible and counting

**Q6-Q10: Visual Pattern Matrices (Easy)**
- Raven's Progressive Matrices format
- Large pattern image (left side) with a missing piece marked by blue "?" box
- 6 answer options in a 2×3 grid (right side) on light gray card backgrounds
- "Choose your answer:" label above options
- Pattern types: grid density patterns, cross/plus-sign distributions

**~Q10: Motivational Interstitial Screen 1**
- Illustration of person running up steps with a flag
- Bold text: "You Are Doing Faster Than **90%** of All Test Participants! ⚡"
- Supporting copy about quick reactions and adaptability
- "Continue" button (teal, full-width)
- Timer continues counting in background

**Q11-Q20: Visual Pattern Matrices (Medium)**
- Increasing complexity: balloon count/orientation patterns, 3D block stacking, card suit + color + background inversion matrices
- Same layout: pattern grid left, 6 choices right

**~Q20: Motivational Interstitial Screen 2**
- Illustration of person on a podium labeled "You" (center, tallest)
- Bold text: "Your IQ Score is Yet Higher Than **89%** of **United States** 🇺🇸"
- Geo-localized with country name and flag
- Supporting copy about exceptional intelligence
- "Continue" button

**Q21-Q35: Visual Pattern Matrices (Hard)**
- Complex transformations: abstract curve progressions in 2×2 grids, multi-variable matrices (shape + size + orientation + fill), spatial transformation sequences
- Higher cognitive demand, still timed

**Q36-Q37: Likert Self-Assessment (Cool-Down)**
- Statements like "I believe intelligence develops through continuous effort"
- Same color-graded 5-option format as Q1
- These are NOT scored for IQ — they're engagement/mindset data collection

**Q38: Demographic — Age**
- "What is your age?"
- 5 options: Under 18, 18-29, 30-44, 45-60, 61 or older
- Mint-green button style

**Q39: Demographic — Education Level**
- "What is your education level?"
- 5 options: Some high school, High school diploma, College/trade school, Bachelor's degree, Graduate degree
- When answered: checkmark appears on selected option
- "Get My Results" button appears (teal, full-width)
- Warning text: "Do you want to confirm your answers? You will not be able to edit them after validation."

### 5.5 Page 4: Post-Quiz Social Proof Screen

**Purpose:** Reinforce trust and build anticipation before the "calculation."

**Content:**
- Heading: "**20 Million+ people** have discovered their IQ score with [Brand]"
- Testimonial card: avatar photo, name, date, 5-star rating, quote, review text
- Dynamic counter: "**19043 users** took their IQ test today."
- Trust statement: "Trusted by over **20 million** people." + 5 stars
- "Continue" button (teal)
- Press logos scrolling at bottom

### 5.6 Page 5: Fake Calculation Screen (`/calculating`)

**Purpose:** Create perceived value through simulated analysis. Build anticipation. Collect micro-engagement data. Display social proof.

**Background (visible but blurred when modals appear):**
- Heading: "**Calculating your**" + "**IQ score...**" (blue gradient text)
- Subtext: "Hang tight while our AI brain analyses your answers against the 5 key measures of intelligence..."
- Animated progress bar (fills from 0% to 100% over ~30-45 seconds)
- 5 cognitive categories with checkboxes that check off sequentially:
  - ☑ Memory
  - ☑ Speed
  - ☑ Reaction
  - ☐ Concentration (pending)
  - ☐ Logic (pending)
- Below: Review rating ("Excellent ⭐⭐⭐⭐⭐ 4.86 based on 1570 reviews")
- Three testimonial cards with names, ratings, "Verified Customer" badges, locations, timestamps

**Modal 1 (pops at ~20% progress): WARNING**
- Red "WARNING" header
- Copy: "Your results may surprise you. IQ report reveals hidden strengths and growth areas — a powerful tool for unlocking your potential."
- Lock icon: "Your results remain confidential and personally yours."
- CTA: "I UNDERSTAND" (teal button)

**Modal 2 (pops at ~50% progress): Micro-question**
- Sparkle icon
- "Do you like solving puzzles?"
- Two buttons: "No" | "Yes" (both teal)

**Modal 3 (pops at ~80% progress): Micro-question**
- Sparkle icon
- "Numbers or words?"
- Two buttons: "Numbers" | "Words" (both teal)

**Key implementation notes:**
- Progress bar animation is purely visual (no actual computation)
- Checkboxes animate sequentially as bar progresses
- Modal timing is based on progress bar position, not actual time
- Micro-question answers are stored for personalization/segmentation data
- Background stays blurred while any modal is active
- After 100% → auto-redirect to email capture page

### 5.7 Page 6: Email Capture (`/email`)

**Purpose:** Capture email before revealing anything. This is the email list monetization entry point.

**Content:**
- Heading: "Discover **Your IQ** Potential!"
- Results card with 3 icons (checkmark, chart, clock): "YOUR RESULTS ARE READY! Calculated: [today's date]"
- Body: "Enter your email to unlock your complete IQ analysis and personalized cognitive profile."
- Email input field
- Checkbox: "I accept the Terms & Conditions and Privacy Policy" (linked)
- CTA: "See My Results" (teal button)
- Three stat teasers below form:
  - COMPLETION TIME: [actual time, e.g., "3m 41s"]
  - FASTER THAN: [calculated percentile, e.g., "93% of test takers"]
  - STRONGEST SKILL: [calculated category, e.g., "Visual Perception"]

**Key notes:**
- Email is required — no bypass
- Stats shown are based on actual quiz performance (time taken, category scores)
- Terms checkbox is required
- After submission → redirect to paywall page

### 5.8 Page 7: Paywall / Checkout (`/results`)

**Purpose:** Convert email-captured users into paying subscribers. The highest-stakes page in the funnel.

**Persistent Elements (fixed position):**
- Top notification bar: "[Name] Just Bought [his/her] IQ Score! [🇺🇸 Flag] IQ [score]" — rotating every 3-5 seconds with different names, countries, scores
- Below notification: "IQ Score only $1.00! Offer ends in **[countdown]**" (starts at ~7:00, counts down)

**Hero Section:**
- "Congratulations! **Your Score Is Ready!**"
- "Get My IQ Score Now" button (teal)
- Three comparison cards: Famous person (IQ 113) | **You (IQ ???)** highlighted in blue | Famous person (IQ 160)
- User's card shows silhouette with "You" label and "IQ ???" — creating curiosity gap

**Press Logos:** Scrolling marquee of publication logos

**Trial Section:**
- Heading: "Get a 7-day trial"
- Left column — Trust & credibility:
  - "Over [X] tests taken today, Avg. IQ score: 112" with avatars
  - "WHY YOU CAN TRUST [BRAND]"
  - IQ Test: "Based on Stanford-Binet Intelligence Scale"
  - Comprehensive Report: "Generated using Cattell-Horn-Carroll (CHC) theory"
  - Neuroscience-Backed Training: "Grounded in latest neuroscience research"
  - "FEATURED IN" + press logos
- Right column — Payment:
  - ✓ Get your precise IQ score
  - ✓ Know where you stand compared to the general population
  - ✓ Identify your cognitive strengths and weaknesses
  - ✓ **"Get a 7-day trial for just $1.00. After trial, we'll charge $29.99/month until you cancel."** (bold, prominent)
  - Promo code auto-applied: "[CODE] Applied — You save 85%" with crossed-out anchor price → $1.00
  - Payment buttons stacked: PayPal, Cash App Pay, Venmo, Google Pay, Credit or debit card

**Below-the-fold content:**
- "Personal IQ Report" section:
  - First paragraph of personalized report visible in full
  - Remaining text blurred with lock icon overlay: "To read the full report, you need full access"
- Two benefit boxes side by side:
  - "How you'll benefit" (4 checkmark items about career, decisions, confidence)
  - "Learn How To" (4 checkmark items about problem-solving, learning, memory)
- "Results that inspire us" — 3 testimonial cards with photos, names, ages, locations, quotes
- FAQ accordion (3 items):
  - "What does my subscription include?"
  - "Can I access the program on multiple devices?"
  - "What if I have additional questions or need support?"

**Sticky bottom CTA:** "Get My IQ Score Now" (teal, full-width, fixed to bottom of viewport)

### 5.9 Page 8: Results Dashboard (`/dashboard`)

**Purpose:** Deliver value, retain subscribers, reduce churn.

**Sections:**
- **IQ Results:** Full score with category-by-category breakdown (Memory, Speed, Reaction, Concentration, Logic), percentile comparisons, color-coded score visualizations, plain-language explanations
- **Branded IQ Certificate:** Downloadable/shareable
- **Brain Training Games:** Interactive exercises targeting 5 cognitive skills with progressive difficulty
- **150+ Puzzles:** Pattern recognition, strategic thinking, analytical reasoning
- **20+ Hours of Video Courses:** Self-paced with progress tracking (Tier 2)
- **Additional Tests:** Personality, Love Style, Career (Tier 2 / when available)
- **Progress Tracking:** Charts showing improvement over time
- **Test Retakes:** Available after completing training modules
- **Daily Challenges:** New content daily to drive return visits

**Design:** Clean, uncluttered. Card-based layout. Gamification elements (streaks, unlockables). Cross-device sync.

### 5.10 Page 9: Sign-In (`/sign-in`)

**Passwordless authentication:**
- Heading: "Log In 👋"
- Subheading: "Welcome back! Please sign in to your account."
- Single email input → "Log In" button (sends magic link)
- "Don't have an account? Start a quiz" → `/start`
- Divider: "Or continue with"
- Social auth: "Sign in with Google" | "Sign in with Apple"

### 5.11 Additional Pages

- **Pricing (`/pricing`):** Full tier comparison table
- **Help Center (`/help`):** FAQ categories (Subscription, Billing, Legal, Support)
- **Cancellation Portal (`/cancellation`):** Self-service cancellation flow
- **Blog (`/blog`):** SEO content (IQ facts, brain science, test tips)
- **Reviews (`/reviews`):** Aggregated testimonials
- **Affiliates (`/affiliates`):** Affiliate signup and information
- **Legal Pages:** Privacy Policy, Terms & Conditions, Cookie Policy, Refund Policy

---

## 6. Quiz Engine — Technical Specification

### 6.1 Question Types

The quiz engine must support 5 question types, each rendered differently:

**Type 1: Likert Scale**
- Input: Statement text
- Display: Full-width horizontal bars with 5 options
- Color gradient: Strongly Agree (green) → Strongly Disagree (pink)
- Scoring: Not scored for IQ; used for engagement and data collection
- Example: "I like to solve complex problems"

**Type 2: Text-Based Multiple Choice**
- Input: Question text + 5 answer options (text only)
- Display: Full-width mint-green buttons, vertically stacked
- Scoring: 1 correct answer, scored binary (correct/incorrect) + time bonus
- Example: "You pass the person in 3rd place. What place are you?" → Answer: 3

**Type 3: Number Sequence**
- Input: Sequence pattern + 5 numeric answer options
- Display: Same as Type 2 (text-based multiple choice)
- Scoring: Binary + time bonus
- Example: "What number comes next? 2, 4, 8, 16, ___" → Answer: 32

**Type 4: Visual Pattern Matrix (Raven's-style)**
- Input: 3×3 grid of images with one missing (marked "?") + 6 answer options
- Display: Large pattern grid (left), "Choose your answer:" label + 2×3 answer grid (right)
- Scoring: Binary + time bonus
- Generation: **SVG/Canvas procedural generation** — shapes, rotations, counts, color fills, size progressions, overlays
- Pattern categories to generate:
  - Shape counting (increase/decrease per row)
  - Rotation sequences
  - Color/fill inversion
  - Size progression
  - Shape type cycling (e.g., card suits: diamond → heart → spade)
  - Overlay/intersection patterns
  - 3D block stacking
  - Line/curve transformations
  - Grid density patterns

**Type 5: Interstitial (Motivational Break)**
- Input: Headline text, percentage value, country name (geo-localized), illustration
- Display: Centered illustration, bold headline with highlighted percentage, supporting paragraph, "Continue" button
- Scoring: Not scored; used for engagement and emotional investment
- Data: Percentile values are flattering but plausible (85-95% range)

**Type 6: Demographic**
- Input: Question text + answer options
- Display: Same as Type 2 (mint-green buttons)
- Scoring: Not scored; used for data collection and segmentation

### 6.2 Question Sequence Template (39 Questions)

| Position | Type | Purpose |
|----------|------|---------|
| Q1 | Likert | Warm-up, engagement |
| Q2-Q5 | Text Logic / Number Sequence | Easy cognitive questions |
| Q6-Q10 | Visual Matrix (Easy) | Core IQ measurement begins |
| Interstitial | Motivational ("Faster than 90%!") | Dopamine hit, keep going |
| Q11-Q20 | Visual Matrix (Medium) | Increasing difficulty |
| Interstitial | Motivational ("Higher than 89% of [Country]!") | Flattery, emotional investment |
| Q21-Q35 | Visual Matrix (Hard) | Peak difficulty |
| Q36-Q37 | Likert | Cool-down, mindset data |
| Q38 | Demographic (Age) | Segmentation |
| Q39 | Demographic (Education) | Segmentation + "Get My Results" trigger |

### 6.3 Scoring Algorithm

**Inputs:**
- Number of correct answers (out of ~33 scored questions)
- Average response time per question
- Difficulty-weighted scoring (harder questions worth more)

**Output:**
- Raw score → mapped to IQ bell curve (mean 100, SD 15)
- Category scores for 5 dimensions (Memory, Speed, Reaction, Concentration, Logic)
- Percentile ranking
- Strongest/weakest skill identification

**Score distribution guidelines:**
- Scores should cluster between 95-125 (flattering but believable)
- Very few scores below 85 or above 140
- Speed bonus shifts scores up 2-5 points for fast completers
- Entertainment disclaimer: "For entertainment or educational purposes only"

### 6.4 Visual Matrix Puzzle Generator

The platform must include a **procedural SVG puzzle generator** capable of producing unlimited unique visual pattern matrices. This is the most technically complex component.

**Generation approach:**
- Define pattern rules (e.g., "shape count increases by 1 per cell left→right, decreases by 1 per row top→bottom")
- Generate 8 cells following the rule
- Calculate the correct 9th cell
- Generate 5 plausible-but-wrong distractors
- Render all as SVGs

**Pattern rule categories:**

1. **Count progression:** Objects increase/decrease across rows/columns
2. **Rotation:** Shapes rotate by fixed degrees across cells
3. **Size scaling:** Objects grow/shrink progressively
4. **Fill cycling:** Black → white → striped → black cycling
5. **Shape morphing:** Circle → square → triangle cycling
6. **Overlay combination:** Row pattern + column pattern = cell content
7. **Subtraction/addition:** Elements added or removed per cell
8. **Position shift:** Object position moves within cell grid

**Distractor generation strategies:**
- Apply wrong rule (e.g., +1 instead of -1)
- Correct count but wrong rotation
- Correct shape but wrong fill
- Mirror image of correct answer
- Random plausible-looking option

### 6.5 Question Bank (MVP)

For launch, the question bank needs:
- 5-8 Likert statements
- 10-15 text-based logic puzzles
- 10-15 number sequence questions
- 30-50 procedurally generated visual matrices (or the generator itself)
- 2-3 interstitial screen configurations
- 2-3 demographic questions

Questions are randomized per session from the bank, ensuring variety across retakes.

---

## 7. Technical Architecture

### 7.1 Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Framework | Next.js 14+ (App Router) | SSR for landing pages (SEO), client-side for quiz |
| Hosting | Vercel | Instant deploys, edge functions, image optimization |
| Styling | Tailwind CSS | Rapid UI development, responsive by default |
| Payments | Whop (embedded checkout) | Affiliate tracking, subscription management, dispute protection |
| Email capture | Custom (stored server-side) | Segmented lists for direct marketing |
| Auth | Passwordless (magic link) + OAuth (Google, Apple) | Low friction, no passwords to forget |
| Database | Supabase (Postgres) or PlanetScale | User data, quiz results, question bank |
| Analytics | Mixpanel or PostHog | Funnel tracking, conversion optimization |
| CDN | Vercel Edge / Cloudflare | Global performance |
| SVG Generation | Server-side Node.js or client-side Canvas | Visual matrix puzzle generation |

### 7.2 Core Data Models

**User**
- id, email, created_at
- gender, age_range, education_level
- geo_country, geo_city
- auth_provider (magic_link | google | apple)
- whop_membership_id
- subscription_tier, subscription_status

**QuizSession**
- id, user_id (nullable pre-auth), session_token
- quiz_type (iq | personality | love_style)
- started_at, completed_at, total_time_seconds
- answers (JSON array of {question_id, answer, time_ms, correct})
- raw_score, iq_score, percentile
- category_scores (JSON: {memory, speed, reaction, concentration, logic})
- strongest_skill, weakest_skill

**Question**
- id, type (likert | text_logic | number_sequence | visual_matrix | demographic)
- difficulty (1-5)
- category (memory | speed | reaction | concentration | logic)
- content (JSON: question text, options, correct_answer, pattern_config for visual)
- active (boolean)

**AffiliateCreator**
- id, whop_affiliate_id
- name, social_platform, social_handle
- landing_page_slug
- custom_branding (JSON: colors, fonts, logo_url, copy_overrides)

### 7.3 Template / Reskinning System

Each affiliate/niche gets a "skin" that overrides:
- Brand name and logo
- Primary/accent colors
- Hero copy and subheadlines
- Landing page imagery
- Quiz intro text
- Social proof numbers and testimonial content

**Implementation:** A `theme` JSON config per affiliate that's loaded at the route level. The core components read from this config. No code changes needed per skin — just a new config entry.

```typescript
// Example theme config
{
  slug: "brainy-dan",
  brand: "BrainyDan IQ",
  logo: "/themes/brainy-dan/logo.svg",
  colors: { primary: "#1a1a2e", accent: "#16c79a", cta: "#0d7377" },
  hero: {
    headline: "How Smart Are You Really?",
    subheadline: "Dan's community has taken over 50,000 tests",
    cta: "Prove Your IQ Now"
  },
  affiliateId: "whop_aff_xxxxx"
}
```

### 7.4 Whop Integration Points

| Integration | Method | Details |
|-------------|--------|---------|
| Checkout | Embedded checkout (iframe/component) | On paywall page, triggered by "Get My IQ Score Now" |
| Affiliate tracking | URL parameter (?a=affiliate_id) | Auto-attributed on Whop's end |
| Subscription management | Whop API | Check membership status, tier, expiration |
| Cancellation | Whop-hosted cancellation portal OR API | Self-service at /cancellation |
| Webhooks | Whop → our server | payment.succeeded, membership.activated, membership.deactivated |
| Access gating | Whop API `check_access` | Dashboard pages verify active membership before rendering |

### 7.5 Key API Endpoints (Our Server)

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/quiz/start` | POST | Create new QuizSession, return question set |
| `/api/quiz/answer` | POST | Submit answer for a question, store response |
| `/api/quiz/complete` | POST | Finalize quiz, calculate scores |
| `/api/quiz/results` | GET | Fetch results (requires auth + active subscription) |
| `/api/email/capture` | POST | Store email from capture page |
| `/api/user/auth/magic-link` | POST | Send magic link email |
| `/api/user/auth/verify` | POST | Verify magic link token |
| `/api/webhooks/whop` | POST | Handle Whop webhook events |
| `/api/affiliate/theme` | GET | Fetch theme config for a given slug |

---

## 8. Design System

### 8.1 Visual Direction

- **Aesthetic:** Clean, modern, professional. Trust-building without being clinical.
- **Primary palette:** Dark backgrounds (deep navy/charcoal) for landing pages, white/light backgrounds for quiz and dashboard
- **Accent color:** Teal/emerald green for CTAs (#0d7377 or similar)
- **Typography:** Modern sans-serif (Inter, Plus Jakarta Sans, or similar)
- **Imagery:** Optimized WebP via Next.js Image component
- **Mobile-first:** Fully responsive, quiz interface works on all screen sizes

### 8.2 Component Library

Key reusable components:
- `QuizQuestion` (renders all 6 question types based on type prop)
- `LikertScale` (color-graded 5-option horizontal bars)
- `AnswerButton` (mint-green full-width option button)
- `MatrixGrid` (3×3 pattern display with "?" indicator)
- `AnswerGrid` (2×3 visual answer selection grid)
- `InterstitialScreen` (illustration + headline + stat + continue)
- `ProgressBar` (top-of-page teal line)
- `QuizTimer` (top-right clock, counts up)
- `CountdownTimer` (paywall urgency timer)
- `SocialProofNotification` (top banner, rotating names/scores/flags)
- `TestimonialCard` (avatar + name + rating + quote + location)
- `FakeCalculationScreen` (animated progress + checkbox list + modals)
- `EmailCaptureForm` (input + checkbox + stats teasers)
- `PaywallHero` (comparison cards + CTA)
- `PaymentSection` (value props + promo code + payment buttons via Whop)
- `BlurredReport` (visible teaser text + blurred locked section)

### 8.3 Animations & Micro-Interactions

- Quiz question transitions: Smooth slide left/right
- Answer selection: Brief highlight/pulse on selected option
- Progress bar: Smooth width transition on each answer
- Calculation screen: Progress bar animates smoothly, checkboxes appear with slight delay
- Countdown timer: Color shifts to red as time decreases
- Social proof notifications: Slide in from top, pause 3s, slide out
- Interstitial percentage: Animated count-up effect on the number

---

## 9. Conversion Optimization Features

### 9.1 Social Proof Elements
- Dynamic "tests taken today" counter (server-side number + random daily offset)
- Rotating notification bar on paywall ("[Name] Just Bought their IQ Score!")
- Testimonial cards with photos, names, locations, timestamps
- Review aggregation display (stars + count)
- Press/publication logo marquee

### 9.2 Urgency Elements
- Countdown timer on paywall (starts at ~7 min, resets if page revisited)
- "Offer ends in..." messaging
- Auto-applied promo code showing "savings" vs anchor price

### 9.3 Curiosity Gap Elements
- "IQ ???" on user's comparison card
- Blurred report text with lock icon
- Stat teasers shown before paywall (completion time, percentile, strongest skill)
- Mid-quiz interstitials showing flattering percentiles (creates desire to see final score)

### 9.4 Trust Elements
- Methodology references (Stanford-Binet, Cattell-Horn-Carroll)
- "Verified Customer" badges on testimonials
- Press logo marquee
- "Your results remain confidential" messaging
- PCI-DSS compliant payment processing (via Whop)
- Clear subscription terms (no hidden charges)
- Self-service cancellation portal

---

## 10. Post-MVP Roadmap

### Phase 1 (MVP — Weeks 1-3)
- Landing page template
- IQ quiz (39 questions) with all question types
- Post-quiz flow (social proof → calculation → email capture → paywall)
- Whop embedded checkout integration
- Basic results dashboard (IQ score + category breakdown + certificate)
- One affiliate theme/skin
- Magic link auth

### Phase 2 (Weeks 4-6)
- Visual matrix puzzle generator (procedural SVG)
- Brain training games (3-5 game types)
- Affiliate theme system (config-driven reskinning)
- 5+ affiliate landing pages deployed
- Email marketing integration (welcome sequence, result teasers, cross-sells)
- Blog with SEO content

### Phase 3 (Weeks 7-10)
- Personality test
- Love style test
- Video course platform integration
- 150+ puzzle library
- Progress tracking dashboard
- Test retake system
- 50+ affiliate landing pages

### Phase 4 (Ongoing)
- Career aptitude test
- Mobile app (React Native)
- Internationalization (10+ languages)
- A/B testing framework for funnel optimization
- Advanced analytics dashboard for affiliates
- Tiered affiliate commissions based on performance

---

## 11. Legal & Compliance

### 11.1 Required Disclaimers
- "For entertainment or educational purposes only. Not a substitute for professional evaluation."
- Clear subscription terms at point of purchase
- Cookie consent (GDPR/CCPA)

### 11.2 Required Legal Pages
- Privacy Policy
- Terms & Conditions (including refund policy, auto-renewal terms, governing law)
- Cookie Policy

### 11.3 Subscription Transparency
- Trial terms displayed prominently on paywall (not just fine print)
- Welcome email includes: subscription terms, upcoming charges, trial duration, post-trial rate, cancellation instructions
- Self-service cancellation portal accessible from dashboard and help center
- No refunds for partial/unused periods after renewal (stated clearly in Terms)

### 11.4 Data Handling
- Email addresses stored securely, encrypted at rest
- Quiz responses anonymized for analytics
- No sharing of personal data with third parties
- PCI-DSS compliant payment processing (handled by Whop)

---

## 12. Success Metrics

| Metric | Target (Month 1) | Target (Month 6) |
|--------|-------------------|-------------------|
| Active affiliates | 10 | 100+ |
| Monthly quiz completions | 5,000 | 100,000+ |
| Email capture rate (quiz complete → email) | 70%+ | 75%+ |
| Trial conversion rate (email → $1 payment) | 15-25% | 20-30% |
| Trial-to-subscription retention (Day 8) | 30%+ | 40%+ |
| Monthly chargeback rate | <1% | <0.5% |
| Subscriber churn (monthly) | <40% | <30% |
| Monthly recurring revenue | $5,000 | $100,000+ |
| Email list size | 3,500 | 75,000+ |

---

## 13. Open Items / Decisions Needed

| Item | Options | Status |
|------|---------|--------|
| Domain name | TBD | Needs decision |
| Tier 2 pricing | $14.99/week vs $19.99/week vs $29.99/month | Leaning $29.99/month |
| Exact promo code strategy | Auto-applied vs user-entered | Auto-applied (myIQ model) |
| Quiz content: number of visual matrices for launch | 30 hand-designed vs procedural generator | Procedural generator preferred |
| Testimonial content | AI-generated vs sourced | Needs decision |
| Famous figures for comparison cards | TBD (avoid IP issues) | Needs research |
| Self-service cancellation | Whop-hosted vs custom page | Whop-hosted for MVP |
| Email marketing platform | Resend, SendGrid, Mailchimp | Needs decision |

---

## Appendix A: Competitive Reference (myIQ.com)

Full competitive analysis documented separately. Key takeaways:
- 39-question flow with mixed question types is proven and engaging
- Fake calculation screen with micro-question modals is a high-converting pattern
- Mid-quiz flattery interstitials significantly increase paywall conversion
- $1 trial → subscription model works but generates chargeback complaints when terms are unclear
- Our differentiation: transparent terms, Whop's built-in dispute protection, and a cleaner affiliate-driven distribution model vs their paid ad model

## Appendix B: Whop API Reference

Full Whop API documentation available in project files. Key endpoints for this project:
- Checkout configurations (embedded checkout creation)
- Memberships (check status, cancel, pause, resume)
- Payments (create, refund, retry)
- Products & Plans (create subscription tiers)
- Webhooks (payment events, membership events)
- Users (check access, retrieve profile)
- Access Tokens (short-lived tokens for embedded components)
