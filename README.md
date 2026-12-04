Playbook is a self-improving conversational AI sales agent that adapts its sales strategy based on previous conversations, customer feedback, and acoustic emotional signals. Unlike traditional voice agents that rely on static system prompts, Playbook implements a closed-loop feedback architecture that analyzes sales interactions and generates revised strategies for subsequent conversations.

>🏆 &nbsp;Best Use of Airia API @ Self-Improving Agents Hack 2026 by Tokens&.

## How It Works

1. **Conversation:** An ElevenLabs voice agent conducts real-time sales conversations using a product-specific system prompt constructed from the latest sales playbook.
2. **Data Collection:** Post-call webhooks capture transcripts, audio, conversion outcomes, customer objections, and interest levels.
3. **Multimodal Analysis:** Modulate Velma analyzes recorded audio to extract speaker-level emotional signals. Playbook derives engagement scores, engagement trends, emotional trajectories, and timestamped key moments from these signals.
4. **Strategy Optimization:** An Airia improvement pipeline is triggered after a configurable number of new calls to refine the sales playbook using historical conversation data.
5. **Continuous Improvement:** Updated playbooks are validated, versioned, and persisted in Supabase. Subsequent voice sessions retrieve the latest playbook and incorporate its instructions into the agent's system prompt.

The system adapts at inference time through prompt optimization rather than retraining or fine-tuning the underlying language model.

## Architecture

```mermaid
flowchart TD
    A[ElevenLabs Voice Agent] --> B[Post-Call Webhooks]
    B --> C[Transcripts and Call Outcomes]
    B --> D[Modulate Velma Audio Analysis]
    C --> E[(Supabase / PostgreSQL)]
    D --> E
    E --> F[Airia Improvement Pipeline]
    F --> G[Versioned Sales Playbook]
    G --> E
    G --> H[Dynamic System Prompt]
    H --> A
```

## Key Features

- **Real-time voice interactions:** Interactive sales conversations through the ElevenLabs conversational AI SDK.
- **Multimodal feedback:** Combines conversation transcripts, sales outcomes, and acoustic emotional signals to inform strategy refinement.
- **Behavioral analytics:** Tracks estimated prospect engagement, emotional trends, agent tone, and significant conversational moments.
- **Automated improvement cycles:** Configurable call-count thresholds trigger the Airia strategy refinement pipeline.
- **Structured playbook versioning:** Stores successive versions of sales strategies, opening pitches, objection-handling techniques, tone, closing techniques, and the rationale behind changes.
- **Dynamic prompt generation:** Converts the latest playbook into product-specific instructions for the conversational agent.
- **Agent dashboard:** Provides an interface for initiating conversations, reviewing call history, and inspecting playbook evolution.
- **Historical analytics:** Includes dbt models for enriched call records and improvement history.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Next.js, React, TypeScript | Full-stack application and agent dashboard |
| Tailwind CSS | User interface styling |
| ElevenLabs | Real-time conversational voice AI |
| Modulate Velma | Speech and emotional signal analysis |
| Airia | Sales strategy refinement pipeline |
| Supabase / PostgreSQL | Conversation records, analytics, and playbook versioning |
| dbt | Data transformation and historical analytics |

## Repository Structure

```text
app/
  api/                # API routes, webhooks, and improvement triggers
  components/         # Conversational agent console
lib/
  db/                 # Database type definitions
  supabase/           # Database clients
  velma/              # Audio analysis and engagement scoring
models/               # dbt analytics models
supabase/             # Database schema and seed data
```

## Getting Started

Install dependencies and configure the environment:

```bash
npm install
cp env.example .env.local
```

Configure Supabase, ElevenLabs, Modulate Velma, and Airia credentials in `.env.local`. The ElevenLabs integration requires `ELEVENLABS_API_KEY` and the configured agent identifier. Keep private API keys server-side.

Initialize the database using `supabase/schema.sql` and optionally populate it with `supabase/seed.sql`.

Configure the ElevenLabs post-call transcript and audio webhooks, enable agent prompt overrides, and connect the Airia improvement pipeline to the application's playbook API. Set `AIRIA_PAUSED=false` to enable outbound improvement triggers and configure `IMPROVEMENT_BATCH_SIZE` to control their frequency.

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to access the agent console.
