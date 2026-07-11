---
name: uizze-ui-research
description: Ground web and iOS UI work in UIZZE references and validation. Use when users say "find UI references", "avoid AI UI slop", "review this UI against real patterns", or "create a design contract". Do NOT use for cloning another product or generic styling questions without a research or validation need.
license: CC-BY-4.0
metadata:
  author: UIZZE https://uizze.com
  version: '1.0.0'
---

# UIZZE UI Research

Use UIZZE to give coding agents real product-UI context before implementation. Turn observed patterns into a project-specific design contract, then validate the implementation without reproducing another product's brand or layout.

## Instructions

### Step 1: Define the decision to support

Identify the screen, flow, component, platform, and intended user outcome. Ask for the existing design system or product constraints when they are missing.

Expected output: a concise research brief with the UI decision to make and the constraints that matter.

### Step 2: Choose the available research path

Use the free public UIZZE catalog for browsing relevant web or iOS references. Use hosted MCP workflows only when UIZZE is already configured with a valid agent token. Never bypass access controls, request tokens in chat, or put credentials in source code.

Expected output: the smallest relevant set of reference screens, flows, components, or elements.

### Step 3: Extract transferable patterns

Study hierarchy, navigation, interaction states, spacing, density, progressive disclosure, and responsive behavior. Separate those patterns from brand-specific assets, copy, and exact layouts.

Expected output: a design contract with explicit acceptance criteria for the target project.

### Step 4: Implement and validate

Apply the contract using the target project's own design system and content. When an authorized UIZZE validation, audit, or critique workflow is available, use it before completion. Resolve relevant findings and run the normal project checks.

Expected output: a concrete list of changes or a validated implementation that meets the contract.

## Examples

### Example 1: Research an onboarding flow

User says: "Find UI references so this iOS subscription onboarding does not feel like AI UI slop."

Actions:

1. Search UIZZE for comparable real iOS onboarding flows.
2. Extract progressive-disclosure and permission-timing patterns.
3. Write a concise contract that fits the app's own components and brand.

Result: actionable onboarding constraints, not a copy of any reference product.

### Example 2: Review a settings screen

User says: "Review this web settings screen against real product patterns."

Actions:

1. Retrieve a small set of relevant settings references.
2. Compare hierarchy, form states, navigation, and feedback against a design contract.
3. Return the specific implementation changes required before release.

Result: a prioritized review grounded in observed patterns and the target project's system.

## Troubleshooting

### UIZZE hosted access is not configured

Use the free public catalog for research, or ask the user to configure authorized access for hosted workflows. Do not guess credentials or attempt to bypass the paid-access boundary.

### References are pushing the implementation toward imitation

Stop using exact visual details. Restate the transferable interaction or hierarchy pattern, then adapt it to the target project's own components, copy, and visual language.

## Limitations

- This skill does not replace user research, accessibility review, project tests, or human design judgment.
- It cannot enable hosted UIZZE MCP workflows without a valid authorized connection.
- It must not be used to reproduce another product's branding, proprietary copy, assets, or exact layout.
