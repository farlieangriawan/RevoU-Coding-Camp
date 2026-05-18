# Requirements Document

## Introduction

Pingo is a SaaS booking and appointment-management platform targeting small-to-medium service businesses (5–100 staff). This document covers the requirements for a high-converting marketing landing page with the tagline "Bookings that book themselves." The primary conversion goal is a free 14-day trial signup; the secondary goal is a demo booking via Calendly. The page must be built with Next.js 14+ (App Router), TypeScript, Tailwind CSS, shadcn/ui, and Framer Motion, and must meet Lighthouse ≥ 95 across Performance, Accessibility, Best Practices, and SEO.

---

## Glossary

- **Landing_Page**: The public-facing marketing page at the root URL of the Pingo website.
- **Visitor**: An unauthenticated user browsing the Landing_Page.
- **Returning_Visitor**: A Visitor who has previously viewed the Landing_Page and returns to compare pricing or features.
- **Business_Owner**: A Visitor who intends to book a product demo via Calendly.
- **Screen_Reader_User**: A Visitor who navigates the Landing_Page using assistive technology such as a screen reader.
- **Navbar**: The sticky top navigation bar containing the Pingo logo, navigation links, and the primary CTA button.
- **Hero**: The above-the-fold section containing the headline, subheading, CTAs, social-proof line, and animated dashboard mockup.
- **Logo_Cloud**: The section displaying six grayscale customer logos with hover-color animation.
- **Feature_Grid**: The section displaying six feature cards (Smart Calendar, Automated Reminders, Online Payments, Staff & Resource Management, Customer CRM, Analytics Dashboard).
- **How_It_Works**: The three-step illustrated section (Sign up → Set availability → Get booked) with scroll-driven animation on desktop.
- **Use_Case_Tabs**: The tabbed section showing industry-specific content for Salons, Clinics, Tutors, and Studios.
- **Pricing_Section**: The section displaying three pricing tiers with a monthly/annual toggle and a feature comparison table.
- **Testimonials_Carousel**: The rotating carousel of three customer quotes with photo, name, business, and star rating.
- **FAQ_Section**: The accordion section containing six frequently asked questions.
- **Final_CTA_Banner**: The gradient-background section with a large headline and a single CTA button.
- **Footer**: The four-column link section with newsletter signup, social icons, language selector, and copyright.
- **Trial_Signup_Modal**: The modal form triggered by "Start free trial" CTAs, validated with React Hook Form + Zod.
- **Demo_Booking_Modal**: The modal containing the Calendly embed triggered by "Book a demo" CTAs.
- **Newsletter_Form**: The email subscription form in the Footer that writes to a Resend audience.
- **Cookie_Consent_Banner**: The banner requesting analytics opt-in before PostHog tracking is activated.
- **PostHog**: The analytics service used to track conversion events.
- **Resend**: The email delivery service used for newsletter signups.
- **Calendly**: The third-party scheduling service embedded for demo bookings.
- **next-intl**: The internationalization library supporting English (en) and Indonesian (id) locales.
- **Dark_Mode**: A full-page color scheme toggled via next-themes, respecting the user's OS preference.
- **Reduced_Motion**: A user OS preference (`prefers-reduced-motion: reduce`) that disables or minimizes animations.

---

## Requirements

### Requirement 1: Sticky Navigation Bar

**User Story:** As a Visitor, I want a persistent navigation bar at the top of the page, so that I can access key sections and start a free trial from anywhere on the page.

#### Acceptance Criteria

1. THE Navbar SHALL remain fixed to the top of the viewport as the Visitor scrolls the Landing_Page.
2. THE Navbar SHALL display the Pingo logo, navigation links (Features, Pricing, Use Cases, Customers, Docs, Login), and a "Start free trial" CTA button on viewports ≥ 1024px wide.
3. WHEN the viewport width is less than or equal to 768px, THE Navbar SHALL collapse the navigation links and CTA button into a hamburger menu icon.
4. WHEN the Visitor activates the hamburger menu icon, THE Navbar SHALL expand a full-width dropdown displaying all navigation links and the CTA button.
5. WHEN the Visitor clicks a navigation link, THE Landing_Page SHALL scroll smoothly to the corresponding section.
6. WHEN the Visitor clicks the "Start free trial" CTA button in the Navbar, THE Trial_Signup_Modal SHALL open.
7. WHILE the Visitor has scrolled more than 0px from the top of the page, THE Navbar SHALL apply a visible background blur and, independently, a shadow; each effect MAY be omitted individually based on browser capability or performance constraints.
8. THE Navbar SHALL render all interactive elements with a visible focus-visible ring to support keyboard navigation.

