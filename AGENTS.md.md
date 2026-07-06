# Kanban Project — Supply Chain Workflow Tracker MVP

## Product Direction

Build a modern Kanban-style Supply Chain Workflow Tracker as a web app.

The application is an MVP focused on tracking real-world supply chain issues, risks, tasks, and mitigation progress. The final result must feel like a slick, professional, polished SaaS product while keeping the feature set intentionally simple.

Each card represents one supply chain issue, task, risk, shipment problem, inventory concern, production blocker, supplier follow-up, or operational action item.

## Core MVP Goal

Create a single-board Kanban web app with a gorgeous UI/UX, smooth drag-and-drop interactions, dummy data, and a right-side detail panel for card information.

The app must remain simple, fast, elegant, and easy to understand.

## Business Requirements

- The app must be a Kanban-style project management web app.
- The app must have only one board.
- The board must have exactly 5 columns.
- The 5 columns must be renameable.
- The app must open with dummy supply chain data already populated.
- Users must be able to drag and drop cards between columns.
- Users must be able to add a new card to any column.
- Users must be able to delete an existing card.
- Users must be able to click a card and edit its details in a right-side panel.
- Do not add archive, search, filter, authentication, collaboration, backend, database, notifications, or extra dashboards.
- The highest priority is a simple but premium UI/UX.

## Board Structure

Use a single board with 5 default columns:

1. Backlog
2. Identified
3. In Progress
4. Mitigation
5. Resolved

Columns may be renamed by the user, but the app must always remain a single-board, five-column Kanban.

## Card Requirements

### Minimal Card View on Board

Cards displayed on the board should remain visually clean and minimal.

Show only:

- Card title
- Optional flag indicator
- Subtle visual cue for priority if it improves clarity without clutter

Do not overload cards with full descriptions, attachments, long metadata, or activity logs.

### Card Detail Panel

Clicking a card must open a right-side detail panel.

Requirements:

- Use a side panel, not a modal popup.
- The board must remain visible while the panel is open.
- The detail panel should feel like a professional SaaS inspector panel.
- The panel should be smooth, responsive, and easy to scan.

### Core Editable Fields

Each card must support:

- Editable title
- Editable description

### Supply Chain Context Fields

Each card must include:

- Type: `shipment`, `inventory`, `production`, `supplier`, `other`
- Priority: `low`, `medium`, `high`
- Owner: text field

### Attachments

Attachments are mocked only. No backend upload is required.

Support:

- Add supporting document metadata
- Store attachment name
- Store attachment type

Do not implement real file upload, storage, or download.

### Flags and Highlights

Each card can have only one active flag at a time:

- `flagged`
- `attention`
- `critical`

The active flag must display both:

- On the board card
- Inside the detail panel

### Notes and Activity Log

Each card must support append-only notes.

Requirements:

- Notes are simple text entries.
- Users can add notes.
- Existing notes do not need editing.
- Keep the activity log lightweight and readable.

## Required User Actions

Implement only these actions:

- Add card
- Delete card
- Rename column
- Drag card between columns
- Open card detail panel
- Edit card title
- Edit card description
- Edit card type
- Edit card priority
- Edit card owner
- Set or clear one active flag
- Add mocked attachment metadata
- Add append-only note

Do not add any extra product functionality unless explicitly requested.

## Constraints

- No persistence.
- No authentication.
- No backend.
- No database.
- No real-time collaboration.
- No real file uploads.
- No archive.
- No search.
- No filters.
- All state must be in-memory.
- Keep the app as simple as possible.

## Technical Details

- Implement as a modern Next.js app.
- The app must be client-rendered.
- Create the Next.js app inside a subdirectory named `frontend`.
- Use TypeScript.
- Use popular, stable libraries.
- Use a modern drag-and-drop library such as `@dnd-kit`.
- Use a clean component structure.
- Include a proper `.gitignore`.
- Keep the README minimal and useful.
- Do not over-engineer the architecture.

## Suggested Structure

Create a simple structure similar to:

```txt
frontend/
  app/
  components/
    Board.tsx
    Column.tsx
    KanbanCard.tsx
    DetailPanel.tsx
    AddCardForm.tsx
  lib/
    data.ts
    types.ts
  styles/
  package.json
  README.md
```

This is a suggestion, not a requirement. Prefer clarity over unnecessary abstraction.

## Visual Direction

The UI should feel like a premium 2026 SaaS workflow tool.

Use:

