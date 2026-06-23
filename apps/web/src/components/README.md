# LibreLingo Web Components

This folder contains the refactored component architecture for the LibreLingo web app.

## Structure

- `layout/`
  - Visual page structure components and high-level UI containers.
  - Includes: `NavBar.svelte`, `Footer.svelte`, `Mascot.svelte`, `FanfareScreen.svelte`, `Hero/`

- `ui/`
  - Reusable primitive UI controls and general-purpose widgets.
  - Includes: `Button.svelte`, `Icon.svelte`, `Spinner.svelte`, `Card.svelte`, `Panel.svelte`, `Progress.svelte`, `ProgressBar.svelte`, `Stack.svelte`, `Hidden.svelte`, `ClampedText.svelte`, `Translate.svelte`, `Title.svelte`, `Heading.svelte`, `Logo.svelte`, `LicenseLogo.svelte`, `GitHubButton.svelte`

- `content/`
  - Page-level content containers and text presentation components.
  - Includes: `Page.svelte`, `MarkDownPage.svelte`, `Content.svelte`, `Columns.svelte`, `Column.svelte`

- `primitives/`
  - Minimal base building blocks with very narrow responsibility.
  - Includes: `LinkOrButton.svelte`

- `domain/`
  - Domain-specific components for course UI logic.
  - Includes:
    - `SkillCard/` (course skill cards)
    - `challenges/` (quiz and challenge UI)

## Notes

- The legacy folder and deprecated components have been removed.
- Active components were moved into their assigned folder according to the requested structure.
- Existing route and component imports were updated to continue working with the same API and behavior.
- No layout or interaction changes were introduced.
