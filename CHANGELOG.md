# Changelog

Every version is published as a GitHub release when a merge changes the version in `package.json` (`.github/workflows/auto-release.yml`). Add a `## <version>` section here in the same change.

## 0.1.0

First versioned release of ResearchSynthesizer AI, a multimodal tool for UX researchers that turns user interviews into actionable insights, friction points and heuristic maps, using Gemini.

- Upload several files at once, including from Google Drive (file picker).
- Analysis view with export.
- Work saved in local storage between sessions.
- Built as a Google AI Studio app (Vite and React); needs a `GEMINI_API_KEY`.