---

### Requirement 2: Hero Section

**User Story:** As a Visitor evaluating Pingo, I want a compelling above-the-fold hero section, so that I can immediately understand the product's value and take action.

#### Acceptance Criteria

1. THE Hero SHALL display an eyebrow tag, an H1 headline ("Bookings that book themselves."), a subheading describing the value proposition, a primary CTA ("Start free trial"), a secondary CTA ("Book a demo"), and a social-proof line ("Trusted by 5,000+ businesses").
2. THE Hero SHALL display an animated dashboard mockup to the right of the text content on viewports ≥ 1024px wide, and below the text content on viewports < 1024px wide.
3. WHEN the Visitor clicks the primary CTA in the Hero, THE Trial_Signup_Modal SHALL open and THE PostHog instance SHALL emit a `hero_cta_click` event. THE PostHog instance SHALL NOT emit a `hero_cta_click` event when the secondary CTA is clicked.
4. WHEN the Visitor clicks the secondary CTA in the Hero, THE Demo_Booking_Modal SHALL open.
5. WHERE Reduced_Motion is enabled, THE Hero SHALL display the dashboard mockup as a static image instead of an animation.
6. THE Hero SHALL render the H1 headline using the Cal Sans display font and body text using the Inter variable font.
7. THE Hero SHALL include a gradient orb background decoration using the brand gradient (from-indigo-500 to-violet-500).

---

### Requirement 3: Logo Cloud

**User Story:** As a Visitor evaluating Pingo, I want to see recognizable customer logos, so that I can trust that established businesses use the platform.

#### Acceptance Criteria

1. THE Logo_Cloud SHALL display exactly six customer logos rendered in grayscale by default.
2. WHEN the Visitor hovers over a logo, or WHEN a programmatic state change or accessibility tool triggers a color change, THE Logo_Cloud SHALL transition that logo from grayscale to full color within 300ms.
3. WHERE Reduced_Motion is enabled, THE Logo_Cloud SHALL display logos in grayscale without the hover transition animation.
4. THE Logo_Cloud SHALL render each logo using the `next/image` component with explicit `width`, `height`, and descriptive `alt` text.

---

### Requirement 4: Feature Grid

**User Story:** As a Visitor evaluating Pingo, I want to browse the platform's key features, so that I can assess whether Pingo meets my business needs.

#### Acceptance Criteria

1. THE Feature_Grid SHALL display exactly six feature cards: Smart Calendar, Automated Reminders, Online Payments, Staff & Resource Management, Customer CRM, and Analytics Dashboard.
2. THE Feature_Grid SHALL render each card with a Lucide React icon, a title, a one-line description, and a "Learn more" link.
3. THE Feature_Grid SHALL arrange cards in a 3-column grid on viewports ≥ 1024px (exactly), a 2-column grid on viewports ≥ 640px (exactly), and a 1-column stack on viewports < 640px.
4. WHEN the Visitor clicks a "Learn more" link on a feature card, THE Landing_Page SHALL navigate to the corresponding feature detail page or anchor.
5. THE Feature_Grid SHALL render each card with rounded-2xl corners, soft elevation shadow, and a subtle hover lift animation.
6. WHERE Reduced_Motion is enabled, THE Feature_Grid SHALL display cards without the hover lift animation.

---

### Requirement 5: How It Works Section

**User Story:** As a Visitor evaluating Pingo, I want to understand the onboarding process in simple steps, so that I can assess how quickly I can get started.

#### Acceptance Criteria

1. THE How_It_Works section SHALL display exactly three illustrated steps in order: "Sign up", "Set availability", and "Get booked".
2. WHILE the Visitor scrolls through the How_It_Works section on a viewport ≥ 1024px wide, THE How_It_Works section SHALL apply a sticky scroll-driven animation that progressively reveals each step.
3. WHEN the viewport width is less than 1024px, THE How_It_Works section SHALL display the three steps as vertically stacked cards without scroll-driven animation.
4. WHERE Reduced_Motion is enabled, THE How_It_Works section SHALL display all three steps simultaneously without scroll-driven animation, regardless of viewport width.
5. THE How_It_Works section SHALL render each step with an illustration, a step number, a title, and a short description; IF any individual element fails to render, THE How_It_Works section SHALL still display the step with the remaining available elements.

