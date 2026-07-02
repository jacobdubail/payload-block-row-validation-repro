# Payload repro: newly added block/array rows immediately show validation errors after a failed submit

Minimal reproduction for a Payload admin UI form-state bug: once a form has been
submitted with validation errors, every subsequently added blocks/array row
renders validation errors on its empty required fields immediately — before the
user has touched the row or re-submitted.

Built from `create-payload-app -t blank` (Payload 3.85.2, SQLite). The only
addition is a `pages` collection with a `layout` blocks field whose block has
two required fields (`src/collections/Pages.ts`).

## Setup

```sh
cp .env.example .env   # set PAYLOAD_SECRET to any value
pnpm install
pnpm dev
```

Open http://localhost:3000/admin and create the first user.

## Reproduction steps

1. Go to **Collections → Pages** and create a new page.
2. Under **Layout**, click **Add Layout** and choose **Text Block**. Leave its
   required fields (`heading`, `body`) empty.
3. Click **Save** — validation errors appear on the empty required fields, as
   expected.
4. Without changing anything else, click **Add Layout** again to add a second
   Text Block.

**Actual:** the newly added row's required fields immediately show validation
errors, even though the user hasn't interacted with the row or attempted to
save again.

**Expected:** no validation errors on the new row until the next submit
attempt.

## Cause

`showError` for a field is computed as `valid === false && submitted`. A failed
submit sets the form's `submitted` state to `true`, and `addFieldRow`
(`packages/ui/src/forms/Form/index.tsx`) only calls `setModified(true)` without
resetting `submitted`. A freshly added row's required fields are empty
(invalid), so with `submitted` still `true` the errors render instantly.

Proposed fix: https://github.com/payloadcms/payload/pull/17068
