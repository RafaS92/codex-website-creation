# Website Creation Workflow

Workflow name: `website_creation_workflow`

Use this workflow when the user asks Codex to create a website through an approval-gated agent process.

## Core Rules

- Run one stage at a time.
- Stop after each stage and wait for explicit user approval.
- Save every stage output as an editable markdown document.
- Read the latest saved documents before continuing, because the user may edit them manually.
- Create one Stitch brief from the approved Discovery summary. Preserve the approved content, site structure, functionality, conversion priorities, and brand requirements through design revisions.
- Use user-provided links, screenshots, attached images, assets, and notes as context.
- Use Stitch MCP to create and refine one design after the user approves the Stitch brief. Retrieve final design files after the user confirms the design is ready.
- Treat Stitch screen-level data as required for visual fidelity. Design-system tokens alone are not enough to build from.
- Do not build code until the Codex handoff document is approved.

## Project Structure

For a project named `project-name`, use:

```text
website-projects/project-name/
  documents/
    00-questionnaire.md
    01-client-discovery-summary.md
    stitch-brief.md
    02-design.md
    03-codex-technical-handoff.md
    04-build-summary.md
```

## Stage Order

### 1. Discovery

Agent:

```text
agents/discovery_strategy_agent.md
```

Input:

```text
website-projects/project-name/documents/00-questionnaire.md
```

Output:

```text
website-projects/project-name/documents/01-client-discovery-summary.md
```

Stop after creating or updating the output. Wait for approval.

### 2. Google Stitch Brief

Trigger this only after `01-client-discovery-summary.md` is approved.

Agent:

```text
agents/stitch_brief_agent.md
```

Input:

```text
website-projects/project-name/documents/01-client-discovery-summary.md
```

Output:

```text
website-projects/project-name/documents/stitch-brief.md
```

Create one self-contained, copy-ready brief for the complete website. Define the page and section structure, approved content, interactions, concrete visual approach, asset use, and desktop and mobile requirements. Use the approved Discovery as the source of truth.

Stop after creating or updating the brief. Wait for approval.

### 3. Google Stitch Design

Trigger this only after the Stitch brief is approved.

#### Generate and refine one design

1. Find or create the project's Stitch project. Use the approved Stitch brief to generate one design for the entire website, in desktop and mobile. If a draft already matches the brief, refine it in place. Use the supplied assets when the generation tool accepts attachments. If an asset cannot be attached, use the brief's fallback and report where the original still needs to be placed.
2. If Stitch generates one viewport at a time, request the second as the responsive version of the first. Reuse the same design system when supported. Check the project for completed screens after a timeout before deciding how to proceed.
3. Verify the complete page or page set against the brief in both viewports. Check section order, alignment, typography, brand and asset use, navigation, primary calls to action, contrast, and mobile readability. For a single-page site, review the full scroll and check section links and their landing positions. Correct issues that diverge from the approved brief.
4. Share the Stitch project link for user review. Apply requested changes to the same design, verify both viewports, and return it for review. Wait for the user to confirm the design is ready.

If Stitch generation is unavailable, report the blocker and share the approved brief as the copy-ready fallback.

#### Document the final design

When the user comes back and confirms that the final Google Stitch design is ready:

1. Use the Stitch MCP to find the matching project and design.
2. Check what Stitch MCP data is available for the selected project.
3. Collect as much implementation-relevant source data as the MCP supports:
   - project metadata and selected/visible screen IDs
   - design system tokens and style guidelines
   - per-screen screenshots or rendered visual previews
   - per-screen generated HTML/CSS/component code, if available
   - per-screen layout structure, sections, component hierarchy, dimensions, imagery, and responsive variants
4. Save any MCP-provided screenshots, HTML, CSS, or structured screen exports under:

```text
website-projects/project-name/documents/stitch/
```

5. Create or update the standard Stitch design document at:

```text
website-projects/project-name/documents/02-design.md
```

The `02-design.md` file should be the source-of-truth design artifact for the single final website design produced in Google Stitch. It must capture the final screens, layout, visual system, components, typography, colors, spacing, imagery, interactions, responsive notes, and implementation-relevant design details available from Stitch.

