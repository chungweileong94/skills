---
name: file-structure
description: Choose file locations when adding, extracting, moving, or sharing React components, component utilities, and server-only JavaScript or TypeScript modules. Use for file placement decisions, not general code cleanup.
---

# File structure

Place files by ownership, actual reuse, and runtime. Use the owning application's or package's source root, existing naming conventions, and framework boundaries. Do not reorganize unrelated files or add a workspace package just for sharing within one app. The paths below use `src/` as an example; omit it if the application uses the repository root for source.

## Components

| Owner or consumers | Put the file here |
| --- | --- |
| One component | Beside that component. A private child stays beside its owner even if the owner is globally shared. |
| One route and its private support files | Beside the route using its framework's safe colocation convention. For example, `app/orders/_components/order-summary.tsx` in Next.js App Router. If there is no safe in-route location, group the files by owner outside route discovery. |
| Independent routes or component ownership scopes | The owning application's shared `components/` directory, even when both consumers belong to the same feature. |
| General-purpose UI by design | The shared component directory immediately; reuse a subdivision like `components/ui/` when present. |

Count the consumers of the component itself. Multiple files in one ownership scope are not evidence of sharing, and neither is hypothetical reuse. Keep framework entry files in their reserved locations.

## Utilities

Keep component-specific helpers inline unless extraction helps, such as to test logic directly. Put extracted helpers and tests beside the owning component, for example `order-summary.utils.ts` and `order-summary.utils.test.ts`. Match the project's extensions and test conventions. Move private helpers and tests with their component. If a helper gains independent consumers, give it a purpose-based name in shared `lib/` or `utils/` rather than adding it to a generic utility file.

## Runtime boundaries

- Put extracted database access and secret-bearing or otherwise server-only helpers under the application's `server/` directory, even with one consumer. Keep framework entry files and route-local actions with their route; they can import from `server/`. For Next.js, use a route-local `_actions.ts` with `'use server'`; actions shared across ownership scopes can go in `server/actions/`.
- Keep React Server Components beside their owner. Apply the framework's actual boundary checks to extracted server-only modules (for example, `import 'server-only'` in Next.js). A folder name is not enforcement: check client imports through re-exports and dependencies, too.
- Keep browser-only code out of `server/` and universal modules. Runtime-neutral helpers can stay beside their owner or in shared `lib/` or `utils/` when independently reused.

After moving a file, update affected imports and exports and remove the old copy. Use the relevant project checks to confirm imports resolve, route behavior is unchanged, and client/server boundaries hold.
