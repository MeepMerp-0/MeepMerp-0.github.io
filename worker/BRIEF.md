# Aki’s Worker-only brief

The public repository contains prompt rules and fictional test fixtures, not the production knowledge brief. Site copy and built-in quick answers are separate and remain public. Use the same approved brief across every provider; the selected model provider receives it as part of the prompt. Do not put material here that a public visitor must not learn.

The Worker reads `AKI_PUBLIC_BRIEF` from Cloudflare secrets. The value is a UTF-8 JSON string with exactly this shape (fictional example):

```json
{"facts":[{"topic":"Example project","summary":"A fictional inventory interface with a manual review step."}]}
```

Use only approved facts, including only the approved high-level INNERCIRCLE summary. Link contact inquiries to the site's Contact or WhatsApp controls rather than adding contact values. The validator rejects malformed, empty or oversized briefs, undeclared fields, and recognizable contact text. It cannot judge whether prose is approved or confidential; review each fact before provisioning. Keep the total at or below 5,120 bytes. Missing or invalid content stops model dispatch for chat, without falling back to the old dataset. Existing signed chat replies are no longer sent as context after the cutover; new replies continue to work in existing sessions.

## Verify before releasing

- On a non-main checkout, run `npm run aki:test`. Use the fictional value in `.dev.vars.example` for local development; never use the real brief in a public preview, in a `VITE_*` variable, or in Git. The tests capture all four model paths without calling live providers.
- Review the production brief and supply it through the Cloudflare secret binding. For a coordinated release, Cloudflare documents `wrangler versions upload --secrets-file` to stage code and secret together without switching traffic. The secrets file is a private JSON object mapping `AKI_PUBLIC_BRIEF` to the serialized brief string; keep it outside the checkout, with restricted permissions. Do not dump its contents into a terminal log or CI. The production config requires the new binding; a presence check alone does not guarantee valid content.
- Do not merge or push to main before the binding and cutover are ready; the current workflow deploys the Worker automatically and then deploys Pages. Review the clean candidate using isolated test data. For production, verify that only the clean Worker revision is active and that later CI deploys retain the binding. Use a clean or unavailable version for recovery rather than one with the old knowledge bundled. The Worker implements a Durable Object, so an uploaded version does not itself provide a Version URL for a smoke test.
- A new release does not remove old Git history or already distributed copies. If authorized separately, audit source and Pages history and check any separate historical Workers or previews. Older visitor-side transcripts are not erased by this change.

[Cloudflare secrets](https://developers.cloudflare.com/workers/configuration/secrets/) · [Worker version URL limitations](https://developers.cloudflare.com/workers/versions-and-deployments/version-urls/#limitations) · [GitHub sensitive-data removal](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
