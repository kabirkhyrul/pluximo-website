# Pluximo site decisions and setup interview

## https://pluximo.com

Status: Complete

### Early 2027 working brief

- **First project.** Improve the homepage with a **Wedge + Ecosystem** layout: lead the hero with **Pluximo AI Editor** and a solid primary CTA, place a secondary link to browse all plugins, and show the job-organized plugin lineup immediately below the fold.
- **Homepage navigation.** Below the AI Editor hero, organize the wider plugin lineup by the job a visitor wants to do (building a contact form, protecting checkout, displaying a filterable gallery, etc.), with clear links to each product page.
- **Homepage success measure.** Track two numbers separately: (1) share of homepage visitors reaching the **AI Editor** sales page (primary) and (2) share reaching other product pages (secondary).
- **AI Editor sales page.** Speak first to WordPress freelancers, agencies, and AI-comfortable site admins who already use tools like Claude Code, Codex, Cursor, or Antigravity. Differentiate on direct CLI workflow (`plxai`), no third-party cloud relay, unlimited tool calls, and lower token burn than MCP plugins. The main action remains the 14-day trial with payment details visible beside the button (trial-model change deferred). Buying a paid plan is the main conversion goal.
- **Wider audience and goal.** Serve busy WordPress owners and administrators, freelancers, and agencies alongside nontechnical owners. Use the product showcase to help visitors become long-term customers.
- **AI Editor safety and proof.** Make built-in guardrails mandatory above the fold and in a dedicated safety section: draft-by-default creates, `broken_blocks` / `broken_json` write rejection, DB dry-run + 100-row cap, and direct local trust with no third-party cloud relay. Pair with a short CLI-to-WordPress clip plus explicit WP/PHP/Elementor/Gutenberg compatibility badges and a visible changelog link.
- **Brand voice and live-edit guardrails.** Write in plain, hype-free English accessible beyond pure developers (concrete commands, clear limits, no AI buzzwords). Lock the existing logo, URL slugs, Freemius checkout hooks/links (`FS.Checkout` and plan URLs), and analytics/tracking scripts unless explicitly authorized.
- **Activation and loyalty path.** Focus on Day-0 activation plus a multi-plugin value ladder: put a 5-minute first-edit quickstart in the Freemius welcome email and docs, embed the self-service Freemius Customer Portal on `pluximo.com`, and cross-sell AI Editor to existing free plugin users (such as `Pluximo Form Blocks` on WordPress.org).
- **Routine decisions.** During approved site work, choose reversible copy, layout, and CSS polish within those guardrails and summarize them afterward. Ask if a change affects scope, pricing, locked assets, or the agreed visitor action.

### Support and billing facts (confirmed 2026-12-13)

- **Reply expectation.** Use one promise site-wide: "We reply by email within one business day." Do not add 24-hour, live-chat, or fixed-hours claims.
- **Billing and licenses route.** Link "Manage billing or licenses" to the hosted Freemius customer portal (`https://users.freemius.com/`) until the portal is embedded on `pluximo.com`.
- **Release notes.** Take free-plugin versions and dates from WordPress.org changelogs and AI Editor dates from the Freemius "Deployed at" date. Never write unverified notes.

### AI Editor competitive landscape (2026)

