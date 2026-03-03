# Complete myiq.com site documentation and UX reference

**myiq.com is a subscription-based quiz funnel platform offering IQ, personality, and love style tests that gate results behind a $0.99 trial converting to $14.99–$69.99 recurring subscriptions.** The site runs on Next.js/Vercel with Cloudflare CDN, supports 10+ languages, and follows a classic high-conversion landing page → free test → email capture → paywall → subscription funnel. Below is a page-by-page extraction of every accessible surface and reconstructed documentation of gated pages.

---

## Site architecture and global elements

### Tech stack
Built on **Next.js** (confirmed by `/_next/image` paths and Vercel deployment). Hosted on **Vercel** with **Cloudflare** CDN. Uses Mixpanel for analytics, Mandrill for transactional email, Prowly for PR, and implements GDPR/CCPA cookie consent. Images served as optimized WebP via `/_next/image?url=...&w=1920&q=75`.

### Global navigation (all pages)
- **Left**: myIQ logo/brand
- **Right**: "Log In" → `/sign-in` | "Start Test" → `/start` (primary CTA button)

### Global footer (all pages)
The footer appears identically across every page and contains four columns:

**Customer Support**: "How to Cancel" → `/help/how-do-i-cancel-my-subscription` | "Customer Support 24/7/365" → `/help`

**Legal**: Privacy Policy → `/privacy` | Terms & Conditions → `/terms` | Cookie Policy → `/cookie` | Refund Policy → `/terms#refund-policy`

**About Us**: Help → `/help` | Blog → `/blog` | Reviews → `/reviews` | Pricing → `/pricing`

**Work with us**: Affiliate program → `/affiliates`

Language selector: "English" dropdown (10+ languages supported, locale prefixes: `/ja`, `/it`, `/fr`, `/de`, `/ru`, `/uk-UA`, etc.)

Copyright: "Copyright © 2024-2026 myIQ™. All rights reserved. All trademarks referenced herein are the properties of their respective owners. The test is for entertainment or educational purposes only and is not a substitute for professional evaluation."

### Company information
- **Support email**: help@myiq.com
- **Escalation email**: escalations-leader@myiq.com
- **Mailing address**: 2093 Philadelphia Pike #3129, Claymont, DE 19703, United States (virtual mailbox/registered agent address)
- **Governing law**: Malta (Section 17.5 of Terms)
- **Parent company**: Cerebrum IQ (CerebrumIQ); sister sites include my-iq.com, myiq.co.uk, GeniusIQ
- **No legal entity name publicly disclosed**

---

## Page 1: Homepage (myiq.com/)

**Page title**: "Want to Know Your Real IQ Score?" | SEO: "IQ Test Online | Official IQ Test | myIQ"

**Meta description**: "Take our accurate online IQ test in just 15 minutes. Get your instant IQ score, detailed analysis, and percentile ranking. Professionally designed intelligence assessment."

### Hero section
**Headline**: "Want to Know Your **Real IQ Score?**" (emphasis on "Real IQ Score" — likely styled with color/bold animation)

**Subheadline**: "Take our IQ test and unlock your path to self-discovery and development"

**Primary CTA**: "Start IQ Test Now" (large button)

**Secondary CTA**: "How It Works" (text link, smooth scrolls to `/#how-it-works`)

**Social proof strip** directly below hero CTA:
- 4 circular avatar images (`/images/rateToday/avatar1-4.webp`)
- Text: "Excellent user reviews"
- Dynamic counter: "**17645 IQ tests taken today!**" (number varies between page loads and languages — Japanese version showed 14811)

### "How it Works" section (3-step horizontal flow)
1. **"Take a Test"** — "Get an unbiased view of yourself"
2. **"Get Your Detailed Report"** — "Learn your strengths and discover areas for growth"
3. **"Begin Your Journey"** — "Start improving with expert courses and brain training"

### "Available Tests" section (4-card grid)

| Test | Duration | Questions | CTA |
|------|----------|-----------|-----|
| IQ / Intelligence Test | 15 minutes | 25 questions | "Start IQ Test Now" |
| Personality Type | 20 minutes | 90 questions | "Start Personality Test" |
| Love Style | 30 minutes | 120 questions | "Start Love Style Test" |
| Career | 25 minutes | 35 questions | "Coming Soon" (disabled) |

Section intro: "Each test reveals a new part of you. Start with intelligence, with more tests coming soon"