---

### Requirement 6: Use-Case Tabs

**User Story:** As a Visitor evaluating Pingo for my specific industry, I want to see tailored content for my business type, so that I can understand how Pingo applies to my use case.

#### Acceptance Criteria

1. THE Use_Case_Tabs SHALL display four tabs: Salons, Clinics, Tutors, and Studios.
2. WHEN the Visitor selects a tab, THE Use_Case_Tabs SHALL display the corresponding industry-specific screenshot, three bullet-point benefits, and a customer quote without a full page reload.
3. THE Use_Case_Tabs SHALL default to displaying the Salons tab on initial page load; the benefits and customer quote for the Salons tab SHALL only be visible after the tab is explicitly selected or rendered as the default active tab.
4. THE Use_Case_Tabs SHALL render tab content sourced from MDX files.
5. THE Use_Case_Tabs SHALL render each industry screenshot using the `next/image` component with explicit `width`, `height`, and descriptive `alt` text.
6. THE Use_Case_Tabs SHALL apply ARIA `role="tablist"`, `role="tab"`, and `role="tabpanel"` attributes to support screen reader navigation.

---

### Requirement 7: Pricing Section

**User Story:** As a Returning_Visitor comparing pricing, I want to view and compare all pricing tiers with a billing-period toggle, so that I can make an informed purchase decision.

#### Acceptance Criteria

1. THE Pricing_Section SHALL display three pricing tiers: Starter (Free), Pro ($29/mo), and Business ($79/mo).
2. THE Pricing_Section SHALL display a monthly/annual billing toggle; WHEN annual billing is selected, THE Pricing_Section SHALL display prices reduced by 20% and label the toggle as "Annual (Save 20%)".
3. THE Pricing_Section SHALL visually highlight the Pro tier with a "Most popular" badge and an elevated card style.
4. THE Pricing_Section SHALL display a feature comparison table below the tier cards listing all features and indicating availability per tier with checkmarks or dash icons.
5. WHEN the Visitor views the Pricing_Section, THE PostHog instance SHALL emit a `pricing_view` event.
6. WHEN the Visitor clicks a "Start free trial" button on any pricing tier, THE Trial_Signup_Modal SHALL open and THE PostHog instance SHALL emit a `signup_started` event with the selected tier as a property.
7. THE Pricing_Section SHALL render tier cards with rounded-2xl corners and the Pro tier card with the brand gradient border.
8. THE Pricing_Section SHALL be reachable via the "Pricing" navigation link in the Navbar.

---

### Requirement 8: Testimonials Carousel

**User Story:** As a Visitor evaluating Pingo, I want to read authentic customer testimonials, so that I can build confidence in the platform before signing up.

#### Acceptance Criteria

1. THE Testimonials_Carousel SHALL display exactly three customer testimonials, each containing a customer photo, full name, business name, star rating (1–5), and a quote.
2. THE Testimonials_Carousel SHALL auto-advance to the next testimonial every 5 seconds WHILE the Visitor is not interacting with the carousel.
3. WHEN the Visitor clicks a navigation dot or arrow control, THE Testimonials_Carousel SHALL display the corresponding testimonial (tracking it as explicitly displayed), pause auto-advance for 10 seconds, and confirm the testimonial is displayed before resuming.
4. WHERE Reduced_Motion is enabled, THE Testimonials_Carousel SHALL disable auto-advance and transition animations.
5. THE Testimonials_Carousel SHALL render customer photos using the `next/image` component with explicit `width`, `height`, and descriptive `alt` text.
6. THE Testimonials_Carousel SHALL apply ARIA `role="region"` with an accessible label and `aria-live="polite"` to announce slide changes to screen readers.

---

### Requirement 9: FAQ Section

**User Story:** As a Visitor evaluating Pingo, I want to find answers to common questions, so that I can resolve doubts without contacting support.

#### Acceptance Criteria

1. THE FAQ_Section SHALL display exactly six accordion items covering: pricing, integrations, cancellation, data migration, support, and mobile app availability.
2. WHEN the Visitor clicks an accordion item header, THE FAQ_Section SHALL expand that item to reveal its answer and collapse any previously open item.
3. THE FAQ_Section SHALL source its content from an MDX file.
4. THE FAQ_Section SHALL apply ARIA `role="region"`, `aria-expanded`, and `aria-controls` attributes to each accordion item to support screen reader navigation.
5. THE Landing_Page SHALL include JSON-LD structured data of type `FAQPage` in the document `<head>` containing all six FAQ items.