- **WPVibe** (by SeedProd) — Hosted OAuth cloud-relay MCP connector. Free tier gives 100 tool calls/day; Pro starts at $99/yr (500 calls/day), scaling up to $899/yr. Friction: third-party relay and daily call caps. [WPVibe setup](https://wpvibe.ai/connect/), [WPVibe pricing](https://mcp.wpvibe.ai/pricing)
- **Easy MCP AI** (Themeisle) & **WSP MCP** — Free, self-hosted WordPress MCP plugins with no daily call caps, aimed at content/SEO users. Friction: MCP schema overhead (15k–55k tokens loaded upfront per session, 4x–32x more tokens than CLI in benchmarks).
- **Royal MCP** ($89/yr for 3 sites, unlimited calls) & **Respira** (paid, no free tier, draft/undo safety for page builders) — Paid self-hosted rivals targeting agencies and builders.
- **Elementor Angie / AI Engine** — In-dashboard or hybrid AI suites.

**Pluximo AI Editor wedge:** Direct local CLI (`plxai`) paired to the site after a one-time Terminal trust — no external cloud relay, no daily tool-call meter, and minimal CLI token overhead vs. heavy MCP schemas. Starts at $49/yr for one site; 14-day trial on Single Site and Professional plans. [Pluximo AI Editor](https://pluximo.com/premium-plugins/pluximo-ai-editor/), [Pluximo setup guide](https://pluximo.com/docs/connect-ai-agent/), [Pluximo trial FAQ](https://pluximo.com/docs/faq/)

### Recommended first pass

- Limit the first homepage pass to the hero, primary/secondary buttons, and job-organized product cards below the fold. Give **Pluximo AI Editor** the solid primary hero CTA and pair it with a secondary ghost/text link (such as **Browse all plugins**) to the job-based cards.
- On the sales page, show a short CLI-to-WordPress clip of one real edit from prompt to draft/result, lead with the built-in safety guardrails (`draft`-first, broken-block/JSON rejection, DB dry-run + 100-row cap, direct local trust), and display WP/PHP/Elementor/Gutenberg compatibility plus a visible changelog link. Keep payment requirement, billing timing, and cancellation terms visible beside the trial button. [Freemius trial documentation](https://freemius.com/help/documentation/selling-with-freemius/set-up-trials/)
- Track homepage clicks split into AI Editor clicks (primary) vs. other plugin clicks (secondary), and separately track trial starts, first successful WordPress edits, and paid plans.
- Check `pluximo.com` search indexing (Google currently returns zero indexed results for `site:pluximo.com`), add the 5-minute first-edit quickstart to Freemius welcome emails/docs, embed the Freemius Customer Portal, and add subtle AI Editor cross-sell touchpoints for free plugin users.

### Original setup interview

#### Primary audience

Question: Who should pluximo.com primarily serve?

Answer: Non-tech wordpress siteowners who use to hire freelancer for small edits, Freelancers and agencies managing client sites, WordPress site owners and administrators who does not time to focus on site and need automation

#### Main visitor action

Question: What should the site primarily encourage those visitors to do? The current theme promotes the free plugin catalog.

Answer: Buy a paid Pluximo AI Editor plan

#### Current priority

Question: What should we focus on first to help more of those visitors buy a paid AI Editor plan?

Answer: Overall manage pluximo products showcase ato customer, covert traffic to layal customer in ai era easrty 2027

#### Brand, content, and design constraints (Superseded — see Revision interview)

Question: What should future work on the Pluximo product showcase preserve or change?

Answer: Allow changes to the visual identity, copy, and layout where they help customers *(Superseded: use plain-English voice and lock logo, URL slugs, Freemius checkout hooks, and tracking scripts.)*

### Follow-up interview

Status: Complete

#### Homepage product priority (Superseded — see Revision interview)

Question: When Pluximo AI Editor and the wider plugin catalog compete for space on the homepage, which should lead?

Answer: Lead with the full product lineup and feature AI Editor prominently *(Superseded: use Wedge + Ecosystem — AI Editor hero + solid CTA, secondary link to job-based plugin cards below.)*

#### AI Editor sales audience (Superseded — see Revision interview)

Question: If the AI Editor sales page can speak most directly to one audience, which should it lead with?

Answer: Nontechnical site owners who hire freelancers for small edits *(Superseded: leads with freelancers, agencies, and AI-comfortable WP admins instead.)*

#### AI Editor sales page button

Question: What should the main button on the AI Editor sales page ask visitors to do?

Answer: Start the 14-day trial, with payment details required

#### First deliverable

Question: If we can improve just one part of the customer journey first, which should it be?

Answer: The homepage and how it guides visitors to the right product

#### Homepage navigation by customer need

Question: How should a first-time visitor find the right plugin on the homepage?

Answer: Start with the job they need done, such as editing their site, building a form, or protecting checkout

#### Homepage success measure (Superseded — see Revision interview)

Question: What should be the main sign that the homepage is doing a better job?

Answer: A higher share of homepage visitors reach a product page *(Superseded: track AI Editor sales-page clicks separately as primary, and other product page clicks as secondary.)*

#### Routine decisions during approved work

Question: During an approved site task, how should I handle open decisions about copy, layout, and visual details?

Answer: Choose reversible details and summarize them afterward. Ask if the change affects scope, pricing, or the agreed visitor action.

### Revision interview (web-researched audit)

Status: Complete

#### AI Editor primary audience and competitor wedge

Question: Who should the AI Editor sales page lead with, given that setup uses a local project folder + one-time Terminal trust while free zero-Terminal MCP rivals exist?

Answer: Lead with freelancers, agencies, and AI-comfortable WP admins — pitch direct CLI, no cloud relay, unlimited calls, and lower token cost vs MCP.

#### Trial and pricing friction (Deferred)

Question: How should the AI Editor offer handle trial and pricing friction for freelancers and agencies?

Answer: Deferred (skipped). Keeping the existing card-required 14-day trial on Single Site ($49/yr) and Professional plans for now; revisit after activation data or Freemius settings review.

#### Safety and trust signals

Question: Which safety and trust stack should be mandatory on the AI Editor sales page?

Answer: Lead with built-in guardrails (draft-default, broken-block rejection, DB dry-run cap, direct local trust) + short CLI-to-WP clip + compatibility & changelog.

#### Homepage focus and metrics

Question: How should the homepage balance Pluximo AI Editor against the full plugin lineup, and what should count as homepage success?

Answer: "Wedge + Ecosystem": AI Editor hero + solid CTA, secondary link to job-based plugin cards below, and track AI Editor clicks separately from other plugin clicks.

#### Brand voice and edit guardrails

Question: What brand voice and live-edit guardrails should answers.md enforce for future site edits?

Answer: Plain-English voice (broader than dev-only) + lock logo, URL slugs, Freemius checkout hooks, and tracking scripts.

#### Activation and loyalty path

Question: How should Pluximo turn new visitors and trial users into activated, repeat customers?

Answer: Day-0 activation + value ladder: put a 5-min first-edit quickstart in Freemius welcome emails/docs, embed the Freemius Customer Portal, and cross-sell AI Editor to free plugin users (e.g., Form Blocks).