### "Boost Your Abilities" section
Heading: "Unlock your potential with our comprehensive training package"

**1. Expert Video Courses**: 20+ hours of courses • Easy-to-follow lessons • Learn at your own pace • Track your progress

**2. Brain Training Games**: Diverse cognitive training exercises • Progressive difficulty levels • Enhance 5 core mental skills: Memory, Logical reasoning, problem-solving mastery, focus and concentration

**3. Puzzles**: 150+ Intelligence-Boosting Puzzles • Smart Difficulty Progression • Master essential brain functions: Pattern Recognition, Strategic Thinking, Analytical Reasoning

### "What Will You Get" section (5 benefits with icons)
1. "Your IQ score with detailed breakdown showing how you performed"
2. "Complete cognitive profile revealing your strengths and natural thinking patterns"
3. "Brain exercises to explore your mental capabilities"
4. "More tests across career, relationships, and personal growth areas"
5. "Advanced reasoning challenges designed to uncover how you solve problems"

### "Trusted by Millions Worldwide" section
Three "Verified Customer" testimonial cards (dynamically loaded carousel). A scrolling banner/marquee of press logos: **Yahoo, Barchart, BENZINGA, The Globe and Mail** (sourced from paid press release syndication).

### "Community" section
"Follow us on social media for daily quizzes, challenges and brain teasers to keep your mind sharp" — CTA: "Follow us on social media"

### Pricing section ("Explore our plans")
"Discover our flexible offers and choose the one that best suits your learning and personal development journey."

**Card 1 — BI-WEEKLY SUBSCRIPTION: $14.99*/2 weeks**
- 7-day trial, auto-renews to bi-weekly plan thereafter
- Personalized IQ Certificate
- Comprehensive Cognitive Analysis
- Full Access to Development Tools
- CTA: "Get started"

**Card 2 — MONTHLY EXCELLENCE: $29.99*/month**
- Maximum Savings on Long-Term Growth
- Complete Cognitive Assessment Suite
- 20+ Hours of Expert-Led Courses
- Personalized Development Path
- CTA: "Get started"

Fine print: "*Visit our pricing page to find out more details." (links to `/en/pricing`)

### FAQ section (6 accordion items)
**"What if I'm not satisfied with the program?"** — "We're confident that you'll see the value and benefits of myIQ, but if you're not satisfied or you are experiencing technical issues, you might be eligible for refund. See our Refund Policy to learn more."

**"How do I cancel my subscription?"** — "Canceling is simple and takes less than a few minutes. Visit our Help Center and follow the instructions. You'll maintain access until the end of your current billing period."

**"How long does the IQ test take?"** — "Our IQ test takes up to 20 minutes to complete. Each test must be finished in one sitting and cannot be paused, as this ensures the most accurate results. Please plan for uninterrupted time before starting any test."

**"Can I retake tests?"** — "Yes! You can retake tests after completing recommended training modules to track your progress and improvement over time."

**"Can I access myIQ on multiple devices?"** — "Yes! Your subscription works across all devices - smartphones, tablets, and computers. Your progress automatically syncs everywhere you log in."

**"Is my data secure?"** — "We take your privacy seriously. Your data is stored securely and compliant with all applicable laws. Data is encrypted using bank-level security, and we never share your personal information with third parties. Your payment information is processed according to PCI-DSS industry standards. You can read more in our Privacy Policy."

### "Latest results" section
Dynamic feed showing recent IQ test scores from global users (loaded via JavaScript, content not statically available).

---

## Page 2: Start test page (myiq.com/start)

**Page title**: "myIQ: Start Your IQ Test" | SEO: "IQ Test | Get Your Official IQ Score Online"

**Meta description**: "Take our 25-question IQ test online. Get instant results and a detailed intelligence analysis. Professional assessment with skip & review options."

### Page content
- **Language selector**: Country flag (US) + "EN" dropdown at top
- **Heading**: "Get ready to start the IQ test!"
- **Instructions** (3 bullets):
  - "You will get 25 questions with growing difficulty"
  - "Select the right answer out of the 6 options"
  - "You can skip the question and return back later"
- **Gender selector**: Two buttons: "Male" | "Female" (appears to be required trigger to begin test)
- **Social proof**: "Today's average IQ score: 108"

**Design**: Clean, minimal layout. No pricing shown. Gender selection appears to function as the "start" trigger rather than a separate start button.

---

## Page 3: Sign-in page (myiq.com/sign-in)

