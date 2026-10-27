# Model selection in the web UI

This page collects the open issues and earlier work on letting users choose LLMs per run in the webapp.

> **Snapshot as of 2026-10-27.** This is a point-in-time summary and is not kept up to date. Check the linked issues for current status.

## Where things stand

The model is an operator setting. `AUTODISCOVERY_MODEL`, plus the optional `AUTODISCOVERY_BELIEF_MODEL` and `AUTODISCOVERY_VISION_MODEL` overrides, applies to every run, and run setup has no model picker.

The job layer already accepts a per-run choice. [`build_job_args`](https://github.com/allenai/asta-autodiscovery/blob/fda86289/packages/autodiscovery_jobs/src/autodiscovery_jobs/backends/base.py#L64-L72) takes `model`, `belief_model`, `vision_model` and `embedding_model`, and falls back to the environment only when they're absent. What's missing is everything above it: the UI, run metadata, and forwarding at submit.

## Issues

### [#127 — Choose the model per run in the webapp](https://github.com/allenai/asta-autodiscovery/issues/127) (open)

The main issue. Proposed shape:

- **Run setup UI:** a model picker, optionally with per-role pickers for belief and vision, defaulting to the operator's configured models.
- **Run metadata:** record `model` / `belief_model` / `vision_model`. Submit forwards them to the job, and the run's parameters view and forks show and carry them.
- **Operator allow-list:** a deployment setting listing which models users may pick, defaulting to just the configured ones. On a hosted, multi-user deployment, free choice would let any user spend the operator's provider budget on any model.
- **Validation at submit:** reject a model outside the allow-list, or one whose provider credentials the deployment lacks, with a 400 rather than a failed job. The API deliberately doesn't import litellm, so the check uses the operator's list, not litellm's registry.

Open questions:

- Should the allow-list carry display names or pricing hints for the picker, or is cost shown elsewhere? (See #70 and #143.)
- Do embedding models belong in the picker? (See #145.)

### [#145 — Choose dedupe and its embedding model per run in the webapp](https://github.com/allenai/asta-autodiscovery/issues/145) (open)

The same idea for hypothesis deduplication. The webapp never turns on `--dedupe`, so webapp runs can't use it. Proposed: a dedupe toggle under Advanced settings, an embedding model picker shown when the toggle is on, and the same record-in-metadata, forward-at-submit and reject-with-400 flow as #127.

Open questions:

- Should it share #127's allow-list or have its own?
- Are embedding dimensions implied by the model name, or does some provider need them set explicitly?
- Should dedupe be on by default when an embedding model is configured?

### Related

- [#143 — Show a run's estimated LLM cost in the webapp](https://github.com/allenai/asta-autodiscovery/issues/143) (open). Relevant if the picker shows cost.
- [#70 — Replace the hand-maintained LLM price table with litellm's cost data](https://github.com/allenai/asta-autodiscovery/issues/70) (open). A possible source for pricing hints.
- [#67 — Consistent LLM provider/model selection via litellm naming conventions](https://github.com/allenai/asta-autodiscovery/issues/67) (closed). Introduced litellm-qualified `<provider>/<model>` names and removed the default model. Model names in the picker and allow-list should follow this convention.

## Prior art

Two PRs, both closed without merging, prototyped parts of this as part of broader local/desktop work:

- [#60 — Add headless local runtime backend](https://github.com/allenai/asta-autodiscovery/pull/60) stored model fields in run metadata and forwarded them at submit.
- [#61 — Add local desktop UI and provider onboarding](https://github.com/allenai/asta-autodiscovery/pull/61) added run-setup pickers ([`RunSetup.tsx` L442–526](https://github.com/allenai/asta-autodiscovery/blob/f3b22cf1447023123c3247ba37013106c4cb8660/ui/src/app/runs/components/RunSetup.tsx#L442-L526)): a provider select, then agent and belief model selects. A [`/providers` endpoint](https://github.com/allenai/asta-autodiscovery/blob/f3b22cf1447023123c3247ba37013106c4cb8660/api/runs/runs_api.py#L266-L332) filled them by listing each ready provider and its models. It also had an embedding provider/model picker ([L528–571](https://github.com/allenai/asta-autodiscovery/blob/f3b22cf1447023123c3247ba37013106c4cb8660/ui/src/app/runs/components/RunSetup.tsx#L528-L571)), which showed that the embedding model and its dimensions change together.

Neither carries over as-is. Their model names predate #67's provider prefixes, the defaults are hardcoded and Copilot-first, and there's no operator allow-list. The UI layout, the save-in-metadata flow, and the `/providers` approach, which could be fed from an allow-list instead, are still useful references.
