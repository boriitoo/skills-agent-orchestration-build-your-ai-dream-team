# Project Pulse Implementation Plan

## Summary

Build a lightweight, dependency-free static dashboard for Mona's team. It will load project records from JSON and display each project's name, owner, status, recent activity, and priority in accessible, responsive project cards.

Repository research found no existing application framework or app structure. The implementation should use the existing dashboard requirements and remain within the four implementation files below.

## File assignments

| File | Owner | Assignment |
|---|---|---|
| `app/index.html` | Coder | Create the semantic page structure, exact `Project Pulse` title, stylesheet and JSON references, card rendering, and visible loading, empty, and error states. Use `.dashboard` and `.project-card` hooks. |
| `app/styles.css` | Designer guides; Coder implements | Style the dashboard hierarchy, responsive cards, status and priority badges, readable spacing, contrast, keyboard focus, rounded corners, and shadows. |
| `app/project-data.json` | Coder | Define a top-level `projects` array with at least three representative records. Each record includes `name`, `owner`, `status`, `recentActivity`, and `priority`. |
| `.vscode/launch.json` | Coder | Add strict JSON for a deterministic VS Code launch: serve from `${workspaceFolder}/app` on port 5500 and open `/index.html`, not the directory listing. |

## Responsibilities

- **Planner:** Research requirements and repository patterns; identify dependencies, edge cases, open assumptions, and validation expectations; provide an actionable sequence with file ownership.
- **Designer:** Set the information hierarchy, card and badge treatments, responsive behavior, accessibility, contrast, and focus-state guidance. The Designer guides styles but does not implement HTML or JSON.
- **Coder:** Implement the assigned app files and launch configuration, follow the agreed data and class contracts, provide explicit loading failures, and validate the app and configuration.
- **Orchestrator:** Assign non-overlapping scopes, coordinate phase sequencing, integrate the work, verify the result, and report the outcome.

## Implementation phases and dependencies

1. **Agree on the data and markup contract — Coder.** Define the JSON fields and the card structure/classes used by the renderer and stylesheet. The renderer depends on this data contract.
2. **Create project data and dashboard structure — Coder.** Implement `app/project-data.json` and `app/index.html`. The page fetches the JSON, renders project cards, and handles loading, empty, and error states.
3. **Set visual and accessibility direction — Designer.** Use the agreed markup and data contract to specify hierarchy, badges, responsive behavior, and accessibility requirements.
4. **Implement styling — Coder, guided by Designer.** Build `app/styles.css` against the established page structure, including responsive layout and visible focus treatment.
5. **Add launch support — Coder.** Create `.vscode/launch.json`. It can be prepared independently of styling, but launch validation requires `app/index.html` to exist.
6. **Integrate and validate — Orchestrator coordinates; Coder checks.** Validate all four files together and report results before handoff.

## Parallel work decisions

- After the data and markup contract is agreed, the Designer can develop styling guidance while the Coder prepares the JSON data.
- Once card classes and field names are fixed, Coder can work on HTML/data and the launch configuration in parallel; the launch configuration does not depend on CSS.
- CSS implementation should follow the agreed markup and Designer guidance so selectors and visual decisions do not conflict.
- Integration checks must wait until all four assigned files are complete. Launch testing must wait for `app/index.html`.

## Expected behavior and edge cases

- The page prominently displays `Project Pulse` and loads project records from `project-data.json`.
- Each visible card presents the project's name, owner, status, recent activity, and priority. Status and priority remain understandable without color alone.
- The layout remains readable on narrow screens and handles long project names or activity text without breaking.
- Missing or malformed JSON produces a clear error state; an empty projects array produces a meaningful empty state.
- Do not show `undefined` or malformed labels when a record lacks an optional value.
- Use the static server for preview; loading JSON directly from a `file://` URL may be blocked by browser fetch restrictions.
- Use representative sample project names and status/priority values unless additional product requirements are supplied.

## Validation expectations

1. Confirm `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist.
2. Parse both JSON files with `python3 -m json.tool`.
3. Verify the HTML includes the title, stylesheet and data references, card hook, and visible status, activity, and priority fields.
4. Verify the CSS includes `.dashboard`, `.project-card`, responsive layout rules, rounded corners, and shadows; review focus visibility and text contrast.
5. Verify the data has a top-level `projects` array and the required fields in its records.
6. Verify the launch configuration uses `${workspaceFolder}/app`, serves on port 5500, and opens `http://localhost:%s/index.html`.
7. Launch the preview and confirm the page renders project data at `http://localhost:5500/index.html`; stop the server after checking.
8. Run `bash scripts/validate-exercise.sh` if present and report its result along with any manual validation limitations.

## Open assumptions

- The exact sample project names and statuses are not specified; use clearly representative data.
- At least three projects provide multiple cards for review; change that count if the product brief supplies a specific number.
- Priority and status values should be human-readable and consistently rendered. Use any repository convention if one is identified during implementation.
- Recent activity can serve as the concise contributor-facing context; no separate summary field is currently specified.
