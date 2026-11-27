# Research: Vercel AI SDK Structured Output Streaming & Per-Request BYOK in Next.js App Router

- **Ticket:** STR-6 (Wayfinder Research)
- **Target Stack:** Next.js App Router + TypeScript + Zod on Vercel (Fluid Compute / Node.js runtime)
- **Target Audience:** SWE 2 / SWE 2.1 implementers building Strata's structured `Evaluation` grading pipeline
- **Verified Against:** Primary sources (npm registry, `vercel/ai` GitHub `main`, `OpenRouterTeam/ai-sdk-provider` GitHub `main`, `ai-sdk.dev`, OpenAI / Anthropic / Google / OpenRouter / Vercel official docs) as of November 2026

---

## Executive Summary

1. **AI SDK 7 is the current stable major release (`ai@7.0.183`)** and requires **Node.js `>=22`** (prefer Node 24 LTS) and **ESM-only** imports.
2. **`generateObject` and `streamObject` are deprecated** (since AI SDK 6, emitting `AISDK_DEP_GENERATE_OBJECT` / `AISDK_DEP_STREAM_OBJECT` warnings in v7). Use **`generateText`** and **`streamText`** with **`output: Output.object({ schema })`** instead. (`experimental_output` was removed in v7.)
3. **Several v6 APIs changed in v7** that implementers must not copy from older tutorials:
   - `system` prompt option → **`instructions`**
   - `result.fullStream` → **`result.stream`**
   - `result.toTextStreamResponse()` (deprecated instance method) → **`createTextStreamResponse({ stream: toTextStream({ stream: result.stream }) })`** (stateless helpers from `'ai'`)
   - `createGoogleGenerativeAI` (deprecated alias) → **`createGoogle`** from `'@ai-sdk/google'`
   - `experimental_useObject` (deprecated alias) → **`useObject`** from `'@ai-sdk/react'`
4. **Client consumption:** Use **`useObject`** from `@ai-sdk/react` (`@ai-sdk/react@4.0.188`) paired with a shared Zod schema. Do **not** use legacy AI SDK RSC (`createStreamableValue`/`readStreamableValue`), which Vercel's docs explicitly recommend migrating to `useObject` + Route Handler.
5. **Critical streaming error-handling gotcha (verified in `vercel/ai` source):** `toTextStream({ stream: result.stream })` **silently drops `{ type: 'error' }` parts** and closes with HTTP `200 OK` and an empty body on invalid BYOK keys (`401`) or rate limits (`429`). Gate the response on the first stream event from `result.stream` before returning `createTextStreamResponse(...)` so pre-stream failures return real `401`/`429`/`400`/`502` HTTP JSON errors that `useObject` surfaces via `error` and `onError`.
6. **Per-request BYOK isolation:** Construct provider instances per request with `createOpenAI({ apiKey })`, `createAnthropic({ apiKey })`, `createGoogle({ apiKey })`, and `createOpenRouter({ apiKey })` (`@openrouter/ai-sdk-provider@3.1.0`). All four capture `apiKey` inside closure state and never touch `process.env`. **Critical guard:** always validate `apiKey` as a non-empty string before calling `create*`, because passing `apiKey: undefined` silently falls back to `process.env.<PROVIDER>_API_KEY`.
7. **Vercel Fluid Compute concurrency makes BYOK isolation mandatory:** Fluid Compute is enabled by default on Vercel (`300s` default/max on Hobby; `300s` default / `800s` GA max on Pro/Enterprise) and **reuses warm Node.js function instances concurrently across multiple requests**, so mutating `process.env` or module-level provider singletons would leak API keys across users.

---

## 1. Current Package Versions, Deprecations, and AI SDK 7 APIs

### 1.1 Verified Latest Stable Versions

Verified directly against the npm registry (`https://registry.npmjs.org/<pkg>/latest`):

