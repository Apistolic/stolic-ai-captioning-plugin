# Changelog

All notable changes to `apistolic/stolic-ai-captioning-plugin` are documented here. The package follows semantic versioning.

## Unreleased (suggested 0.3.0)

### Requires laravel/ai 1.x

- `laravel/ai` constraint `^0.8` → `^1.6`. Host apps must move to laravel/ai 1.x too (see its [upgrade guide](https://github.com/laravel/ai/blob/1.x/UPGRADE.md)); this version cannot be installed alongside laravel/ai 0.x.
- `Budget\CostEstimator` reads laravel/ai 1.x's `Usage::$inputTokens` / `$outputTokens`. These totals already include cached / cache-written input tokens and reasoning tokens, which 0.x reported separately and the estimator added, so estimates are unchanged: cached input is still counted at the full input price, reasoning at the output price.
- `ImageDescription::$usage` is now laravel/ai's `TextUsage` (a `Usage` subclass) for the default describer; the property type stays `?Usage`. `ImageDescription::toArray()['usage']` now has laravel/ai 1.x's keys (`input_tokens`, `output_tokens`, `cache_read_input_tokens`, …) instead of `prompt_tokens` / `completion_tokens`.
- Custom describers that build a `Usage` themselves: use `new Usage(inputTokens: …, outputTokens: …)` or `new TextUsage(…)` (laravel/ai 1.x names).
- Note: laravel/ai 1.x changed its default Gemini text model (`gemini-4-hydrogen` in 1.6, was `gemini-3.5-flash`) and now calls Gemini through the Interactions API. The `default` profile uses laravel/ai's default model when `AI_CAPTIONING_MODEL` is unset, and that model has no `pricing` entry, so the budget counts `budget.fallback_cost_usd` per call. Set `AI_CAPTIONING_MODEL` (e.g. `gemini-3.5-flash-lite`) to keep a priced model.
- README: the model is set with `AI_CAPTIONING_MODEL` (laravel/ai's `config/ai.php` does not read `GEMINI_MODEL`).

## 0.2.0 (2026-11-13)

- Gemini prices in `pricing` checked against Google's pricing page (2026-11-13); README section on getting and restricting a Gemini API key.

### Spend budget with automatic pause

- The token usage laravel/ai reports is passed on: `ImageDescription::$usage` (`Laravel\Ai\Responses\Data\Usage`), and `ImageDescribed::$cost` (`CostEstimate`).
- `Budget\CostEstimator`: USD per call from usage and `pricing` (per model: input / output price per 1M tokens, optional per-image price; placeholder values to verify), with a flat `budget.fallback_cost_usd` when the model has no price or no usage was reported, and for failed calls.
- Durable ledger `ai_captioning_spend` (per day, provider and model) and pause state `ai_captioning_state`; migration auto-loaded and publishable (`ai-captioning-migrations`).
- `budget.limit_usd` (default 10.00), `budget.period` (`month` or `total`), `budget.warn_at` (0.8); host override `AiCaptioning::budgetUsing()`.
- Before a call: skipped when paused or over the limit (`SkipReason::BudgetExceeded`, `SkipReason::Paused`). After a call: `BudgetWarning` once per period; at the limit a persisted pause and `BudgetExceeded` once per period. A budget pause lifts in a new month or when the limit is raised; a manual pause stays.
- `AiCaptioning::pause()`, `resume()`, `isPaused()`, `spend()`, `budgetLimit()`, `budgetStatus()`, `budget()`.
- `ai-captioning:budget` command (`--pause`, `--reason`, `--resume`).
- Optional `Notifications\AiCaptioningBudgetNotification` (mail) for hosts to route; no mail is sent by the package.
- Filament: `AiCaptionSpendWidget`, `AiCaptionSpendSection`, `AiCaptionSpendEntry`, `AiCaptioningStateEntry`, `PauseAiCaptioningAction`, `ResumeAiCaptioningAction`.

### Branding (logo overlay)

- `Branding\Contracts\ImageBrander` with the default `ImagickImageBrander` (PHP imagick only), ported from stolic-homes' logo badge: SVG or raster logo, optionally forced white, optional text label, `badge` or `gradient` shade (or none), four corners, sizes proportional to the image width; always writes a new file.
- `BrandingOptions` (readonly, `fromConfig()` / `fromArray()` / `with()` / `toArray()`), `BrandingPosition`, `ShadeStyle`, `BrandingFailed`; `branding.*` config.
- `Branding\BrandMedia` (and `Jobs\BrandMediaJob`): a branded copy as a new media item with `branded_from`, `branding` and the copied caption / alt / origin properties; branded copies are not described again by default.
- Filament `BrandImageAction` row action.
- `Support\SvgSanitizer`: untrusted SVGs are cleaned before rendering (no DOCTYPE/entities, no scripts, event handlers, foreignObject, XInclude, external href/src or url()); rendering only from the cleaned string. Raster inputs are checked by their leading bytes.

### Other

- README: public install instructions; `SECURITY.md`.

## 0.1.0 (2026-11-13)

First version.

- `ImageDescriber` contract with a default `laravel/ai` (^0.8) implementation (`LaravelAiImageDescriber`, `ImageDescriberAgent`): profile-driven instructions with `{context}` placeholders, structured output schema, provider (or failover list), model and timeout.
- `default` profile returning `caption`, `alt`, `kind`, `people_visible` and `concerns`; host apps can add profiles (e.g. room classification).
- `ImageDescription` DTO.
- `ApplyDescription`: the overwrite rule in one place (fill empty, refresh `ai`-origin values, never replace a person's value; keep the suggestion), plus `useSuggestion()` and `markEditedBy()`.
- Spatie Media Library integration: configured targets (model, collections, conversion, profile), listeners on `ConversionHasBeenCompletedEvent` / `MediaHasBeenAddedEvent`, unique queued `DescribeMediaJob`; media on remote disks is downloaded to a temporary file.
- Guards: `enabled` config plus `AiCaptioning::enabledUsing()`; a daily call cap (cache counter) with `AiCaptioning::dailyCapUsing()`.
- Events: `ImageDescribed`, `ImageDescriptionSkipped` (with `SkipReason`), `ImageDescriptionFailed`.
- `ai-captioning:describe` backfill command (dry run by default; `--apply`, `--model`, `--collection`, `--profile`, `--only-missing`, `--limit`).
- Filament 5 pieces (optional): `AiCaptioningPlugin`, `AiDescriptionColumn`, `UseAiSuggestionAction`, `UseAiSuggestionBulkAction`, `DescribeNowAction`.