**Page title**: "Log In to myIQ | Access Your IQ Test Results & Reports"

**Meta description**: "Welcome back! Please sign in to your account."

### Page content
- **Heading**: "Log In👋"
- **Subheading**: "Welcome back! Please sign in to your account."
- **Form**: Single email input field labeled "Email" → "Log In" button
- **Link**: "Don't have an account? Start a quiz" → `/start`
- **Divider**: "Or continue with"
- **Social auth buttons**: "Sign in with Google" | "Sign in with Microsoft"

**Key UX detail**: **Passwordless authentication** — no password field. Likely uses magic link (email code) or OAuth only. No CAPTCHA or 2FA visible.

---

## Page 4: IQ quiz interface (myiq.com/quiz)

**Page title**: "IQ Quiz Online | Check Your IQ Score"

The IQ test has **two phases**:

### Phase 1: Self-assessment pre-quiz (39 questions)
- Progress indicator: "1 of 39"
- Question format: Statements like "I like to solve complex problems"
- Answer options (5-point Likert scale): Strongly Agree | Agree | Neutral | Disagree | Strongly Disagree
- University logos displayed below: HARVARD, STANFORD, CAMBRIDGE, YALE, BERKLEY [sic], OXFORD

### Phase 2: Pattern recognition IQ test (25 questions)
- Visual/spatial pattern recognition with **6 answer options** per question
- Increasing difficulty
- Skip and return functionality
- **Adaptive timing** — timer adjusts based on answer speed
- Cannot be paused (must complete in one sitting)
- Clean, uncluttered interface with smooth transitions and auto-save

**From user reviews**: "Visual feedback during the test keeps users engaged rather than static questions." Transitions between pages are smooth. Works on desktop and mobile.

---

## Page 5: Personality test (myiq.com/start/personality-test → myiq.com/quiz/personality-test)

### Start page
- **Header**: "Personality Test by myIQ"
- **Heading**: "Get ready to discover your True Personality!"
- **Instructions**: "You will get 90 simple questions to complete" | "Select the option that best describes you" | "You can skip the question and return back later"
- **CTA**: "Start Test"
- **Social proof**: University logos row — HARVARD, STANFORD, CAMBRIDGE, YALE, BERKLEY, OXFORD

### Quiz page
- **Header**: "Personality Test by myIQ"
- **Progress**: "1 of 93" (3 more than advertised — likely includes validation items)
- **Question format**: Statements like "You easily connect with new people"
- **Answer options**: Strongly Agree | Agree | Neutral | Disagree | Strongly Disagree
- No timer visible

---

## Page 6: Love style test (myiq.com/quiz/love-language)

- **Header**: "Love Style by myIQ"
- **Question format**: Partial sentence stem like "I feel most loved when my partner"
- **Answer format**: Forced binary choice between two completions (e.g., "Offers comfort when I'm down" vs "Cuddles with me on the couch")
- ~120 questions, ~30 minutes to complete
- No visible progress indicator in the static content

---

## Page 7: Email capture pages (post-test conversion)

### IQ test email capture (myiq.com/email)
- **Heading**: "Discover Your IQ Potential!"
- **Subheading**: "Your Results Are Ready!"
- **Dynamic date**: "Calculated: [current date]"
- **Body**: "Enter your email to unlock your complete IQ analysis and personalized cognitive profile."
- **Form**: Email input + checkbox "I accept the Terms & Conditions and Privacy Policy" + CTA "See My Results"
- **Results teasers** (shown alongside form to create urgency):
  - "Completion Time: 0m 0s"
  - "Faster than 93% of test takers"
  - "Strongest Skill: Visual Perception"

### Personality test email capture (myiq.com/email/personality-test)
- **Header**: "Personality Test by myIQ"
- **Heading**: "Discover Your Personality Type!"
- **Body**: "Enter your email to unlock your complete Personality Type Profile. Gain valuable insights into your natural strengths, relationship patterns, and decision-making style."
- **Form**: Email input + Terms checkbox + CTA "Continue"

---

## Page 8: Results/paywall page (behind authentication — reconstructed from reviews)

After email capture, users encounter the **paywall**:

- **Countdown timer** at page top (starts at 7 minutes, resets to 2 minutes) creating urgency
- **Social proof notifications**: Names with country flags claiming others "just bought their results"
- **Initial offer**: $0.50–$0.99 (sometimes split into two micro-charges of 2× $0.50)
- **Free**: Nothing shown — the IQ score itself is fully gated
- **Paid (initial fee)**: IQ score number + branded IQ certificate + link to results via email
- **Paid (subscription)**: Full cognitive breakdown, percentile rankings, all additional tests, brain training, video courses, puzzles