| Package | Latest Stable Version | Key Constraints / Notes | Primary Source |
| --- | --- | --- | --- |
| `ai` | `7.0.183` | `engines.node: ">=22"`, ESM-only, peerDep `zod: "^3.25.76 \|\| ^4.1.8"` | [npm registry: `ai`](https://registry.npmjs.org/ai/latest) |
| `@ai-sdk/react` | `4.0.188` | PeerDep `react: "^18 \|\| ~19.0.1 \|\| ~19.1.2 \|\| ^19.2.1"` | [npm registry: `@ai-sdk/react`](https://registry.npmjs.org/@ai-sdk/react/latest) |
| `@ai-sdk/openai` | `4.0.125` | Defaults to OpenAI Responses API (`openai(id)` = `openai.responses(id)`) | [npm registry: `@ai-sdk/openai`](https://registry.npmjs.org/@ai-sdk/openai/latest) |
| `@ai-sdk/anthropic` | `4.0.110` | Messages API; native `output_config.format` structured outputs (`structuredOutputMode: 'auto'`) | [npm registry: `@ai-sdk/anthropic`](https://registry.npmjs.org/@ai-sdk/anthropic/latest) |
| `@ai-sdk/google` | `4.0.128` | Renamed `createGoogleGenerativeAI` → `createGoogle` | [npm registry: `@ai-sdk/google`](https://registry.npmjs.org/@ai-sdk/google/latest) |
| `@openrouter/ai-sdk-provider` | `3.1.0` | `ai@^7.0.144` (peerDep `^7.0.0`), `engines.node: ">=22"`, ESM-only | [npm registry: `@openrouter/ai-sdk-provider`](https://registry.npmjs.org/@openrouter/ai-sdk-provider/latest) |

```bash
pnpm add ai @ai-sdk/react @ai-sdk/openai @ai-sdk/anthropic @ai-sdk/google @openrouter/ai-sdk-provider zod
```

> **Node.js & ESM requirement:** AI SDK 7 dropped Node.js 18/20 and CommonJS `require()`. Ensure `package.json` targets Node `>=22` (Vercel recommends Node 24 LTS since Node 22 reached end-of-maintenance on April 30, 2026). ([Migrate AI SDK 6.x to 7.0](https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0))

### 1.2 Structured Output API: `generateText` / `streamText` + `Output.object()`

`generateObject` and `streamObject` were **deprecated in AI SDK 6** (PR #10754) and remain deprecated aliases in AI SDK 7 (`packages/ai/src/index.ts` still re-exports `./generate-object`, emitting `AISDK_DEP_GENERATE_OBJECT` and `AISDK_DEP_STREAM_OBJECT` `DeprecationWarning`s at runtime). The intermediate `experimental_output` option and result property were **removed in AI SDK 7**. ([Migration Guide 6.0](https://ai-sdk.dev/v6/docs/migration-guides/migration-guide-6-0); [Migration Guide 7.0](https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0); [Error Handling — Deprecation Warnings](https://ai-sdk.dev/docs/ai-sdk-ui/error-handling))

The current, official, non-deprecated APIs are:

- **Non-streaming:** `generateText({ model, instructions, prompt, output: Output.object({ schema }) })` → reads validated, typed **`result.output`**
- **Streaming:** `streamText({ model, instructions, prompt, output: Output.object({ schema }) })` → exposes:
  - `result.stream` (`AsyncIterableStream<TextStreamPart>`) — all stream events including `text-delta` and `error` parts
  - `result.partialOutputStream` — async iterable of progressively parsed `DeepPartial<T>` objects (server-side consumption)
  - `result.output` — `PromiseLike<T>` resolving to the final validated object once the stream finishes

Available `Output` specifications exported from `'ai'` ([Output Reference](https://ai-sdk.dev/docs/reference/ai-sdk-core/output)):
- `Output.object({ schema, name?, description? })` — single Zod/Valibot/JSON-Schema-validated object
- `Output.array({ element, minItems?, maxItems?, name?, description? })` — typed array (supports `elementStream` for completed items)
- `Output.choice({ options, name?, description? })` — enum string selection
- `Output.json({ name?, description? })` — arbitrary parsed JSON without schema validation
- `Output.text()` — plain text (default)

### 1.3 AI SDK 7 Renames Implementers Must Follow

Many online examples and LLM training corpora still use AI SDK 5/6 names. Use the v7 names below to avoid deprecation warnings or runtime removals ([Migrate AI SDK 6.x to 7.0](https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0)):

| Deprecated / Removed (v5–v6) | Current Non-Deprecated (v7) | Package |
| --- | --- | --- |
| `generateObject` / `streamObject` | `generateText` / `streamText` + `output: Output.object({ schema })` | `ai` |
| `experimental_output` option / property (removed) | `output` | `ai` |
| `system: '...'` option | `instructions: '...'` | `ai` |
| `result.fullStream` | `result.stream` | `ai` |
| `result.toTextStreamResponse()` | `createTextStreamResponse({ stream: toTextStream({ stream: result.stream }) })` | `ai` |
| `result.toUIMessageStreamResponse()` | `createUIMessageStreamResponse({ stream: toUIMessageStream({ stream: result.stream }) })` | `ai` |
| `onFinish` / `onStepFinish` (Core) | `onEnd` / `onStepEnd` (note: React `useObject` still uses `onFinish`) | `ai` |
| `result.totalUsage` | `result.usage` (now aggregates across all steps) | `ai` |
| `stepCountIs(n)` | `isStepCount(n)` | `ai` |
| `createGoogleGenerativeAI` | `createGoogle` | `@ai-sdk/google` |
| `experimental_useObject` | `useObject` | `@ai-sdk/react` |

---

## 2. Next.js App Router Route Handlers & Client Consumption

### 2.1 Shared Zod Schema (`lib/evaluation/schema.ts`)

Define the `Evaluation` schema once and import it in both the Route Handler and the React Client Component ([Object Generation Guide](https://ai-sdk.dev/docs/ai-sdk-ui/object-generation)).

**Two mandatory cross-provider Zod schema rules:**
1. **Use `.nullable()` instead of `.optional()` or `.nullish()`.** OpenAI sets `strictJsonSchema: true` by default in `@ai-sdk/openai`, and OpenAI's Structured Outputs reject `.optional()` / `.nullish()` fields (sometimes surfacing as `NoObjectGeneratedError` with `finishReason: 'content-filter'`). ([OpenAI Provider Docs](https://ai-sdk.dev/providers/ai-sdk-providers/openai); [Troubleshooting: OpenAI Object Generation Failed](https://ai-sdk.dev/docs/troubleshooting/no-object-generated-content-filter))
2. **Always place `.describe(...)` / `.meta(...)` LAST in a Zod method chain.** Because Zod schemas are immutable, chaining `.min()`, `.max()`, `.nullable()`, etc. *after* `.describe()` drops the description from the emitted JSON Schema. ([`zodSchema` Reference](https://ai-sdk.dev/docs/reference/ai-sdk-core/zod-schema))

```ts
// lib/evaluation/schema.ts
import { z } from 'zod';

export const criterionScoreSchema = z.object({
  id: z.string().describe('Rubric criterion identifier'),
  score: z.number().int().min(0).max(5).describe('Integer score from 0 to 5'),
  rationale: z.string().describe('Concise evidence-backed justification'),
  suggestion: z
    .string()
    .nullable()
    .describe('Concrete improvement suggestion, or null if score is 5'),
});

export const evaluationSchema = z.object({
  overallScore: z
    .number()
    .min(0)
    .max(100)
    .describe('Weighted overall rubric score from 0 to 100'),
  summary: z.string().describe('2-3 sentence executive summary of the design'),
  criteria: z
    .array(criterionScoreSchema)
    .describe('Per-criterion grading breakdown'),
  strengths: z.array(z.string()).describe('Key architectural strengths'),
  gaps: z.array(z.string()).describe('Critical missing elements or risks'),
});

export type Evaluation = z.infer<typeof evaluationSchema>;
```

---

### 2.2 Streamed Structured Output Route Handler (`app/api/evaluate/route.ts`)

#### Official Baseline Pattern (AI SDK 7)

The official AI SDK 7 docs wire `streamText` + `Output.object()` to `useObject` via the stateless `toTextStream` and `createTextStreamResponse` helpers ([Object Generation Guide](https://ai-sdk.dev/docs/ai-sdk-ui/object-generation)):

```ts
const result = streamText({
  model,
  instructions: RUBRIC_SYSTEM_PROMPT,
  prompt: userSubmission,
  output: Output.object({
    name: 'Evaluation',
    description: 'Structured rubric evaluation of a system design submission.',
    schema: evaluationSchema,
  }),
  abortSignal: req.signal,
});

return createTextStreamResponse({
  stream: toTextStream({ stream: result.stream }),
});
```

#### Critical Production Bug with Naive `toTextStream` in BYOK Apps

Direct inspection of `vercel/ai` source code ([`packages/ai/src/text-stream/to-text-stream.ts`](https://raw.githubusercontent.com/vercel/ai/main/packages/ai/src/text-stream/to-text-stream.ts) and [GitHub Issue #17974](https://github.com/vercel/ai/issues/17974)) reveals:

```ts
// packages/ai/src/text-stream/to-text-stream.ts (actual SDK implementation)
export function toTextStream({ stream }) {
  return stream.pipeThrough(
    new TransformStream({
      transform(part, controller) {
        if (part.type === 'text-delta') {
          controller.enqueue(part.text);
        }
      },
    }),
  );
}
```

Because `streamText` starts lazily and converts provider errors into `{ type: 'error', error }` parts on `result.stream`:
- `toTextStream` **ignores `part.type === 'error'`** and closes cleanly with 0 bytes.
- `createTextStreamResponse` immediately returns **HTTP `200 OK`** before the upstream provider responds.
- On an invalid BYOK key (`401`) or rate limit (`429`), `useObject` sees `response.ok === true`, never fires `onError`, leaves `error === undefined`, and only fires `onFinish({ object: undefined, error: TypeValidationError })`!

#### Recommended Production Streaming Route Handler (First-Chunk Error Gating)

By pulling from `result.stream.getReader()` until the first `text-delta` (or `error`) arrives before constructing the HTTP `Response`:
- **Happy path:** Zero extra TTFT latency (you couldn't flush the first JSON byte before the first `text-delta` anyway).
- **Pre-stream failure (401 invalid BYOK key, 403, 429 rate limit, 400 bad model/schema):** Returns a real non-2xx JSON `Response` (`401` / `429` / `400` / `502`), which `useObject` immediately surfaces via `error` and `onError`.
- **Mid-stream failure:** Calls `controller.error(part.error)` so the browser stream aborts into `useObject`'s `error` / `onError` instead of silently truncating JSON.

```ts
// app/api/evaluate/route.ts
import {
  createTextStreamResponse,
  Output,
  streamText,
} from 'ai';
import { z } from 'zod';
import { evaluationSchema } from '@/lib/evaluation/schema';
import {
  createModelForRequest,
  providerIdSchema,
} from '@/lib/ai/byok-provider-factory';
import { mapAiErrorToHttpResponse } from '@/lib/ai/error-mapping';

// Fluid Compute Node.js runtime (do NOT use 'edge' — 25s first-byte ceiling)
export const runtime = 'nodejs';
// Cap runaway invocations while comfortably covering streaming rubric grading
export const maxDuration = 60;

const requestBodySchema = z.object({
  provider: providerIdSchema,
  modelId: z.string().trim().min(1).optional(),
  submission: z.string().trim().min(1).max(50_000),
  problemId: z.string().trim().min(1),
});

export async function POST(req: Request): Promise<Response> {
  // 1. Extract BYOK key from dedicated header (never query params; never log it)
  const rawApiKey = req.headers.get('x-byok-api-key')?.trim() ?? '';
  if (!rawApiKey) {
    return Response.json(
      { code: 'MISSING_API_KEY', message: 'API key is required.' },
      { status: 401, headers: { 'Cache-Control': 'no-store' } },
    );
  }

  // 2. Validate request body
  let body: z.infer<typeof requestBodySchema>;
  try {
    body = requestBodySchema.parse(await req.json());
  } catch {
    return Response.json(
      { code: 'INVALID_REQUEST', message: 'Invalid evaluation request payload.' },
      { status: 400, headers: { 'Cache-Control': 'no-store' } },
    );
  }

  // 3. Construct per-request isolated BYOK model (never mutates process.env)
  const { model, providerOptions } = createModelForRequest({
    provider: body.provider,
    apiKey: rawApiKey,
    modelId: body.modelId,
  });

  // 4. Start streamText with Output.object() and forward client abort signal
  const result = streamText({
    model,
    instructions:
      'You are a staff-level system design interviewer. Grade the submission strictly against the rubric.',
    prompt: `Problem: ${body.problemId}\n\nSubmission:\n${body.submission}`,
    output: Output.object({
      name: 'Evaluation',
      description: 'Structured rubric evaluation of a system design submission.',
      schema: evaluationSchema,
    }),
    maxOutputTokens: 4096,
    maxRetries: 2,
    providerOptions,
    abortSignal: req.signal,
    onError({ error }) {
      // Log error class/status only — NEVER log headers or raw BYOK keys
      console.error('[evaluate] stream error', {
        provider: body.provider,
        name: error instanceof Error ? error.name : 'UnknownError',
      });
    },
  });

  // 5. Gate HTTP 200 on the first text-delta so 401/429/400 return real HTTP errors
  const reader = result.stream.getReader();
  let firstTextDelta: string | null = null;

  try {
    while (true) {
      const { value: part, done } = await reader.read();
      if (done) break;

      if (part.type === 'error') {
        reader.releaseLock();
        return mapAiErrorToHttpResponse(part.error);
      }

      if (part.type === 'text-delta') {
        firstTextDelta = part.text;
        break;
      }
    }
  } catch (error) {
    reader.releaseLock();
    return mapAiErrorToHttpResponse(error);
  }

  if (firstTextDelta === null) {
    reader.releaseLock();
    return Response.json(
      { code: 'EMPTY_OUTPUT', message: 'Model returned no structured output.' },
      { status: 502, headers: { 'Cache-Control': 'no-store' } },
    );
  }

  // 6. Stream firstTextDelta + remaining text-deltas via createTextStreamResponse
  const textStream = new ReadableStream<string>({
    start(controller) {
      controller.enqueue(firstTextDelta!);
    },
    async pull(controller) {
      try {
        while (true) {
          const { value: part, done } = await reader.read();
          if (done) {
            controller.close();
            return;
          }
          if (part.type === 'text-delta') {
            controller.enqueue(part.text);
            return;
          }
          if (part.type === 'error') {
            controller.error(part.error);
            return;
          }
        }
      } catch (err) {
        controller.error(err);
      }
    },
    cancel() {
      return reader.cancel();
    },
  });

  return createTextStreamResponse({
    stream: textStream,
    headers: { 'Cache-Control': 'no-store' },
  });
}
```

---

### 2.3 Non-Streamed JSON Route Handler (`app/api/evaluate-sync/route.ts`)

Use `generateText` + `Output.object()` when the caller needs a single atomic, server-validated JSON response (e.g., background jobs, webhook/CLI callers, or when you must persist the validated `Evaluation` before responding) ([Generating Structured Data](https://ai-sdk.dev/docs/ai-sdk-core/generating-structured-data)):

```ts
// app/api/evaluate-sync/route.ts
import { generateText, Output } from 'ai';
import { evaluationSchema } from '@/lib/evaluation/schema';
import { createModelForRequest } from '@/lib/ai/byok-provider-factory';
import { mapAiErrorToHttpResponse } from '@/lib/ai/error-mapping';

export const runtime = 'nodejs';
export const maxDuration = 60;

export async function POST(req: Request): Promise<Response> {
  const rawApiKey = req.headers.get('x-byok-api-key')?.trim() ?? '';
  if (!rawApiKey) {
    return Response.json(
      { code: 'MISSING_API_KEY', message: 'API key is required.' },
      { status: 401, headers: { 'Cache-Control': 'no-store' } },
    );
  }

  const { provider, modelId, problemId, submission } = await req.json();
  const { model, providerOptions } = createModelForRequest({
    provider,
    apiKey: rawApiKey,
    modelId,
  });

  try {
    const result = await generateText({
      model,
      instructions:
        'You are a staff-level system design interviewer. Grade the submission strictly against the rubric.',
      prompt: `Problem: ${problemId}\n\nSubmission:\n${submission}`,
      output: Output.object({
        name: 'Evaluation',
        description: 'Structured rubric evaluation of a system design submission.',
        schema: evaluationSchema,
      }),
      maxOutputTokens: 4096,
      maxRetries: 2,
      providerOptions,
      abortSignal: req.signal,
    });

    // Note: `result.output` is a getter that throws NoOutputGeneratedError if absent
    return Response.json(
      {
        evaluation: result.output,
        usage: result.usage,
        finishReason: result.finishReason,
      },
      { status: 200, headers: { 'Cache-Control': 'no-store' } },
    );
  } catch (error) {
    return mapAiErrorToHttpResponse(error);
  }
}
```

---

### 2.4 React Client Consumption: `useObject` from `@ai-sdk/react`

#### Which Client Hook to Use (and Which to Avoid)

| Client API | Status in AI SDK 7 | Verdict for Strata Evaluation UI |
| --- | --- | --- |
| **`useObject`** (`@ai-sdk/react`) | **Official, stable** (`experimental_useObject` is now a `@deprecated` alias in `packages/react/src/index.ts`) | **Use this.** Streams partial `DeepPartial<Evaluation>` JSON chunks as they arrive and validates the final object against `evaluationSchema` in `onFinish`. |
| `useChat` (`@ai-sdk/react`) | Official, stable (UI Message Stream protocol) | Use only for multi-turn chat conversations with tool calls — overkill for single-shot structured rubric grading. |
| `createStreamableValue` / `readStreamableValue` (`@ai-sdk/rsc`) | Legacy RSC pattern | **Do not use.** Official docs ([Migrating from RSC to UI](https://ai-sdk.dev/docs/ai-sdk-rsc/migrating-to-ui)) explicitly instruct migrating streamed object generation to `useObject` + Route Handler. |

#### Client Component Implementation

Verified against [`packages/react/src/use-object.ts`](https://raw.githubusercontent.com/vercel/ai/main/packages/react/src/use-object.ts):
- `headers` accepts `Resolvable<Record<string, string> | Headers>` (including a sync/async function resolved **at submit time**), so the BYOK key can be read dynamically from client state/memory on every `submit(...)` without baking it into the hook's initial render or `input` payload.
- `object` has type `DeepPartial<Evaluation> | undefined` — every nested property and array element must be optional-chained (`?.`) in JSX while streaming.
- When the server returns a non-2xx response, `useObject` throws `new Error(await response.text())`, populating `error` and invoking `onError(error)`.
- When the stream finishes, `useObject` runs `safeValidateTypes` against `schema` and calls `onFinish({ object, error })` where `object` is the fully validated `Evaluation` (or `undefined` if `error` is a `TypeValidationError`).

```tsx
'use client';

import { useObject } from '@ai-sdk/react';
import { evaluationSchema, type Evaluation } from '@/lib/evaluation/schema';
import type { ProviderId } from '@/lib/ai/byok-provider-factory';

interface EvaluationPanelProps {
  provider: ProviderId;
  modelId?: string;
  getApiKey: () => string; // reads BYOK key from memory/state at request time
  problemId: string;
  submission: string;
  onValidatedEvaluation?: (evaluation: Evaluation) => void;
}

export function EvaluationPanel({
  provider,
  modelId,
  getApiKey,
  problemId,
  submission,
  onValidatedEvaluation,
}: EvaluationPanelProps) {
  const { object, submit, isLoading, error, stop, clear } = useObject({
    api: '/api/evaluate',
    schema: evaluationSchema,
    // Resolved lazily on each submit() call (supported in @ai-sdk/react v4)
    headers: () => ({
      'x-byok-api-key': getApiKey(),
    }),
    onError(err) {
      // `err.message` contains the server JSON body from non-2xx responses
      console.error('Evaluation request failed:', err.message);
    },
    onFinish({ object: finalEvaluation, error: validationError }) {
      if (validationError) {
        console.error('Final schema validation failed:', validationError);
        return;
      }
      if (finalEvaluation) {
        onValidatedEvaluation?.(finalEvaluation);
      }
    },
  });

  // Parse structured error payload returned by mapAiErrorToHttpResponse
  const parsedError = (() => {
    if (!error) return null;
    try {
      return JSON.parse(error.message) as { code?: string; message?: string };
    } catch {
      return { message: 'Evaluation failed. Please try again.' };
    }
  })();

  return (
    <div>
      <button
        type="button"
        disabled={isLoading}
        onClick={() => submit({ provider, modelId, problemId, submission })}
      >
        {isLoading ? 'Evaluating...' : 'Evaluate Design'}
      </button>

      {isLoading && (
        <button type="button" onClick={() => stop()}>
          Stop
        </button>
      )}

      {object && !isLoading && (
        <button type="button" onClick={() => clear()}>
          Clear
        </button>
      )}

      {parsedError && (
        <div role="alert">{parsedError.message ?? 'An error occurred.'}</div>
      )}

      {object && (
        <section>
          {object.overallScore !== undefined && (
            <h3>Score: {object.overallScore} / 100</h3>
          )}
          {object.summary && <p>{object.summary}</p>}
          {object.criteria?.map((c, idx) => (
            <div key={c?.id ?? idx}>
              <strong>{c?.id}</strong>: {c?.score ?? '—'}/5
              {c?.rationale && <p>{c.rationale}</p>}
              {c?.suggestion && <p>Suggestion: {c.suggestion}</p>}
            </div>
          ))}
        </section>
      )}
    </div>
  );
}
```

---

## 3. Per-Request BYOK Provider Factory Pattern

### 3.1 Why Per-Request Factories Are Safe (Source-Code Verification)

We verified the exact provider factory implementations in source:
- OpenAI: [`packages/openai/src/openai-provider.ts`](https://raw.githubusercontent.com/vercel/ai/main/packages/openai/src/openai-provider.ts) — `createOpenAI({ apiKey })`
- Anthropic: [`packages/anthropic/src/anthropic-provider.ts`](https://raw.githubusercontent.com/vercel/ai/main/packages/anthropic/src/anthropic-provider.ts) — `createAnthropic({ apiKey })`
- Google: [`packages/google/src/google-provider.ts`](https://raw.githubusercontent.com/vercel/ai/main/packages/google/src/google-provider.ts) — `createGoogle({ apiKey })`
- OpenRouter: [`OpenRouterTeam/ai-sdk-provider/src/provider.ts`](https://raw.githubusercontent.com/OpenRouterTeam/ai-sdk-provider/main/src/provider.ts) — `createOpenRouter({ apiKey })`

All four follow the exact same stateless closure pattern:
1. Calling `create*({ apiKey })` allocates only lightweight plain closures (`getHeaders`) and model constructors — no TCP pools, no global registries, no mutation of `process.env`.
2. `getHeaders()` builds per-call headers using the `apiKey` captured in that factory instance (`Authorization: Bearer ...` for OpenAI/OpenRouter, `x-api-key` for Anthropic, `x-goog-api-key` for Google).
3. Multiple concurrent requests executing inside the same Node.js process (standard under Vercel Fluid Compute) have completely isolated `getHeaders` closures and cannot leak keys across requests.

### 3.2 Critical Security Gotcha: `loadApiKey` Environment Fallback

In [`packages/provider-utils/src/load-api-key.ts`](https://raw.githubusercontent.com/vercel/ai/main/packages/provider-utils/src/load-api-key.ts):

```ts
if (typeof apiKey === 'string') {
  return apiKey;
}
// ...
apiKey = process.env[environmentVariableName];
```

**Implications for BYOK security:**
- If `apiKey` is `undefined`, **every provider silently falls back to `process.env.<PROVIDER>_API_KEY`!** In a BYOK app where server env keys may exist for internal tests/admin jobs, an unvalidated `undefined` key would let a user bill Strata's server account.
- **Rule:** Validate `apiKey` with `z.string().trim().min(1)` *before* invoking `create*({ apiKey })`. Never pass `apiKey: rawKey || undefined`.
- Never cache provider instances keyed by provider name alone. Creating a fresh provider instance per request costs microseconds.
- Never transmit BYOK keys in URL query strings (logged by CDNs/proxies/access logs); send via HTTPS request header (e.g., `x-byok-api-key`) or POST body, set `Cache-Control: no-store`, and never log `req.headers` or `error.requestBodyValues`.

### 3.3 OpenRouter: `@openrouter/ai-sdk-provider` vs `@ai-sdk/openai-compatible`

**Official recommendation: use `@openrouter/ai-sdk-provider` (`^3.1.0`).**

Both [Vercel AI SDK Community Providers Docs](https://ai-sdk.dev/providers/community-providers/openrouter) and [OpenRouter's Official Vercel AI SDK Guide](https://openrouter.ai/docs/guides/community/vercel-ai-sdk) officially recommend `@openrouter/ai-sdk-provider` over generic `@ai-sdk/openai-compatible`:

| Capability | `@openrouter/ai-sdk-provider@3.1.0` | `@ai-sdk/openai-compatible` |
| --- | --- | --- |
| AI SDK 7 (`ProviderV4`) support | Native (`ai@^7.0.144`, ESM, Node >=22) | Native |
| `provider: { require_parameters: true }` routing (critical for structured outputs!) | First-class typed via model settings or `providerOptions.openrouter.provider` | Requires manual `transformRequestBody` hack |
| App attribution (`X-OpenRouter-Title` / `HTTP-Referer`) | Built-in `appName` / `appUrl` options | Manual `headers` |
| Reasoning tokens, Anthropic prompt caching, OpenRouter cost/usage metadata | Built-in | Partial / manual |
| Structured output (`Output.object`) | Supported natively via `response_format: { type: 'json_schema' }` | Requires explicitly setting `supportsStructuredOutputs: true` |

> **Version note:** If a repo is still on AI SDK v6, pin `@openrouter/ai-sdk-provider@2.9.1`. On AI SDK v7, use `@openrouter/ai-sdk-provider@^3.1.0`. ([OpenRouter Provider README](https://raw.githubusercontent.com/OpenRouterTeam/ai-sdk-provider/main/README.md))

### 3.4 Unified Per-Request BYOK Factory (`lib/ai/byok-provider-factory.ts`)

```ts
// lib/ai/byok-provider-factory.ts
import { createAnthropic } from '@ai-sdk/anthropic';
import { createGoogle } from '@ai-sdk/google';
import { createOpenAI } from '@ai-sdk/openai';
import { createOpenRouter } from '@openrouter/ai-sdk-provider';
import type { LanguageModel } from 'ai';
import { z } from 'zod';

export const providerIdSchema = z.enum([
  'openai',
  'anthropic',
  'google',
  'openrouter',
]);

export type ProviderId = z.infer<typeof providerIdSchema>;

export const DEFAULT_GRADING_MODELS: Record<ProviderId, string> = {
  openai: 'gpt-6-luna',
  anthropic: 'claude-haiku-5-5',
  google: 'gemini-3.1-flash-lite',
  openrouter: 'openai/gpt-6-luna',
};

const nonEmptyApiKeySchema = z.string().trim().min(1);

export interface CreateModelInput {
  provider: ProviderId;
  apiKey: string;
  modelId?: string;
}

export interface RequestModelBundle {
  model: LanguageModel;
  // Pass directly into generateText / streamText `providerOptions`
  providerOptions?: Record<string, Record<string, unknown>>;
}

/**
 * Constructs a strictly request-scoped LanguageModel for BYOK execution.
 * Never reads or mutates `process.env`.
 */
export function createModelForRequest(
  input: CreateModelInput,
): RequestModelBundle {
  const apiKey = nonEmptyApiKeySchema.parse(input.apiKey);
  const modelId = input.modelId?.trim() || DEFAULT_GRADING_MODELS[input.provider];

  switch (input.provider) {
    case 'openai': {
      const openai = createOpenAI({ apiKey });
      // Default `openai(modelId)` uses the OpenAI Responses API
      return {
        model: openai(modelId),
        providerOptions: {
          openai: {
            // `strictJsonSchema` defaults to true in @ai-sdk/openai v3+/v4
            strictJsonSchema: true,
            // Do not retain user BYOK design submissions in OpenAI stored logs
            store: false,
            // Keep latency low for structured rubric grading on GPT-6 Luna
            reasoningEffort: 'low',
          },
        },
      };
    }

    case 'anthropic': {
      const anthropic = createAnthropic({ apiKey });
      return {
        model: anthropic(modelId),
        providerOptions: {
          anthropic: {
            // 'auto' uses native output_config.format when supported
            structuredOutputMode: 'auto',
          },
        },
      };
    }

    case 'google': {
      // AI SDK 7 renamed createGoogleGenerativeAI -> createGoogle
      const google = createGoogle({ apiKey });
      return {
        model: google(modelId),
        providerOptions: {
          google: {
            structuredOutputs: true,
            // Gemini 3+ uses thinkingLevel (not thinkingBudget)
            thinkingConfig: { thinkingLevel: 'low' },
          },
        },
      };
    }

    case 'openrouter': {
      const openrouter = createOpenRouter({
        apiKey,
        appName: 'Strata',
        appUrl: process.env.NEXT_PUBLIC_APP_URL,
      });
      return {
        model: openrouter.chat(modelId, {
          provider: {
            // Critical: only route to upstream providers honoring json_schema
            require_parameters: true,
          },
        }),
      };
    }
  }
}
```

---

## 4. Recommended Fast/Cheap Default Models for Structured Rubric Grading

All model IDs, deprecation statuses, and standard token prices below were verified against each provider's live documentation as of November 2026.

| Provider | Recommended Default (Fast/Cheap) | Standard Pricing (Input / Output per 1M tokens) | Context / Max Output | Step-Up Quality Tier | Provider-Specific Structured Output & Migration Notes | Primary Source |
| --- | --- | --- | --- | --- | --- | --- |
| **OpenAI** | `gpt-6-luna` | `$0.10` / `$0.50` | `1.05M` / `128K` | `gpt-6.1-terra` (`$1.00` / `$5.00`) or `gpt-6.2-sol` (`$2.00` / `$10.00`) | Supports `structured_outputs` and `reasoning.effort` (`none`, `low`, `medium` default, `high`, `xhigh`, `max`). **Avoid deprecated models:** `gpt-5-mini`, `gpt-5-nano`, `gpt-5.4-nano` are deprecated; `gpt-4.1-nano` is shut down. **Gotcha:** GPT-6 models do **not** support `temperature`, `topP`, or `logprobs` (`@ai-sdk/openai` strips them and emits a warning). | [OpenAI GPT-6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna); [OpenAI Models](https://developers.openai.com/api/docs/models); [`@ai-sdk/openai` Docs](https://ai-sdk.dev/providers/ai-sdk-providers/openai) |
| **Anthropic** | `claude-haiku-5-5` | `$0.10` / `$0.50` (prompts `<=100K` tokens; `$0.50` / `$2.50` over `100K`) | `1M` / `128K` | `claude-sonnet-5-5` (`$2.00` / `$10.00`) | Fastest Claude model, adaptive thinking (default effort `medium`), native structured outputs via `structuredOutputMode: 'auto'`. **Avoid legacy IDs:** `claude-haiku-4-5-20251001` and `claude-sonnet-4-6` are legacy. Note: `claude-sonnet-5-5` and `claude-opus-5-5` reject forced tool use (`jsonTool`), so leave `structuredOutputMode: 'auto'`. | [Claude Models Overview](https://platform.claude.com/docs/en/models/overview); [Claude Pricing](https://platform.claude.com/docs/en/about-claude/pricing); [Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/overview); [`@ai-sdk/anthropic` Docs](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) |
| **Google Gemini** | `gemini-3.1-flash-lite` | `$0.25` / `$1.50` (free tier available in AI Studio) | `1M` / `65K` | `gemini-3.5-flash` (`$1.50` / `$9.00`, Stable) | Stable GA, structured outputs supported, full `thinkingLevel` (`minimal`, `low`, `medium`, `high`). **Avoid shut-down models:** `gemini-2.0-flash` and `gemini-2.0-flash-lite` are shut down. Keep schemas flat to avoid Google's schema complexity limit. | [Gemini Models](https://ai.google.dev/gemini-api/docs/models); [Gemini 3.1 Flash-Lite](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite); [Gemini Pricing](https://ai.google.dev/gemini-api/docs/pricing); [`@ai-sdk/google` Docs](https://ai-sdk.dev/providers/ai-sdk-providers/google-generative-ai) |
| **OpenRouter** | `openai/gpt-6-luna` (or `anthropic/claude-haiku-5.5` / `google/gemini-3.1-flash-lite`) | `$0.10` / `$0.50` (`gpt-6-luna`, `claude-haiku-5.5`); `$0.25` / `$1.50` (`gemini-3.1-flash-lite`) | `1M` / `65K–128K` | `anthropic/claude-sonnet-5.5` or `openai/gpt-6.2-sol` | **Watch model-slug punctuation:** Anthropic's direct ID uses a hyphen (`claude-haiku-5-5`), while OpenRouter's slug uses a dot (`anthropic/claude-haiku-5.5`). **Always set `provider: { require_parameters: true }`** so OpenRouter never falls back to an endpoint that drops `response_format: json_schema`. | [OpenRouter: Claude Haiku 5.5](https://openrouter.ai/anthropic/claude-haiku-5.5); [OpenRouter: Gemini 3.1 Flash Lite](https://openrouter.ai/google/gemini-3.1-flash-lite); [OpenRouter Structured Outputs](https://openrouter.ai/docs/guides/features/structured-outputs); [OpenRouter Compatibility](https://openrouter.ai/docs/guides/features/compatibility) |

---

## 5. Error-Handling Gotchas & Vercel Fluid Compute Configuration

### 5.1 Typed Error Classification (Never Match Error Strings)

Always use static `.isInstance(error)` guards imported from `'ai'` rather than `instanceof` (which breaks across duplicate module instances) or regexes on `error.message` ([AI SDK Errors Reference](https://ai-sdk.dev/docs/reference/ai-sdk-errors)).

**Critical `RetryError` unwrapping gotcha:** By default `maxRetries` is `2` (3 total attempts). Non-retryable errors like `401 Unauthorized` throw `APICallError` immediately. Retryable errors like `429 Rate Limit` or `503 Service Unavailable` are retried and then throw **`RetryError`**, with the actual `APICallError` tucked inside **`error.lastError`**! If you check `APICallError.isInstance(error)` without unwrapping `RetryError` first, you will misclassify `429` rate limits as generic `500` errors. ([`AI_RetryError`](https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-retry-error); [`AI_APICallError`](https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-api-call-error))

```ts
// lib/ai/error-mapping.ts
import {
  APICallError,
  JSONParseError,
  LoadAPIKeyError,
  NoObjectGeneratedError,
  NoOutputGeneratedError,
  RetryError,
  StreamProviderError,
  TypeValidationError,
} from 'ai';

const NO_STORE = { 'Cache-Control': 'no-store' };

export function mapAiErrorToHttpResponse(rawError: unknown): Response {
  // 1. Unwrap RetryError so 429/503 APICallErrors are classified accurately
  const error = RetryError.isInstance(rawError) ? rawError.lastError : rawError;

  // 2. Missing/invalid API key before request
  if (LoadAPIKeyError.isInstance(error)) {
    return Response.json(
      { code: 'MISSING_API_KEY', message: 'A valid provider API key is required.' },
      { status: 401, headers: NO_STORE },
    );
  }

  // 3. Upstream HTTP errors (invalid BYOK key, quota/rate limit, bad model/schema)
  if (APICallError.isInstance(error)) {
    const status = error.statusCode;
    if (status === 401 || status === 403) {
      return Response.json(
        {
          code: 'INVALID_API_KEY',
          message:
            'Your API key was rejected by the provider. Check that the key is valid and has access to the selected model.',
        },
        { status: 401, headers: NO_STORE },
      );
    }
    if (status === 429) {
      return Response.json(
        {
          code: 'RATE_LIMITED',
          message:
            'Provider rate limit or quota exceeded for your API key. Wait briefly or check your provider billing quota.',
        },
        { status: 429, headers: NO_STORE },
      );
    }
    if (status === 400 || status === 404) {
      return Response.json(
        {
          code: 'PROVIDER_BAD_REQUEST',
          message:
            'The selected model or request parameters were rejected by the provider.',
        },
        { status: 400, headers: NO_STORE },
      );
    }
    return Response.json(
      {
        code: 'PROVIDER_ERROR',
        message: 'Upstream model provider encountered an error. Please retry.',
      },
      { status: 502, headers: NO_STORE },
    );
  }

  // 4. Mid-stream provider error events (AI SDK 7 StreamProviderError)
  if (StreamProviderError.isInstance(error)) {
    const status =
      error.statusCode === 429
        ? 429
        : error.statusCode === 401 || error.statusCode === 403
          ? 401
          : 502;
    return Response.json(
      {
        code: 'STREAM_PROVIDER_ERROR',
        message: 'The provider interrupted generation mid-stream. Please retry.',
        isRetryable: error.isRetryable,
      },
      { status, headers: NO_STORE },
    );
  }

  // 5. Structured output parse / Zod validation failure
  if (NoObjectGeneratedError.isInstance(error)) {
    const reason =
      error.finishReason === 'length'
        ? 'Evaluation output was truncated (hit maxOutputTokens).'
        : error.finishReason === 'content-filter'
          ? 'Provider refused or rejected the structured schema (content-filter).'
          : TypeValidationError.isInstance(error.cause)
            ? 'Model output did not match the Evaluation schema.'
            : JSONParseError.isInstance(error.cause)
              ? 'Model returned malformed JSON.'
              : 'Model failed to generate a structured evaluation.';
    return Response.json(
      { code: 'SCHEMA_VALIDATION_FAILED', message: reason },
      { status: 422, headers: NO_STORE },
    );
  }

  if (NoOutputGeneratedError.isInstance(error)) {
    return Response.json(
      { code: 'EMPTY_OUTPUT', message: 'Model completed without producing output.' },
      { status: 502, headers: NO_STORE },
    );
  }

  return Response.json(
    { code: 'INTERNAL_ERROR', message: 'Unexpected evaluation error.' },
    { status: 500, headers: NO_STORE },
  );
}
```

### 5.2 Structured Output & Streaming Gotchas Checklist

1. **Token truncation breaks JSON:** Always set `maxOutputTokens` generously (e.g., `4096`). If `finishReason === 'length'`, the JSON stream terminates mid-object, causing `NoObjectGeneratedError` (with `JSONParseError` cause) on `generateText` and a `TypeValidationError` in `useObject`'s `onFinish`. ([`AI_NoObjectGeneratedError`](https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-object-generated-error))
2. **Avoid `streamRetries` with `useObject` text streams:** AI SDK 7 added `streamRetries` to recover from mid-stream provider error events, but the official docs explicitly warn that **non-tool text already emitted before the error cannot be retracted** — a retried step appends a second JSON stream onto partial JSON, corrupting `useObject`'s `parsePartialJson`. Leave `streamRetries` unset (disabled) for `useObject` endpoints and let the user retry cleanly from the UI. ([Error Handling — Retrying provider errors after streaming starts](https://ai-sdk.dev/docs/ai-sdk-core/error-handling))
3. **Partial objects are NOT schema-validated mid-stream:** `partialOutputStream` and `useObject`'s `object` state parse partial JSON without validating Zod constraints (like `.min()`/`.max()` or required fields). Only `generateText`'s `result.output`, `streamText`'s final `await result.output`, and `useObject`'s `onFinish({ object, error })` run full Zod validation. ([Generating Structured Data](https://ai-sdk.dev/docs/ai-sdk-core/generating-structured-data); [`packages/react/src/use-object.ts`](https://raw.githubusercontent.com/vercel/ai/main/packages/react/src/use-object.ts))
4. **Provider schema compatibility ceilings:**
   - **OpenAI:** No `.optional()` / `.nullish()` under `strictJsonSchema: true` — use `.nullable()`. Avoid `temperature` on GPT-6 models.
   - **Anthropic:** Keep optional properties `<=10` and avoid recursive schemas so `structuredOutputMode: 'auto'` stays on native `output_config.format`.
   - **Google:** Keep schemas flat and non-recursive; overly complex schemas fail with generic `Request contains an invalid argument.` (fallback option: `providerOptions.google.structuredOutputs: false`).
   - **OpenRouter:** Always pass `provider: { require_parameters: true }` so upstream endpoints don't silently ignore `json_schema`.
5. **Forward `abortSignal: req.signal`:** Connecting `req.signal` to `streamText` / `generateText` ensures clicking `stop()` in `useObject` aborts the upstream provider call and stops burning the user's BYOK tokens. ([Stopping Streams](https://ai-sdk.dev/docs/advanced/stopping-streams))

### 5.3 Vercel `maxDuration` and Fluid Compute Limits

Verified against [Vercel Functions Limitations](https://vercel.com/docs/functions/limitations), [Configuring Maximum Duration](https://vercel.com/docs/functions/configuring-functions/duration), and [Fluid Compute Docs](https://vercel.com/docs/fluid-compute):

- **Fluid Compute is enabled by default** on Vercel projects (projects created before April 23, 2025 may need to enable it in Dashboard).
- **Duration limits (Node.js runtime with Fluid Compute, including full streaming duration):**
  | Plan | Default `maxDuration` | Max `maxDuration` (GA) | Extended Max (Beta, per-function) |
  | --- | --- | --- | --- |
  | **Hobby** | `300s` (5 min) | `300s` (5 min) | — |
  | **Pro** | `300s` (5 min) | `800s` (~13.3 min) | `1800s` (30 min) |
  | **Enterprise** | `300s` (5 min) | `800s` (~13.3 min) | `1800s` (30 min) |
- **Precedence:** Exporting `export const maxDuration = 60;` directly in `route.ts` takes **#1 precedence** over `vercel.json` (#2), Dashboard (#3), and Fluid defaults (#4). Setting `60` (or `120` if exposing high-effort reasoning models) bounds runaway invocations while easily covering structured grading streams. If exceeded, Vercel terminates the invocation with `504 FUNCTION_INVOCATION_TIMEOUT`.
- **Use Node.js runtime, not Edge runtime:** Edge functions must send the first byte within `25s` (easily breached by reasoning models before emitting the first JSON token), whereas Fluid Compute Node.js functions pause **Active CPU billing** while waiting on upstream LLM network I/O and support full streaming up to `maxDuration`.
- **Concurrency & BYOK isolation:** Because Fluid Compute executes multiple concurrent requests inside the same warm Node.js function instance, **never** assign `process.env.*` or cache mutable provider singletons with user API keys; always construct providers per request via `createOpenAI({ apiKey })`, `createAnthropic({ apiKey })`, `createGoogle({ apiKey })`, and `createOpenRouter({ apiKey })`.

---

## References (Primary Sources)

1. npm Registry — `ai@7.0.183`: https://registry.npmjs.org/ai/latest
2. npm Registry — `@ai-sdk/react@4.0.188`: https://registry.npmjs.org/@ai-sdk/react/latest
3. npm Registry — `@ai-sdk/openai@4.0.125`: https://registry.npmjs.org/@ai-sdk/openai/latest
4. npm Registry — `@ai-sdk/anthropic@4.0.110`: https://registry.npmjs.org/@ai-sdk/anthropic/latest
5. npm Registry — `@ai-sdk/google@4.0.128`: https://registry.npmjs.org/@ai-sdk/google/latest
6. npm Registry — `@openrouter/ai-sdk-provider@3.1.0`: https://registry.npmjs.org/@openrouter/ai-sdk-provider/latest
7. Vercel AI SDK — Migrate AI SDK 6.x to 7.0: https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0
8. Vercel AI SDK — Migrate AI SDK 5.x to 6.0: https://ai-sdk.dev/v6/docs/migration-guides/migration-guide-6-0
9. Vercel AI SDK — Generating Structured Data: https://ai-sdk.dev/docs/ai-sdk-core/generating-structured-data
10. Vercel AI SDK — `Output` Reference: https://ai-sdk.dev/docs/reference/ai-sdk-core/output
11. Vercel AI SDK — `streamText` Reference: https://ai-sdk.dev/docs/reference/ai-sdk-core/stream-text
12. Vercel AI SDK — `zodSchema` Reference: https://ai-sdk.dev/docs/reference/ai-sdk-core/zod-schema
13. Vercel AI SDK — Object Generation (`useObject` Guide): https://ai-sdk.dev/docs/ai-sdk-ui/object-generation
14. Vercel AI SDK — `useObject` API Reference: https://ai-sdk.dev/docs/reference/ai-sdk-ui/use-object
15. Vercel AI SDK — Migrating from RSC to UI: https://ai-sdk.dev/docs/ai-sdk-rsc/migrating-to-ui
16. Vercel AI SDK — Stopping Streams: https://ai-sdk.dev/docs/advanced/stopping-streams
17. Vercel AI SDK — Error Handling (Core): https://ai-sdk.dev/docs/ai-sdk-core/error-handling
18. Vercel AI SDK — Error Handling & Deprecation Warnings (UI): https://ai-sdk.dev/docs/ai-sdk-ui/error-handling
19. Vercel AI SDK — Errors Reference (`APICallError`, `RetryError`, `LoadAPIKeyError`, `NoObjectGeneratedError`, `StreamProviderError`): https://ai-sdk.dev/docs/reference/ai-sdk-errors
20. Vercel AI SDK — OpenAI Provider: https://ai-sdk.dev/providers/ai-sdk-providers/openai
21. Vercel AI SDK — Anthropic Provider: https://ai-sdk.dev/providers/ai-sdk-providers/anthropic
22. Vercel AI SDK — Google Provider: https://ai-sdk.dev/providers/ai-sdk-providers/google-generative-ai
23. Vercel AI SDK — OpenRouter Community Provider: https://ai-sdk.dev/providers/community-providers/openrouter
24. Vercel AI SDK — OpenAI Compatible Providers: https://ai-sdk.dev/providers/openai-compatible-providers
25. Vercel AI SDK — Troubleshooting OpenAI Structured Output (`content-filter`): https://ai-sdk.dev/docs/troubleshooting/no-object-generated-content-filter
26. `vercel/ai` Source — `load-api-key.ts`: https://raw.githubusercontent.com/vercel/ai/main/packages/provider-utils/src/load-api-key.ts
27. `vercel/ai` Source — `to-text-stream.ts`: https://raw.githubusercontent.com/vercel/ai/main/packages/ai/src/text-stream/to-text-stream.ts
28. `vercel/ai` Source — `create-text-stream-response.ts`: https://raw.githubusercontent.com/vercel/ai/main/packages/ai/src/text-stream/create-text-stream-response.ts
29. `vercel/ai` Source — `use-object.ts` & `packages/react/src/index.ts`: https://raw.githubusercontent.com/vercel/ai/main/packages/react/src/use-object.ts
30. `vercel/ai` Source — Provider factories (`openai-provider.ts`, `anthropic-provider.ts`, `google-provider.ts`): https://github.com/vercel/ai/tree/main/packages
31. `vercel/ai` GitHub Issue #17974 (`textStream` / `toTextStream` drops `error` parts): https://github.com/vercel/ai/issues/17974
32. `OpenRouterTeam/ai-sdk-provider` README & `src/provider.ts`: https://github.com/OpenRouterTeam/ai-sdk-provider
33. OpenRouter Docs — Vercel AI SDK Integration, Structured Outputs, OpenAI Compatibility: https://openrouter.ai/docs/guides/community/vercel-ai-sdk
34. OpenAI API Docs — Models, GPT-6 Luna, GPT-6.1 Terra, GPT-6.2 Sol: https://developers.openai.com/api/docs/models
35. Anthropic Claude Docs — Models Overview, Pricing, Claude Haiku 5.5, Claude Sonnet 5.5: https://platform.claude.com/docs/en/models/overview
36. Google Gemini API Docs — Models, Gemini 3.1 Flash-Lite, Gemini 3.5 Flash, Pricing: https://ai.google.dev/gemini-api/docs/models
37. Vercel Docs — Fluid Compute, Functions Limitations, Configuring Maximum Duration: https://vercel.com/docs/functions/limitations