- Clean dashboard layout
- Professional header
- Polished Kanban columns
- Smooth drag-and-drop feedback
- Subtle shadows
- Soft borders
- Balanced spacing
- Clean typography
- Clear visual hierarchy
- Elegant empty states
- Smooth hover states
- Responsive layout for desktop, tablet, and mobile
- Right-side detail panel with strong organization

Avoid:

- Clutter
- Heavy gradients
- Random animations
- Overly playful visuals
- Low-contrast text
- Too many colors
- Feature creep
- Emojis

## Color Scheme

Use this color palette consistently:

- Accent Yellow: `#ecad0a` for accent lines and highlights
- Blue Primary: `#209dd7` for links and key sections
- Purple Secondary: `#753991` for submit buttons and important actions
- Dark Navy: `#032147` for main headings
- Gray Text: `#888888` for supporting text and labels

Use neutral backgrounds and clean surfaces so these colors feel premium rather than overwhelming.

## UX Principles

- Keep the board visually clean.
- Push complexity into the detail panel.
- Make interactions fast and smooth.
- Keep card scanning simple.
- Make priority and flags visible but not distracting.
- Make the app feel finished even though it is an MVP.
- No feature creep.
- Every UI element must have a clear purpose.

## Dummy Data Requirements

The app must load with realistic dummy supply chain cards.

Example card themes:

- Delayed shipment from supplier
- Low inventory risk
- Production line material shortage
- Supplier quality issue
- Pending mitigation plan
- Resolved logistics incident

Dummy data should demonstrate:

- All 5 columns
- Different priorities
- Different card types
- Some flagged cards
- Some notes
- Some mocked attachments

## Testing Requirements

Add practical testing without overcomplicating the project.

Include:

- Basic unit tests for core state operations where useful
- Integration or end-to-end testing with Playwright or a similar tool
- Tests for adding cards
- Tests for deleting cards
- Tests for opening the detail panel
- Tests for editing a card
- Tests for moving a card between columns

Fix defects found during testing before considering the MVP complete.

## Implementation Strategy

### Phase 1 — Planning and Scaffolding

Success criteria:

- Create the `frontend` Next.js project.
- Add TypeScript.
- Add `.gitignore`.
- Install required libraries.
- Define core types for board, columns, cards, flags, notes, and attachments.
- Create initial dummy data.

### Phase 2 — Core Kanban Board

Success criteria:

- Render the single board.
- Render all 5 columns.
- Render dummy cards.
- Add card creation.
- Add card deletion.
- Add column renaming.
- Add drag-and-drop movement between columns.

### Phase 3 — Detail Panel

Success criteria:

- Clicking a card opens a right-side panel.
- The board remains visible.
- The panel allows editing title and description.
- The panel allows editing type, priority, owner, and flag.
- The panel supports mocked attachments.
- The panel supports append-only notes.

### Phase 4 — Visual Polish

Success criteria:

- Apply the required color scheme.
- Improve spacing, typography, cards, buttons, and inputs.
- Add smooth hover and transition states.
- Ensure the UI feels modern, premium, and professional.
- Ensure responsive behavior on desktop, tablet, and mobile.

### Phase 5 — Testing and Final Review

Success criteria:

- Run unit tests.
- Run Playwright or equivalent integration tests.
- Fix all detected defects.
- Run lint/build checks.
- Confirm the app runs locally.
- Confirm the MVP matches all requirements.

## Coding Standards

- Use idiomatic modern React and Next.js.
- Use the latest stable approaches available in the installed libraries.
- Keep code clean and readable.
- Keep components focused.
- Avoid unnecessary defensive programming.
- Avoid unnecessary abstractions.
- Do not add features outside the MVP.
- Keep README concise.
- Do not use emojis anywhere in the app, code comments, README, or UI copy.

## Definition of Done

The project is complete only when:

- The app runs successfully.
- The Kanban board works with dummy data.
- Cards can be added, deleted, edited, and dragged between columns.
- Columns can be renamed.
- The right-side detail panel works correctly.
- Supply chain fields, flags, mocked attachments, and notes work in-memory.
- The design feels slick, professional, and polished.
- The app remains simple and free of feature creep.
- Tests pass.
- Build/lint checks pass.
- The server can run locally and is ready for user review.

## Final Response Required From the AI Agent

When finished, report:

- Files created
- Files modified
- Features implemented
- Tests added
- Errors found
- Errors fixed
- How to run locally
- How to test locally

Do not mark the task complete until the app is built, tested, and ready to run.
