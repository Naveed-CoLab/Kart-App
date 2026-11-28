## What this changes

<!-- One or two sentences. Link the issue if there is one: Fixes #123 -->

## How I tested it

<!-- Steps, or what you clicked through. Screenshots help for UI changes. -->

## Checklist

- [ ] `npm run build` passes (ESLint and the TypeScript check)
- [ ] Money logic stays on the server (`lib/guard.ts` or `lib/orders.ts`), never in a component or a prompt
- [ ] New API routes have a role check, input checks and, if they change something, the cross-site request check
- [ ] No keys, `.env.local` or `.data/` in the diff