### Results report contents (subscribers)
- IQ score with **category-by-category breakdown** (reaction time, logic, memory, concentration, speed)
- **Percentile comparisons** vs other test takers
- **Color-coded scores** and visual charts
- Based on **Cattell-Horn-Carroll (CHC) cognitive abilities theory** and **Stanford-Binet Intelligence Scale** methodology
- Plain-language explanations of strengths and weaknesses
- Downloadable **branded IQ certificate**
- No downloadable PDF report — detailed feedback only accessible within the dashboard

---

## Page 9: Dashboard (behind authentication — reconstructed from reviews)

The subscriber dashboard contains:

- **IQ Results**: Full cognitive profile with category breakdowns
- **Brain Training Games**: Interactive exercises targeting memory, logical reasoning, problem-solving, focus, concentration with progressive difficulty levels
- **150+ Puzzles**: Pattern recognition, strategic thinking, analytical reasoning with smart difficulty progression
- **20+ Hours of Expert Video Courses**: Self-paced with progress tracking
- **Additional Tests**: Personality Type, Love Style (Career coming soon)
- **Progress Tracking**: Track improvements across reaction time, pattern recognition, memory over multiple sessions
- **Test Retakes**: Available after completing recommended training modules
- **Daily challenges**: Logic puzzles and brain teasers
- **Cross-device sync**: Progress syncs across all devices

**UX description from users**: "No overwhelming dashboard or cluttered UI" — clean and purposeful. Gamification elements with unlockable quizzes. One user: "I signed up just to get my score, figured I'd cancel. Then I found myself doing the logic puzzles every day."

---

## Page 10: Pricing page (myiq.com/en/pricing)

The pricing page could not be directly fetched (client-side rendered), but the full pricing structure is confirmed through Terms & Conditions references and third-party reviews with screenshots:

### Trial
- **7-day trial**: $0.99 (sometimes $0.50 or $1.00 depending on region/campaign)
- Auto-converts to selected subscription rate after trial ends

### Weekly plans

| Plan | Price |
|------|-------|
| Basic | $9.99/week |
| Standard | $11.99/week |
| Plus | $12.99/week |
| Premium | $14.99/week |

### Monthly plans

| Plan | Price |
|------|-------|
| Starter | $14.99/month |
| Plus | $29.99/month |
| Pro | $39.99/month |
| Premium | $59.99/month |
| Ultimate | $69.99/month |

### Quarterly plans

| Plan | Price |
|------|-------|
| Premium Quarterly | $39.99/quarter |

**Payment methods**: Credit card, Google Pay, Apple Pay, PayPal. Prices vary by region (sales tax, VAT, currency conversion). All plans auto-renew until cancelled.

---

## Page 11: Affiliates page (myiq.com/affiliates)

The affiliates page exists (linked in footer under "Work with us: Affiliate program") but could not be directly fetched due to client-side rendering. No third-party source documented the page contents. The program is confirmed active based on sponsored editorial content appearing on sites like Analytics Insight, Israel National News, and SafeSearchKids. **No commission rates, cookie durations, or payout structures were publicly documented.**

---

## Page 12: Help center (myiq.com/help)

### Structure
Organized into 4 categories with emoji icons:

**🏦 Subscription Management** (3 articles):
1. "Cancelling your subscription" → `/help/how-do-i-cancel-my-subscription`
2. "Does my subscription automatically renew?" → `/help/does-my-subscription-automatically-renew`
3. "Updating email address" → `/help/updating-email-address`

**🧡 Billing & Payments** (3 articles):
1. "Where is my refund?" → `/help/where-is-my-refund`
2. "I didn't authorize a subscription or recurring charge" → `/help/i-didnt-authorize-a-subscription-or-recurring-charge`
3. "I was unaware of the charges" → `/help/i-was-unaware-of-the-charges`

**🦸‍♀️ Legal & Policies** (4 links): Privacy Policy, Terms & Conditions, Cookie Policy, Refund Policy

**💪 Connect with myIQ Support** (1 link): Contact myIQ Support → `/help/contact-myiq-support`

### Full help article text

