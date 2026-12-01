---
name: product-copywriting
description: Write, edit, and audit in-app product UI copy (not marketing or landing pages). Use whenever the user asks for product microcopy, page headers, subtitles, empty states, button labels, tooltips, confirmation modals, error messages, form helper text, settings descriptions, or to review/improve software interface copy.
---

# Product Copywriting

Write clear, effective in-app product UI copy that matches the product's voice and helps users act without friction. This skill is strictly for inside-the-product interfaces, not landing pages or marketing campaigns.

## When to Use

- Writing new in-app UI copy (page headers, subtitles, buttons, tooltips, empty states, modals, error states, settings, onboarding)
- Auditing or rewriting existing product copy that feels wordy, unclear, or overly AI-generated
- Reviewing UI screenshots or mockups for copy clarity and tone consistency

## Step 1: Always Ask for the Voice First

Never guess the tone. Before writing or editing any UI copy (unless the user already specified the voice in the current conversation), always ask what voice they want and offer concrete app examples as reference points:

- **Stripe-like**: Clear, utility-first, direct, zero fluff
- **Linear-like**: Ultra-minimal, crisp, technical, drops every unnecessary word
- **Notion-like**: Warm, approachable, helpful, light personality
- **Slack-like**: Friendly, human, conversational, mildly witty
- **Duolingo / Discord-like**: Playful, energetic, expressive

Once the user picks a style (or names another product), apply it consistently across all copy.

## Core Principles

- **Prioritize clarity over cleverness.** Users should immediately understand what a page, button, or setting does. Personality is welcome when it fits the chosen voice; ambiguity is not.
- **Lead with action.** Start subtitles, instructions, and CTAs with concrete verbs ("Create", "Manage", "Send", "Configure").
- **Cut AI-isms and filler.** Eliminate marketing hype and cliché phrasing ("seamlessly", "effortlessly", "supercharge", "unlock", "elevate", "one X at a time").
- **Drop redundant product names.** When the user is already inside the app, omit the product or company name unless disambiguating between distinct surfaces or integrations.
- **Be specific about objects.** Use exact domain nouns ("invite campaigns", "webhooks", "API keys") instead of vague words ("people", "things", "items").
- **Use sentence case by default.** Apply sentence case to headers, subtitles, buttons, and labels unless the product's design system uses title case.

## UI Element Playbook

- **Page headers**: 1 to 3 words. Name the object or section ("Campaigns", "API keys", "Team").
- **Page subtitles**: One concise sentence stating what the user can do on that screen.
- **Button labels**: 1 to 3 words, verb + noun ("Create campaign", "Revoke key", "Save changes"). Avoid generic labels like "Submit" or "OK".
- **Empty states**: State what is missing in plain language, followed by one clear action to populate it.
- **Confirmation modals**: Name the exact destructive action in the title and state the concrete consequence in the body. Match the primary button to the action ("Delete project", not "Yes").
- **Error messages**: State what went wrong and how to fix it. Never blame the user.
- **Helper text & tooltips**: Add constraints, formats, or side effects that are not obvious from the label. Never repeat the label.

## Examples by Voice

### Page Subtitle

- Stripe-like: "Create and manage invite campaigns by city."
- Linear-like: "Manage invite campaigns by city."
- Notion-like: "Invite people to your workspace and track campaigns by city."

### Empty State

- Stripe-like: "No webhooks configured. Create a webhook to receive real-time event notifications."
- Linear-like: "No webhooks. Create one to receive events."
- Slack-like: "No webhooks here yet. Add one to start getting real-time updates."

### Confirmation Modal

- Stripe-like: "Revoke API key? Requests using this key will immediately fail."
- Notion-like: "Delete this draft? You won't be able to get it back."

### Error Message

- Stripe-like: "Invalid email address. Enter an email in the format name@domain.com."
- Slack-like: "That doesn't look like a valid email. Double-check for typos and try again."

## Workflow

1. **Confirm voice**: If not already provided, ask the user which voice/app style to match.
2. **Identify the UI surface**: Determine the element type (subtitle, modal, empty state, error, CTA) and user goal.
3. **Draft and prune**: Write the functional baseline, apply the chosen voice, and cut every word that does not add clarity or intentional tone.
4. **Deliver tight options**: Lead with the single best recommendation. Offer at most 2 to 3 concise variations only if there is a meaningful tradeoff.

## Gotchas

- **Do not confuse product UI with marketing copy.** Even in a playful voice, in-app copy should help users complete tasks, not pitch the product.
- **Avoid exclamation marks in routine UI.** Keep errors, settings, and destructive confirmations calm and direct.
- **Clarity beats extreme brevity.** If dropping a word makes an action ambiguous, keep the word.
