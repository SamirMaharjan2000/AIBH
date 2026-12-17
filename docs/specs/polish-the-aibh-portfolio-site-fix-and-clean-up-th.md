# Polish the AIBH portfolio site (fix-and-clean-up, then visual/UX refresh)

## Goal
Polish the AIBH company portfolio site, a practice project that is not live, in two separate changes:
1. **Change 1, fix and clean up:** fix the bugs, tidy dependencies and config, write a real README and add tests.
2. **Change 2, visual and UX refresh:** keep the same look, but improve responsiveness and accessibility.

Change 1 is delivered as its own change before Change 2.

## Behaviour

### Change 1: Fix and clean up

**Route rename**
- `/industires` becomes `/industries` in `App.jsx` (about line 35) and in the navbar link in `src/constants/index.jsx` (about line 11).
- Visiting the old path `/industires` redirects to `/industries`.

**Contact form (keep EmailJS)**
- Root cause today: `ContactForm.jsx` (about line 27) checks `formData.message`, but the state holds `subject` and `description` and has no `message` key. The textarea is named `message`, `subject` has no input, and the reset on success writes a nonexistent `message` key. Submit therefore always shows "Please fill in all fields", and no email is sent.
- Make the form state, the inputs and the EmailJS template variables agree.
- Keep the variable names the inputs already send (`message` and the sender fields). This is my choice, because the EmailJS template is not visible in the repo. The README records it as an assumption to check against the real template.
- Validation:
  - Required fields must be non-empty. Whitespace-only counts as empty.
  - The email must have a valid format.
  - Errors appear inline next to the field, not through `alert()`.
  - When validation fails, no send is attempted.
- While a send is in flight, the submit button is disabled, which prevents double submits.
- On success, show a success state and reset the form.
- On failure, show a failure state, keep the user's input and re-enable the button.

**Configuration**
- The EmailJS service ID, template ID and public key move from hardcoded values to `VITE_` env vars. Exact variable names are my choice and are documented in `.env.example`.
- Add `.env.example`.
- If the env vars are missing, the form shows the failure state and does not crash. This is my choice.
- Add `.vite/` to `.gitignore` and remove the tracked `.vite/deps` files from git.

**Dependencies**
- Keep `lucide-react` as the only icon library.
- Migrate the imports from `react-icons`, `react-feather` and `@heroicons/react` to `lucide-react`, then remove those packages.
- Remove `express`, since no server code exists.
- Where a lucide equivalent does not exist, pick the closest icon (my choice) and list it in the PR description.

**README**
- Replace the Vite template with setup, env vars, scripts, test instructions and the EmailJS assumption above.

**Content and assets**
- Nothing content-related is deleted.
- The Pricing section, the `.ai` file and the duplicate PNG/SVG pairs are listed in the PR description for the developer's approval.

### Change 2: Visual and UX refresh (same look)
- Keep the dark theme and the yellow and blue accents.
- Remove the black card wrapper in `App.jsx`.
- Make the layout responsive.
- Fix spacing and contrast.
- Add accessibility:
  - Labels on form fields.
  - Visible focus states.
  - Meaningful `alt` text on images.
  - Support for `prefers-reduced-motion` that disables or reduces AOS and framer-motion animations.

## Contracts

**Routes**
| Path | Result |
|---|---|
| `/industries` | Industries page |
| `/industires` | Redirect to `/industries` |

**Contact form**
- Input fields: sender name, sender email and message. The `subject` field is included only if the inputs already send it. Final field names are taken from the existing inputs and must match the state.
- Output: one `emailjs` send call with the template variables above, using the service ID, template ID and public key from the env vars.
- UI states: idle, sending (button disabled), success, failure, and per-field validation errors.

**Env vars (names are my choice)**
- `VITE_EMAILJS_SERVICE_ID`
- `VITE_EMAILJS_TEMPLATE_ID`
- `VITE_EMAILJS_PUBLIC_KEY`

**Scripts**
- `npm test` runs Vitest.
- `npm run build` produces the Vite build.

## Tests
Vitest and React Testing Library, with `emailjs` mocked.

**Contact form**
- Submitting with empty fields shows inline errors, and no send is called.
- A whitespace-only required field is rejected.
- An invalid email shows an email error, and no send is called.
- A valid submit calls the mocked `emailjs` once with the expected variables, including `message`, shows the success state and clears the form.
- While the send is pending, the button is disabled.
- A rejected send shows the failure state, keeps the input and re-enables the button.

**Routes**
- `/industries` renders the industries page.
- `/industires` redirects to `/industries`.
- The navbar Industries link has `href` `/industries`.

**Pass criteria**
- `npm test` and `npm run build` both pass.
- The package removals do not break the build.

**Manual check:** a real EmailJS send once the developer adds their own keys.

## Out of scope
- A new palette or typography.
- A TypeScript or Next.js migration.
- A backend or server.
- Rewriting copy or content.
- Deleting any content or assets. These are only flagged for approval.
- Live EmailJS delivery in automated tests.

## Tech stack
- React, Vite and Tailwind CSS stay.
- Add Vitest and React Testing Library, which is my choice for the test runner and the component tests.
- Keep EmailJS, AOS and framer-motion as they are.
- `lucide-react` becomes the single icon library.
- Remove `express`, `react-icons`, `react-feather` and `@heroicons/react`.