**"Canceling your subscription"**: "To cancel your subscription, feel free to use our Cancellation Portal (/cancellation). Login using your email address and confirmation code. Proceed with the cancelation option. ✅ When you cancel a subscription you'll still be able to use your subscription for the time you've already paid. If you require any assistance or have any questions, feel free to reach out to our support team at help@myiq.com."

**"Does my subscription automatically renew?"**: Explains all subscriptions auto-renew per Terms Section 6.1 ($0.99 trial → selected rate). Welcome email includes subscription terms, upcoming charges, trial duration, post-trial rate, cancellation instructions. References Sections 6.3 (automatic billing, price lock guarantee), 6.4 (auto-renew until cancelled), and 7.3 (no refunds for partial/unused periods after renewal). Self-service cancellation portal at `/cancellation`.

**"Where is my refund?"**: References Section 7 (Refund Policy) and 7.4 (3 business days processing, up to 5-10 depending on bank). Currency conversion cases per Section 7.5.2: exchange rates set by bank, conversion fees non-refundable. Refunds to original payment method only.

**"I didn't authorize a subscription or recurring charge"**: Full explanation of trial-to-subscription flow. Day 1-7: $0.99 trial. Day 8+: selected subscription rate. References Sections 4.1 (authorization), 6.1 (trial), 6.2 (plans), 6.3 (PCI-DSS processing), 6.4 (auto-renew).

**"I was unaware of the charges"**: "myIQ is a premium subscription-based service. To create an myIQ account, it's essential to provide your email address and select a payment method. You'll also be prompted to choose a subscription type, which will be displayed on the screen. Please be aware that you won't be able to proceed without selecting a subscription plan and agreeing to it."

**"Contact myIQ Support"**: "Our customer support is also available 24/7 and you can expect a response within a few hours. It might take longer on the weekends and bank holidays... You may also contact us over email at help@myiq.com or mail us at: 2093 Philadelphia Pike #3129, Claymont, DE 19703, United States."

---

## Page 13: Blog (myiq.com/blog)

**Heading**: "Our Blog"
**Subheading**: "Explore the world of IQ tests with MyIQ's blog. Discover history, benefits, and tips on boosting cognitive skills through insightful articles"

Only **2 blog posts** exist, both by **Jaydon Curtis** (avatar: images.myiq.com/jaydon.png), both dated **Wed Jan 14 2026**:

**Post 1: "What's the Average IQ"** — Covers IQ definition, Stanford-Binet/Wechsler scales, bell curve scoring (85-115 average range, 15-point standard deviation), regional variations, and promotes MyIQ as the recommended testing platform. ~800 words.

**Post 2: "10 countries with lowest IQ in 2024"** — Lists Sierra Leone, Liberia, Mozambique, Ethiopia, Nigeria, Guinea, Haiti, Mali, Burkina Faso, Somalia with socioeconomic context for each. Promotes MyIQ testing throughout. ~600 words.

Both posts include a "Read This Next" cross-link and a bottom CTA: "Discover your true IQ score" → `/start`. Card-based layout with large featured images. No categories, tags, search, or pagination.

---

## Page 14: Reviews page (myiq.com/reviews)

**Page title**: "Real myIQ Reviews & Success Stories" | "myIQ Test Reviews | Real User Experience & Feedback"

**Heading**: "myIQ Consolidated User Reviews & Ratings"

**Intro**: "Explore aggregated myIQ reviews from multiple platforms. Our curated collection includes user feedback, ratings, and insights from sources like Trustpilot and Reddit, helping you make an informed decision about this cognitive enhancement supplement."

**Rating display**: "5 • (Based on 501 reviews)" with star breakdown percentages and "Write a Review" CTA. Sort options: "Most recent | Highest rating | Most Helpful".

**Note**: Actual review text is dynamically loaded via JavaScript and not available in static fetch. The **self-reported 5-star/501-review rating contrasts sharply with external platforms**: Trustpilot shows 105,162 reviews at ~4 stars, ProductReview.com.au shows 1.1/5 from 100 reviews, and ScamDoc gives a 1% trust score.

---

## Page 15: Legal pages (reconstructed from help articles and third-party sources)

The Privacy Policy (`/privacy`), Terms & Conditions (`/terms`), and Cookie Policy (`/cookie`) pages are client-side rendered and could not be directly fetched. The Terms structure has been reconstructed from the site's own help articles which extensively quote specific sections:

### Terms & Conditions — confirmed sections

**Section 4.1 (Account & Authorization)**: Covers user authorization for automatic payments and subscription renewals upon signup.