---

### Requirement 10: Final CTA Banner

**User Story:** As a Visitor who has scrolled to the bottom of the page, I want a final compelling call to action, so that I have one last opportunity to start a free trial.

#### Acceptance Criteria

1. THE Final_CTA_Banner SHALL display a large headline, a single "Start free trial" CTA button, and a "No credit card required." reassurance line.
2. THE Final_CTA_Banner SHALL render with a gradient background using the brand gradient (from-indigo-500 to-violet-500).
3. WHEN the Visitor clicks the CTA button in the Final_CTA_Banner, THE Trial_Signup_Modal SHALL open and THE PostHog instance SHALL emit a `signup_started` event.

---

### Requirement 11: Footer

**User Story:** As a Visitor, I want a comprehensive footer with links, newsletter signup, and language selection, so that I can find additional resources and set my preferred language.

#### Acceptance Criteria

1. THE Footer SHALL display four columns of links: Product, Company, Resources, and Legal.
2. THE Footer SHALL display a newsletter signup form (Newsletter_Form) with an email input and a submit button.
3. WHEN the Visitor submits the Newsletter_Form with a valid email address, THE Landing_Page SHALL send the email to the Resend audience via a server action; THE Newsletter_Form SHALL display a success confirmation message only IF the Resend API confirms the email was successfully added to the audience.
4. IF the Visitor submits the Newsletter_Form with an invalid email address, THEN THE Newsletter_Form SHALL display an inline validation error message without submitting the form.
5. THE Footer SHALL display social media icons linking to Pingo's social profiles.
6. THE Footer SHALL display a language selector allowing the Visitor to switch between English (en) and Indonesian (id) locales.
7. WHEN the Visitor selects a locale from the language selector, THE Landing_Page SHALL reload with all text content rendered in the selected locale via next-intl.
8. THE Footer SHALL display a copyright notice.

---

### Requirement 12: Trial Signup Modal

**User Story:** As a Visitor ready to sign up, I want a simple modal form to start my free trial, so that I can register quickly without leaving the page.

#### Acceptance Criteria

1. THE Trial_Signup_Modal SHALL display a form with fields for full name, business email, and business name, validated using React Hook Form and Zod.
2. IF the Visitor submits the Trial_Signup_Modal form with any required field empty or with an invalid email format, THEN THE Trial_Signup_Modal SHALL display field-level validation error messages without submitting the form.
3. WHEN the Visitor submits the Trial_Signup_Modal form with all valid inputs, THE Landing_Page SHALL POST the form data to the `/api/signup` stub endpoint via a server action and display a success state within the modal.
4. WHEN the Visitor submits the Trial_Signup_Modal form with all valid inputs, THE PostHog instance SHALL emit a `signup_started` event.
5. WHEN the Visitor presses the Escape key, clicks outside the modal, or activates the visible close button, THE Trial_Signup_Modal SHALL close.
6. THE Trial_Signup_Modal SHALL trap keyboard focus within the modal while it is open.
7. THE Trial_Signup_Modal SHALL apply `role="dialog"`, `aria-modal="true"`, and an accessible label to support screen reader navigation.

---

### Requirement 13: Demo Booking Modal

**User Story:** As a Business_Owner wanting to see a live demo, I want to book a demo directly from the landing page, so that I can schedule a call without leaving the site.

#### Acceptance Criteria

1. THE Demo_Booking_Modal SHALL embed the Calendly scheduling widget.
2. WHEN the Visitor completes a booking in the Calendly widget, THE PostHog instance SHALL emit a `demo_booked` event.
3. WHEN the Visitor presses the Escape key or clicks outside the modal, THE Demo_Booking_Modal SHALL close.
4. THE Demo_Booking_Modal SHALL trap keyboard focus within the modal while it is open.
5. THE Demo_Booking_Modal SHALL apply `role="dialog"`, `aria-modal="true"`, and an accessible label to support screen reader navigation.

---

### Requirement 14: Internationalization (i18n)

**User Story:** As a Visitor who prefers Indonesian, I want the landing page available in Bahasa Indonesia, so that I can evaluate Pingo in my native language.

#### Acceptance Criteria