Record the approved design and its source references in `02-design.md`.

`02-design.md` must include a `Stitch Fidelity Source Status` section with one of these statuses:

- `SCREEN_LEVEL_READY`: MCP or provided exports include enough per-screen screenshots, generated markup/code, or structured layout data to reproduce the approved design.
- `DESIGN_SYSTEM_ONLY_BLOCKED`: MCP only exposes theme/design-system data, screen IDs, or broad descriptions. Stop the workflow and ask the user for Stitch screenshots, generated HTML/code exports, or wait for MCP screen export support.
- `USER_EXPORT_READY`: the user supplied screenshots, HTML/code exports, or other screen-level references outside the MCP, and those files are saved under `documents/stitch/`.

Do not run the Codex Handoff stage unless the status is `SCREEN_LEVEL_READY` or `USER_EXPORT_READY`.

Stop after creating or updating `02-design.md`. Wait for design approval.

### 4. Codex Handoff

Agent:

```text
agents/codex_handoff_agent.md
```

Input:

```text
website-projects/project-name/documents/00-questionnaire.md
website-projects/project-name/documents/01-client-discovery-summary.md
website-projects/project-name/documents/02-design.md
```

Output:

```text
website-projects/project-name/documents/03-codex-technical-handoff.md
```

Stop after creating or updating the output. Wait for approval.

### 5. Website Build

Trigger this only after `03-codex-technical-handoff.md` is approved.

Build the website inside:

```text
website-projects/project-name/
```

Use these approved documents as source of truth:

```text
website-projects/project-name/documents/01-client-discovery-summary.md
website-projects/project-name/documents/02-design.md
website-projects/project-name/documents/03-codex-technical-handoff.md
```

Before building, verify that `02-design.md` has `Stitch Fidelity Source Status: SCREEN_LEVEL_READY` or `Stitch Fidelity Source Status: USER_EXPORT_READY`. If the status is `DESIGN_SYSTEM_ONLY_BLOCKED`, stop and ask for screen-level Stitch exports instead of building.

Once those checks pass, load the installed `senior-frontend` skill from `~/.codex/skills/senior-frontend/SKILL.md` before editing code. Apply its relevant component, accessibility, and performance guidance within the stack and design specified in the approved handoff.

After implementation, use `senior-frontend` to check functionality, code quality, UI accuracy, responsive behavior, accessibility, performance, maintainability, and production readiness. Compare the implementation with the Stitch screenshots or exports in `documents/stitch/` when those files exist. If the skill is unavailable, perform the same QA checks directly and record the fallback.

After QA, record the skill used and the verification results in the build summary:

```text
website-projects/project-name/documents/04-build-summary.md
```

## Trigger Behavior

If the user says `Run website_creation_workflow` with new project input:

1. Identify the project name.
2. Create `website-projects/project-name/documents/`.
3. Save the project input as `00-questionnaire.md`.
4. Run the Discovery stage.
5. Stop for approval.

If the user says `Approved. Continue website_creation_workflow`:

1. Inspect the existing project documents.
2. If Discovery was just approved and `stitch-brief.md` does not exist, run `agents/stitch_brief_agent.md`, save the brief, and stop for approval.
3. If the Stitch brief is approved and `02-design.md` does not exist, use Stage 3 to create or refine the design. Share the Stitch review link and wait for the user to confirm the design is ready.
4. If the user confirms that the final Stitch design is ready, use Stitch MCP to create or update `02-design.md` for that final design only and set the `Stitch Fidelity Source Status`.
5. If `02-design.md` exists and is approved, run the Codex Handoff stage only when the status is `SCREEN_LEVEL_READY` or `USER_EXPORT_READY`.
6. Continue to the next incomplete stage.
7. Stop after that stage.

If the user gives revision notes before approval:

1. Update the current stage document.
2. Stop for approval again.

If the user manually edits a document:

1. Read the edited document.
2. Use it as the current source of truth.