**Section 6.1 (Trial Period)**: "All subscriptions begin with a 7-day trial period for $0.99, which automatically converts to your selected subscription rate after the trial period ends." Day 1-7: $0.99 total. Day 8+: selected subscription rate. Option to cancel before standard rate begins.

**Section 6.2 (Subscription Plans)**: Outlines all weekly ($9.99–$14.99), monthly ($14.99–$69.99), and quarterly ($39.99) plans. Rates may vary by location due to tax/VAT/currency conversion.

**Section 6.3 (Payment Processing)**: PCI-DSS compliant. Automatic billing on renewal dates. Price lock guarantee for existing subscribers.

**Section 6.4 (Auto-Renewal)**: All subscriptions auto-renew until cancelled. Must cancel before renewal to avoid charges. Self-service portal at `/cancellation`.

**Section 7 (Refund Policy)**: Eligibility defined within this section.

**Section 7.3**: "There are no refunds for partial or unused subscription periods after renewal."

**Section 7.4**: Refund processing takes 3 business days, appearing in accounts within 1-2 business days (up to 5-10 depending on bank).

**Section 7.5.2 (Currency Conversion)**: Exchange rates set by user's bank. Bank conversion fees non-refundable.

**Section 17.5 (Governing Law)**: "These terms are governed by and construed in accordance with the laws of Malta. Any legal action or proceeding arising out of or relating to these terms shall be exclusively filed in the Courts of Malta."

---

## The complete UX funnel from discovery to subscription

The end-to-end user journey follows a textbook quiz funnel pattern:

**Step 1 — Discovery**: Social media ads (Instagram, Facebook, TikTok) featuring an IQ test hook. Clean, professional landing page with strong social proof (dynamic test counter, avatars, press logos, university names).

**Step 2 — Test start** (`/start`): Gender selection, 3 instruction bullets, average IQ score display. Frictionless entry — no account or payment required.

**Step 3 — Pre-assessment** (`/quiz`): 39 Likert-scale self-assessment questions building engagement and investment.

**Step 4 — IQ test**: 25 adaptive pattern-recognition questions with 6 options each. Increasing difficulty. Smooth transitions, auto-save, visual feedback.

**Step 5 — Email capture** (`/email`): Results teased but locked. Shows completion time, percentile, strongest skill. Requires email + terms acceptance.

**Step 6 — Paywall/payment**: Countdown timer (7→2 minutes). Live social proof notifications. Initial fee $0.50–$0.99 (sometimes split into two micro-charges). This enrolls the user in a 7-day trial.

**Step 7 — Results delivery**: IQ score, branded certificate, basic report. Detailed breakdown accessible only in dashboard.

**Step 8 — Subscription activation**: After 7 days, selected plan auto-charges ($9.99/week to $69.99/month). Welcome email with terms sent at signup (frequently hits spam).

**Step 9 — Ongoing engagement**: Dashboard with brain games, puzzles, video courses, additional tests, daily challenges, progress tracking, test retakes.

### Design and visual notes across the site
The site presents a **clean, modern, professional aesthetic** — described consistently across reviews as "polished," "not cluttered," and "builds trust from the first screen." The design uses a modern sans-serif typeface, optimized WebP imagery, and a likely dark/deep primary color palette with bright accent CTAs. Card-based layouts for tests and pricing. Accordion patterns for FAQ. Carousel for testimonials. Mobile-responsive throughout. The overall design philosophy prioritizes conversion optimization with trust signals (university logos, press badges, dynamic counters, verified customer labels) layered throughout every stage of the funnel.

---

## External reputation and review landscape

| Platform | Reviews | Rating |
|----------|---------|--------|
| Trustpilot (myiq.com) | 105,162 | ~4 stars |
| Reviews.io | 1,578 | 4.53 |
| RealReviews.io | 44 | 4.3 |
| ProductReview.com.au | 100 | 1.1/5 |
| ScamDoc | — | 1% trust score |
| BBB Scam Tracker | Listed | Reported scam |
| myiq.com/reviews (self) | 501 | 5/5 |

The dominant complaint theme across all negative reviews is **unwitting subscription enrollment** after paying the small initial fee. Positive reviews frequently praise the test experience, clean UI, and brain training content but are suspected by multiple sources of including fabricated entries. Multiple positive editorial reviews (SafeSearchKids, Israel National News, 1000Logos) appear to be sponsored/paid content rather than organic coverage.