1. THE Landing_Page SHALL support two locales: English (`en`) and Indonesian (`id`) via next-intl.
2. THE Landing_Page SHALL serve the `en` locale by default WHEN no locale preference is detected.
3. WHEN the Visitor selects the `id` locale, THE Landing_Page SHALL render all UI text, labels, and CTA copy in Bahasa Indonesia.
4. WHEN a translation key exists in `messages/en.json` but is absent from `messages/id.json`, THE CI pipeline SHALL flag the missing key as a build warning; THE build SHALL succeed despite the warning.
5. THE Landing_Page SHALL include `hreflang` link tags in the document `<head>` for both `en` and `id` locales.

---

### Requirement 15: Dark Mode

**User Story:** As a Visitor who prefers a dark color scheme, I want the landing page to respect my OS dark-mode preference, so that I can browse comfortably without eye strain.

#### Acceptance Criteria

1. THE Landing_Page SHALL support a Dark_Mode color scheme managed via next-themes.
2. WHEN the Visitor's OS preference is `prefers-color-scheme: dark`, THE Landing_Page SHALL apply the Dark_Mode color scheme on initial load without a flash of unstyled content (FOUC); IF OS preference detection fails or is delayed, THE Landing_Page SHALL render in light mode initially.
3. THE Landing_Page SHALL provide a theme toggle control in the Navbar allowing the Visitor to manually switch between light and Dark_Mode.
4. WHILE Dark_Mode is active, THE Landing_Page SHALL maintain WCAG 2.1 AA color contrast ratios for all text and interactive elements. THE Landing_Page SHALL also maintain WCAG 2.1 AA color contrast ratios WHILE light mode is active.

---

### Requirement 16: Cookie Consent and Analytics

**User Story:** As a Visitor, I want to control whether my usage data is tracked, so that my privacy preferences are respected before any analytics are collected.

#### Acceptance Criteria

1. THE Cookie_Consent_Banner SHALL be displayed to the Visitor on first page load WHEN no consent preference has been stored.
2. WHEN the Visitor accepts analytics via the Cookie_Consent_Banner, THE Landing_Page SHALL initialize the PostHog instance and begin tracking events.
3. WHEN the Visitor declines analytics via the Cookie_Consent_Banner, THE Landing_Page SHALL not initialize PostHog and SHALL not emit any tracking events.
4. THE Cookie_Consent_Banner SHALL store the Visitor's consent preference in a cookie so that the banner is not shown again on subsequent visits.
5. THE Landing_Page SHALL not load any third-party analytics scripts before the Visitor has accepted consent.

---

### Requirement 17: SEO and Metadata

**User Story:** As a search engine crawler, I want well-structured metadata and structured data, so that the Pingo landing page ranks highly and displays rich results in search engine results pages.

#### Acceptance Criteria

1. THE Landing_Page SHALL include a `<title>` tag, `<meta name="description">`, OpenGraph tags (`og:title`, `og:description`, `og:image`, `og:url`), and Twitter Card tags in the document `<head>`.
2. THE Landing_Page SHALL include a `sitemap.xml` file listing all public URLs.
3. THE Landing_Page SHALL include a `robots.txt` file allowing all crawlers to index the Landing_Page.
4. THE Landing_Page SHALL include JSON-LD structured data of type `Organization` and `Product` in the document `<head>`.
5. THE Landing_Page SHALL include JSON-LD structured data of type `FAQPage` in the document `<head>` containing exactly six FAQ items.
6. THE Landing_Page SHALL include `hreflang` link tags for `en` and `id` locales (see Requirement 14).

---

### Requirement 18: Performance

**User Story:** As a Visitor on a mobile device with a slow connection, I want the landing page to load quickly, so that I am not deterred by slow performance before evaluating Pingo.

#### Acceptance Criteria

1. THE Landing_Page SHALL achieve a Lighthouse Performance score ≥ 95 on both desktop and mobile profiles.
2. THE Landing_Page SHALL achieve a Largest Contentful Paint (LCP) < 2.0 seconds on a simulated 4G mobile connection.
3. THE Landing_Page SHALL achieve a Cumulative Layout Shift (CLS) score < 0.1.
4. THE Landing_Page SHALL achieve an Interaction to Next Paint (INP) < 200ms.
5. THE Landing_Page SHALL render all images using the `next/image` component with explicit `width` and `height`, AVIF and WebP format support, and Low-Quality Image Placeholder (LQIP) blur placeholders.
6. THE Landing_Page SHALL use static site generation (SSG) for all marketing page routes.
7. THE Landing_Page SHALL achieve Lighthouse Accessibility, Best Practices, and SEO scores ≥ 95.

