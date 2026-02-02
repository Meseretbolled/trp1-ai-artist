# TRP1 – AI Content Generation Challenge Submission

**Candidate:** Meseret
**Challenge:** Character-First Screening for Forward Deployed Engineers (TRP1)
**Repository:** trp1-ai-artist
**Date:** 2026-02-02

---

## 1. Environment Setup & API Configuration

### Environment

* **OS:** Linux (Ubuntu, HP Pavilion Laptop)
* **Python:** 3.13 (via `uv` virtual environment)
* **Package Manager:** `uv`

### Setup Steps

1. Cloned repository:

   ```bash
   git clone https://github.com/10xac/trp1-ai-artist.git
   cd trp1-ai-artist
   ```
2. Created environment file:

   ```bash
   cp .env.example .env
   ```
3. Installed dependencies:

   ```bash
   uv sync
   ```
4. Verified CLI:

   ```bash
   uv run ai-content --help
   uv run ai-content list-providers
   uv run ai-content list-presets
   ```

### API Configuration

* **Google Gemini API** (for Lyria music, Veo video)

  * Configured via `GEMINI_API_KEY`
* **AIMLAPI** (for MiniMax music with vocals)

  * Configured via `AIMLAPI_KEY`

### Issues Encountered

* No setup-blocking issues during installation.
* CLI executed successfully and providers/presets were correctly registered.

---

## 2. Codebase Understanding & Exploration

### High-Level Architecture

The project is a multi-provider AI content generation framework with a modular architecture:

* `src/ai_content/providers/` – Provider-specific implementations (music, video, image)
* `src/ai_content/pipelines/` – Orchestration layer coordinating prompts, presets, and providers
* `src/ai_content/presets/` – Creative presets defining defaults (BPM, mood, aspect ratio)
* `src/ai_content/core/` – Registry, result models, and shared abstractions

Providers are dynamically registered via a `ProviderRegistry`, allowing new providers to be added without changing CLI logic.

---

### Provider Capabilities

**Music Providers**

* **Lyria (Google Gemini)**

  * Instrumental only (no vocals)
  * Real-time streaming audio
  * Supports BPM and temperature control
* **MiniMax (AIMLAPI)**

  * Supports vocals and lyrics

**Video Providers**

* **Veo (Google Gemini)** – text-to-video generation
* **Kling** – available but not required for this challenge

**Image Providers**

* **Imagen** – image generation

---

### Preset System

Presets abstract creative intent from provider implementation, enabling fast experimentation.

#### Music Presets

| Preset         | Mood      | BPM |
| -------------- | --------- | --- |
| jazz           | nostalgic | 95  |
| blues          | soulful   | 72  |
| ethiopian-jazz | mystical  | 85  |
| cinematic      | epic      | 100 |
| electronic     | euphoric  | 128 |
| ambient        | peaceful  | 60  |
| lofi           | relaxed   | 85  |
| rnb            | sultry    | 90  |
| salsa          | fiery     | 180 |
| bachata        | romantic  | 130 |
| kizomba        | sensual   | 95  |

#### Video Presets

| Preset   | Aspect Ratio |
| -------- | ------------ |
| nature   | 16:9         |
| urban    | 21:9         |
| space    | 16:9         |
| abstract | 1:1          |
| ocean    | 16:9         |
| fantasy  | 21:9         |
| portrait | 9:16         |

**Adding a new preset:** create a new preset definition in the presets directory with the desired defaults (e.g., BPM, mood, aspect ratio).

---

### CLI Commands

* `ai-content list-providers`
* `ai-content list-presets`
* `ai-content music --prompt ... --provider ...`
* `ai-content video --prompt ... --provider ...`

**Important note:** The CLI requires an explicit `--prompt` argument even when a `--style` preset is provided. This behavior differs from the documentation and was discovered through experimentation.

---

## 3. Content Generation Log

### Music – Lyria (Instrumental)

**Command:**

```bash
uv run ai-content music \
  --prompt "Smooth instrumental jazz with piano, upright bass, and soft drums" \
  --style jazz \
  --provider lyria \
  --duration 30
```

**Result:**

* Lyria successfully streamed audio data.
* Output file written to `exports/lyria_20260202_115730.wav`.
* Inspection showed the file contained raw audio data without a WAV container header.

**Analysis:**

* The provider concatenates streamed audio bytes and writes them directly to disk.
* Missing WAV metadata (sample rate, bit depth, channels) results in non-playable output.
* This is a provider-side implementation issue, not a usage error.

---

### Music – MiniMax (Vocals)

**Command:**

```bash
echo "Hello world, this is a test song" > lyrics.txt

uv run ai-content music \
  --prompt "Simple acoustic song" \
  --provider minimax \
  --lyrics lyrics.txt
```

**Result:**

* Lyrics loaded successfully.
* API request failed with HTTP 500 and `ECONNREFUSED`.

**Analysis:**

* Failure caused by AIMLAPI backend/service unavailability.
* Provider integration and request formatting were correct.

---

### Video – Veo

**Command:**

```bash
uv run ai-content video \
  --prompt "Calm cinematic nature scenery with trees, sunlight, and gentle motion" \
  --style nature \
  --provider veo \
  --duration 5
```

**Result:**

* Provider initialization succeeded.
* Execution failed with:

  ```
  module 'google.genai.types' has no attribute 'VideoGenerationConfig'
  ```

**Analysis:**

* Indicates a breaking change or version mismatch in the Google Gemini SDK.
* Failure occurred after correct CLI usage and provider invocation.

---

## 4. Challenges & Solutions

### Challenge 1: CLI vs Documentation Mismatch

* **Issue:** CLI requires `--prompt` even when using presets.
* **Solution:** Added explicit prompts and documented the discrepancy.

### Challenge 2: Lyria Audio Output Not Playable

* **Issue:** Raw audio data written without WAV header.
* **Solution:** Inspected provider code and identified missing containerization.

### Challenge 3: External API & SDK Failures

* **MiniMax:** HTTP 500 / ECONNREFUSED from AIMLAPI.
* **Veo:** Missing SDK attribute due to upstream API changes.
* **Solution:** Documented failures and traced root causes to external dependencies.

---

## 5. Insights & Learnings

* Preset abstraction significantly improves usability and experimentation speed.
* Provider isolation makes it easy to identify whether failures originate from user configuration or upstream services.
* Real-world AI systems are highly sensitive to SDK version drift; robust error handling and documentation are critical.
* Debugging and documenting failures is as important as producing final outputs, especially in forward-deployed engineering roles.

---

## 6. Links

* **GitHub Repository:** (link to this repo)
* **YouTube (Unlisted):** (link to explanation or screen recording)

---

**End of Submission**
