---
name: product-copywriting
description: Write, edit, and audit in-app product UI copy (not marketing or landing pages). Use whenever the user asks for product microcopy, page headers, subtitles, empty states, button labels, tooltips, banners, confirmation modals, error messages, form helper text, settings descriptions, or to review/improve software interface copy.

---
# Product Copywriting

Write clear, effective in-app product UI copy that matches the product's voice and helps users act without friction. This skill is strictly for inside-the-product interfaces, not landing pages or marketing campaigns.

## When to Use

- Writing new in-app UI copy (page headers, subtitles, buttons, tooltips, banners, empty states, modals, error states, settings, onboarding)
- Auditing or rewriting existing product copy that feels wordy, vague, repetitive, or overly AI-generated
- Reviewing UI screenshots or mockups for copy clarity and tone consistency

## Step 1: Always Ask for the Voice First

Never guess the tone. Before writing or editing any UI copy (unless the user already specified the voice in the current conversation), always ask what voice they want and offer concrete app examples as reference points:

- **Stripe-like:** Clear, utility-first, direct, zero fluff
- **Linear-like:** Ultra-minimal, crisp, technical, drops every unnecessary word
- **Notion-like:** Warm, approachable, helpful, light personality
- **Slack-like:** Friendly, human, conversational, mildly witty
- **Duolingo / Discord-like:** Playful, energetic, expressive

Once the user picks a style (or names another product), apply it consistently across all copy.

## Core Principles

1. **Prioritize clarity over cleverness.** Users should immediately understand what a page, button, or setting does. Personality is welcome when it fits the chosen voice; ambiguity is not.
2. **Lead with action, not noun fragments.** Start subtitles, instructions, and CTAs with concrete verbs ("Create", "Manage", "Track", "Send"). Avoid lazy fragments ("Emails to your members.", "Members' payments and payouts.") or vague filler ("How your workspace is doing.").
3. **Eliminate repetition across adjacent elements.** Never repeat the same phrase across a banner title, body, and CTA (e.g., "Set up your payout account" / "Set up payouts to..." / "[Set up payouts]"). Each layer should add new information: what to do, why it matters, and the action.
4. **Cut AI-isms and filler.** Eliminate marketing hype and cliché phrasing ("seamlessly", "effortlessly", "supercharge", "unlock", "elevate", "one X at a time").
5. **Drop redundant product names.** When the user is already inside the app, omit the product or workspace name unless disambiguating between multiple workspaces, surfaces, or integrations.
6. **Be specific about objects.** Use exact domain nouns ("invite campaigns", "webhooks", "payouts") instead of vague words ("people", "things", "items").
7. **Use sentence case by default.** Apply sentence case to headers, subtitles, buttons, and labels unless the product's design system uses title case.

## Terminology & Action Consistency

Keep verbs and nouns consistent across the entire product so users never have to guess what an action does:

- **Delete vs. Remove:** Use *Delete* when an object is permanently destroyed ("Delete project"). Use *Remove* when unlinking an object that still exists elsewhere ("Remove member from team").
- **Cancel vs. Dismiss:** Use *Cancel* to abort an in-progress action or modal. Use *Dismiss* to close a notification, toast, or banner.
- **Create vs. Add:** Use *Create* when making something new ("Create campaign"). Use *Add* when attaching an existing item or entry ("Add member", "Add payment method").
- **Save vs. Update:** Use *Save* (or *Save changes*) for form edits. Reserve *Update* for explicit version or billing changes.
- **Lock domain nouns:** Never mix synonyms for the same concept (e.g., "Workspace", "Team", and "Organization"). Match whatever the codebase already uses and stick to it.

## Full State Coverage

When writing copy for a feature, screen, or component, cover the relevant UI states instead of only the happy path:

- **Default:** Header, subtitle, and primary CTA.
- **Loading:** Present-participle action verb ("Creating campaign...", "Saving changes..."). Avoid generic "Loading..." when the action is known.
- **Empty (first-time):** State what is missing in plain, object-first language ("No payments yet", not "No member has paid yet"), followed by one clear sentence on how it populates or what to do next.
- **Empty (filtered/search):** Confirm no matches were found and offer a quick reset ("No campaigns match 'Berlin'. Clear filters").
- **Success toast:** Short, past-tense confirmation without filler ("Campaign created", "Changes saved" — skip "successfully!").
- **Error / Permission denied:** State what went wrong and the exact next step to fix it. Never blame the user.

## UI Element Playbook

- **Page headers:** 1 to 3 words. Name the object or section ("Campaigns", "Analytics", "Broadcasts", "Finance").
- **Page subtitles:** One concise verb-first sentence stating what the user can do on that screen.
- **Button labels:** 1 to 3 words, verb + noun ("Create campaign", "Revoke key", "Save changes"). Avoid generic labels like "Submit" or "OK".
- **Banners & callouts:** Title states the action or status, body states the reason or requirement, CTA triggers the action — with zero repeated phrasing across the three.
- **Confirmation modals:** Name the exact destructive action in the title and state the concrete consequence in the body. Match the primary button to the action ("Delete project", not "Yes").
- **Helper text & tooltips:** Add constraints, formats, or side effects that are not obvious from the label. Never repeat the label.

## Common Anti-Patterns & Fixes

**Vague / casual subtitle**
- Bad: "How Acme Workspace is doing."
- Good: "Track member growth and community activity."

**Noun-fragment subtitle**
- Bad: "Emails to your members."
- Good: "Create, send, and track email broadcasts to members."

**Repetitive banner (Title / Body / CTA)**
- Bad: "Set up your payout account" / "Set up payouts to sell paid tiers and tickets." / "[Set up payouts]"
- Good: "Connect a payout account" / "Required to sell paid tiers and event tickets." / "[Set up payouts]"

**Awkward empty state**
- Bad: "No member has paid yet"
- Good: "No payments yet. Payments will appear here once members buy a tier or ticket."

**Confirmation modal**
- Bad: "Are you sure you want to permanently say goodbye to this API key?"
- Good: "Revoke API key? Requests using this key will immediately fail."

**Error message**
- Bad: "Oops! Something went wrong with your email."
- Good: "Invalid email address. Enter an email in the format name@domain.com."

## Workflow

1. **Confirm voice:** If not already provided, ask the user which voice/app style to match.
2. **Identify the UI surface & states:** Determine the element type (subtitle, banner, modal, empty state, error, CTA) and whether surrounding states (loading, filtered empty, toast) are needed.
3. **Draft and prune:** Write the functional baseline, apply the chosen voice, enforce verb/noun consistency, eliminate cross-element repetition, and cut every word that does not add clarity or intentional tone.
4. **Deliver tight options:** Lead with the single best recommendation. Offer at most 2 to 3 concise variations only if there is a meaningful tradeoff. When auditing a full screen or screenshot, also flag any nearby copy issues (repetitive banners, weak empty states, inconsistent labels) concisely.

## Gotchas

- **Do not confuse product UI with marketing copy.** Even in a playful voice, in-app copy should help users complete tasks, not pitch the product.
- **Avoid exclamation marks in routine UI.** Keep errors, settings, and destructive confirmations calm and direct.
- **Clarity beats extreme brevity.** If dropping a word makes an action ambiguous, keep the word.