---

### Requirement 19: Accessibility

**User Story:** As a Screen_Reader_User navigating the landing page, I want all content and interactions to be accessible via keyboard and assistive technology, so that I can evaluate Pingo without barriers.

#### Acceptance Criteria

1. THE Landing_Page SHALL comply with WCAG 2.1 Level AA for all content and interactive elements.
2. THE Landing_Page SHALL use semantic HTML elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `<h1>`–`<h6>`, `<button>`, `<a>`) throughout.
3. THE Landing_Page SHALL render all interactive elements with a visible `focus-visible` ring when navigated via keyboard.
4. THE Landing_Page SHALL provide descriptive `alt` text for all non-decorative images.
5. THE Landing_Page SHALL maintain a minimum color contrast ratio of 4.5:1 for normal text and 3:1 for large text in both light and Dark_Mode; both thresholds SHALL be met simultaneously.
6. WHEN the Screen_Reader_User navigates to the Testimonials_Carousel, THE Testimonials_Carousel SHALL announce slide changes via `aria-live="polite"`.
7. WHEN the Screen_Reader_User navigates to the FAQ_Section, THE FAQ_Section SHALL expose accordion state via `aria-expanded` attributes.
8. WHEN the Screen_Reader_User navigates to the Use_Case_Tabs, THE Use_Case_Tabs SHALL expose tab state via ARIA tab roles and `aria-selected` attributes.
9. THE Landing_Page SHALL include a visible skip-to-main-content link as the first focusable element on the page.

---

### Requirement 20: Security

**User Story:** As a security-conscious stakeholder, I want the landing page to follow web security best practices, so that visitors are protected from common web vulnerabilities.

#### Acceptance Criteria

1. THE Landing_Page SHALL set Content Security Policy (CSP) headers via Next.js configuration to restrict script, style, and frame sources.
2. THE Landing_Page SHALL store all third-party API keys (PostHog, Resend, Calendly) in environment variables and SHALL NOT expose them in client-side bundles.
3. THE Landing_Page SHALL avoid inline `<script>` tags where avoidable; WHERE inline scripts are required (e.g., theme initialization), THE Landing_Page SHALL include the corresponding CSP `nonce` or `hash`. WHERE no inline scripts are present, no nonce or hash is required.
4. THE Newsletter_Form server action SHALL sanitize all input to remove harmful content and SHALL separately validate the sanitized input before passing data to the Resend API; both steps are required.
5. THE Trial_Signup_Modal server action SHALL validate all input using Zod before posting to the `/api/signup` endpoint.

---

### Requirement 21: Tooling and Quality Gates

**User Story:** As a developer maintaining the Pingo landing page, I want automated quality gates, so that code quality, type safety, and test coverage are enforced on every commit and pull request.

#### Acceptance Criteria

1. THE repository SHALL include ESLint configured with `next/core-web-vitals` and `eslint-plugin-jsx-a11y` rules.
2. THE repository SHALL include Prettier for code formatting with a shared configuration file.
3. THE repository SHALL include Husky pre-commit hooks running lint-staged to execute ESLint and Prettier on staged files before each commit.
4. THE repository SHALL include Vitest and React Testing Library for component unit tests.
5. THE repository SHALL include a Playwright E2E test covering the happy path: load homepage → click hero CTA → Trial_Signup_Modal opens → submit form → success state is displayed.
6. THE repository SHALL include a GitHub Actions CI workflow that runs lint, type-check, unit tests, and build on every push and pull request.
7. THE repository SHALL include a `README.md` documenting setup instructions, available scripts, required environment variables, and Vercel deployment instructions.

---

### Requirement 22: Agent Hooks

**User Story:** As a developer working on the Pingo landing page, I want automated IDE hooks, so that common errors are caught immediately during development.

#### Acceptance Criteria

1. WHEN a file matching `app/**/*.tsx` is saved, THE development environment SHALL attempt to run a TypeScript type-check and report any type errors; IF the type-check process fails to run, THE development environment SHALL allow the save to proceed.
2. WHEN a new image file is added to the `/public` directory, THE development environment SHALL generate descriptive alt text suggestions for the image.
3. WHEN `messages/en.json` is saved, THE development environment SHALL compare its keys against `messages/id.json` and flag any keys present in `en.json` but absent from `id.json`.
