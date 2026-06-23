# LibreLingo Svelte Refactoring - Diff Overview

## Summary of Changes

### File Moves (59 deleted + 58 new/reorganized)

#### Deleted Files (Legacy & Restructured)
- ✅ All files from `legacy/` folder removed:
  - `components/legacy/DeprecatedButton.svelte`
  - `components/legacy/DeprecatedFooter.svelte`
  - `components/legacy/DeprecatedNavBar/` (all variants)
  - `components/legacy/Mascot.svelte`

- ✅ All files moved from root `components/` to new folders:
  - 17 UI components → `components/ui/`
  - 5 layout components → `components/layout/`
  - 5 content components → `components/content/`
  - 11 challenge components → `components/domain/challenges/`
  - 6 skill card components → `components/domain/SkillCard/`
  - 1 primitive component → `components/primitives/`

#### New Folder Structure
```
apps/web/src/components/
├── README.md (documentation)
├── layout/
│   ├── NavBar.svelte
│   ├── Footer.svelte
│   ├── Mascot.svelte
│   ├── FanfareScreen.svelte
│   └── Hero/
│       ├── Hero.svelte
│       └── Backdrop.svelte
├── ui/
│   ├── Button.svelte
│   ├── Icon.svelte
│   ├── Spinner.svelte
│   ├── Card.svelte
│   ├── Panel.svelte
│   ├── Progress.svelte
│   ├── ProgressBar.svelte
│   ├── Stack.svelte
│   ├── Hidden.svelte
│   ├── ClampedText.svelte
│   ├── Translate.svelte
│   ├── Title.svelte
│   ├── Heading.svelte
│   ├── Logo.svelte
│   ├── LicenseLogo.svelte
│   ├── GitHubButton.svelte
│   └── HorizontalScroller.svelte
├── content/
│   ├── Page.svelte
│   ├── MarkDownPage.svelte
│   ├── Content.svelte
│   ├── Columns.svelte
│   └── Column.svelte
├── primitives/
│   └── LinkOrButton.svelte
└── domain/
    ├── SkillCard/
    │   ├── SkillCard.svelte
    │   ├── Buttons.svelte
    │   ├── Summary.svelte
    │   ├── ContentCenter.svelte
    │   ├── ContentLeft.svelte
    │   └── ImageSet.svelte
    └── challenges/
        ├── ChallengeScreen.svelte
        ├── ChallengePanel.svelte
        ├── ListeningChallenge.svelte
        ├── ShortInputChallenge.svelte
        ├── Phrase.svelte
        ├── Option.svelte
        ├── Options.svelte
        ├── DeckChallenge/
        ├── OptionChallenge/
        ├── ChipsChallenge/
        └── InputFieldWithVirtualKeyboard/
```

### Import Path Updates (7 route files modified)

All component imports in routes were updated to reflect new paths:

**Old Import Patterns:**
```typescript
import Button from 'components/Button.svelte';
import NavBar from 'components/NavBar.svelte';
import Hero from 'components/Hero/Hero.svelte';
```

**New Import Patterns:**
```typescript
import Button from 'components/ui/Button.svelte';
import NavBar from 'components/layout/NavBar.svelte';
import Hero from 'components/layout/Hero/Hero.svelte';
```

### Affected Route Files
- `apps/web/src/routes/+page.svelte` (9 imports updated)
- `apps/web/src/routes/course/[courseName]/+page.svelte` (6 imports updated)
- `apps/web/src/routes/course/[courseName]/skill/[skillName]/+page.svelte` (2 imports updated)
- `apps/web/src/routes/course/[courseName]/skill/[skillName]/introduction/+page.svelte` (2 imports updated)
- `apps/web/src/routes/imprint/+page.svelte` (2 imports updated)
- `apps/web/src/routes/privacy/+page.svelte` (2 imports updated)
- `apps/web/src/routes/dev/index.svelte` (1 import updated)

### Component-to-Component Import Updates

All component files that import other components were updated to use correct paths:

**Examples:**
- `components/ui/Button.svelte`:
  - Old: `import LinkOrButton from './primitives/LinkOrButton.svelte'`
  - New: `import LinkOrButton from '../primitives/LinkOrButton.svelte'`

- `components/domain/SkillCard/Buttons.svelte`:
  - Old: `import Button from 'components/Button.svelte'`
  - New: `import Button from 'components/ui/Button.svelte'`

- `components/layout/Footer.svelte`:
  - All imports updated to use full `components/ui/...` or `components/layout/...` paths

## Breaking Changes

**None.** All functionality, layout, and interactivity remain identical:
- No component props were changed
- No event handlers were modified
- No CSS/styling was altered
- No component behavior was changed
- All imports continue to work with new absolute paths

## Duplicates & Consolidation

**No exact duplicates were found.** Each component served a unique purpose:
- `Button.svelte` (modern) vs `DeprecatedButton.svelte` (legacy) → Kept only modern `Button.svelte`
- `NavBar.svelte` (new) vs `DeprecatedNavBar/` (legacy) → Kept only `NavBar.svelte`
- `Footer.svelte` (new) vs `DeprecatedFooter.svelte` (legacy) → Kept only `Footer.svelte`
- `Mascot.svelte` (new) vs legacy variant → Kept only current `Mascot.svelte`

## File Statistics

| Category | Count |
|----------|-------|
| Components moved | 58 |
| Legacy components deleted | 5+ |
| Route files updated | 7 |
| Component-to-component imports updated | 27+ |
| New folders created | 5 |
| README.md added | 1 |

## Validation

✅ All imports corrected and validated
✅ No broken relative paths remain
✅ Legacy components fully removed
✅ No component functionality altered
✅ All routes updated to new paths
