---
name: hotelbot-system
description: "Use when working on HotelBot - the multi-tenant WhatsApp bot platform for hotels and villas. Triggers on: hotel chatbot, villa bot, guest messaging, WhatsApp hotel, Evolution API integration, hotel dashboard, booking automation, staff tasks, campaign system, reception bot, cleaning tasks, maintenance tasks, handoff logic, guest conversations, property management system, or any work in the hotelbot project directory."
---

# HotelBot System Expert

## Overview

HotelBot is a multi-tenant WhatsApp bot platform for hotels/villas. One codebase serves unlimited properties. Each property gets an AI-powered bot (Claude Haiku) that handles guest conversations, automates tasks, collects reviews, and runs campaigns.

**Project path:** `c:\Users\alex\Desktop\hotelbot`

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Framework | Next.js 16 + React 19 + TypeScript 5 |
| Database | Supabase (ref: ykvtysinxicluslzmkjj) |
| Styling | Tailwind 4 + shadcn/ui |
| AI Brain | Claude Haiku (@anthropic-ai/sdk) |
| WhatsApp | Evolution API |
| Hosting | Vercel (cron jobs included) |
| Auth | Supabase Auth (email/password) |

## Architecture: Multi-Tenant

EVERY operation is scoped to `property_id`. This is non-negotiable.

```
property_id → filters EVERYTHING:
  - Database queries (RLS enforced)
  - Webhook routing (by Evolution instance name)
  - AI context (knowledge from that property only)
  - Staff notifications (only that property's staff)
  - Dashboard (user sees only their properties)
```

**RLS helper:** `is_property_member(property_id)` - checks auth.uid() is active member.

## Project Structure

```
hotelbot/src/
├── app/
│   ├── (auth)/login, register
│   ├── (dashboard)/
│   │   ├── dashboard/         # Overview
│   │   ├── inbox/             # Guest conversations
│   │   ├── bookings/          # Booking management
│   │   ├── tasks/             # Staff task management
│   │   ├── reviews/           # Guest feedback
│   │   ├── analytics/         # Event tracking
│   │   ├── settings/          # Property config
│   │   ├── staff/             # Staff contacts
│   │   ├── campaigns/         # Message automation
│   │   └── knowledge/         # rooms, services, pricing, dates, documents, faqs
│   └── api/
│       ├── whatsapp/webhook/  # Main bot entry point
│       ├── whatsapp/send/     # Send from dashboard
│       ├── cron/tasks/        # 8 AM: auto check-in/out + cleaning tasks
│       ├── cron/campaigns/    # 9 AM: schedule + send campaigns
│       ├── cron/cleanup/      # 4 AM: clean old buffer/logs
│       └── properties/[id]/   # CRUD for all resources
├── lib/
│   ├── bot/
│   │   ├── router.ts          # Main message flow orchestrator
│   │   ├── ai-engine.ts       # Claude Haiku calls + JSON parsing
│   │   ├── context-builder.ts # Builds system prompt from DB
│   │   ├── debouncer.ts       # 7s + 3s message buffering
│   │   ├── handoff.ts         # Multi-layer handoff validation
│   │   └── guards.ts          # Self-message, multimedia, base64 filters
│   ├── whatsapp/
│   │   ├── evolution.ts       # Evolution API client (send text/media/doc)
│   │   ├── message-parser.ts  # Parse incoming webhook payload
│   │   └── interactive.ts     # Interactive message templates
│   ├── campaigns/
│   │   ├── scheduler.ts       # Trigger-based campaign scheduling
│   │   ├── review-handler.ts  # Rating detection + routing
│   │   └── templates.ts       # Variable interpolation
│   ├── tasks/
│   │   └── manager.ts         # Auto-task creation + staff commands
│   ├── supabase/              # Client/admin/middleware helpers
│   └── analytics.ts           # Event tracking
├── components/                # Dashboard UI components
├── hooks/useCrud.ts           # Generic CRUD hook
└── types/index.ts             # 30+ TypeScript interfaces
```

## Database Schema (22 Tables)

### Core
- **properties** - Hotel/villa config, AI settings, feature flags, WhatsApp config
- **profiles** - User accounts (superadmin, owner, manager, staff)
- **property_members** - Access control per property
- **staff_contacts** - Reception/cleaning/maintenance with WhatsApp phones

### Knowledge Base (AI reads from these)
- **rooms** - Room types, capacity, amenities, images
- **pricing_rules** - Tariffs (weekday/weekend/special/per_person)
- **special_dates** - High season, holidays, blocked dates
- **services** - Amenities, rules, transport, food
- **knowledge_base** - FAQ entries (13 categories)
- **property_documents** - Auto-send brochures, maps, menus

### Conversations
- **guests** - Contact info + status flow: new → in_conversation → handed_off → booked → checked_in → checked_out → archived
- **conversations** - Chat threads (active, handed_off, resolved, archived)
- **messages** - History (roles: user, assistant, system, staff)

### Operations
- **msg_buffer** - Debounce buffer
- **send_log** - Anti-loop protection
- **webhook_debug** - Debug logging
- **bookings** - Reservations (tentative/confirmed/checked_in/checked_out/cancelled/blocked)
- **tasks** - Auto-created tasks (cleaning, maintenance, restock, inspection)
- **campaigns** - Message templates with triggers
- **campaign_sends** - Scheduled delivery tracking
- **reviews** - Guest feedback + rating
- **analytics_events** - Event tracking

## Bot Engine Flow

```
Webhook POST → Parse (message-parser.ts)
    ↓
Guards: skip self-messages, multimedia-only, base64, groups
    ↓
Debounce: buffer in msg_buffer → wait 7s → check latest → wait 3s → collect all
    ↓
Find/Create Guest + Conversation (upsert pattern)
    ↓
Check Review Handler → if rating detected, save + return
    ↓
Context Builder: load rooms, services, pricing, dates, FAQs, bookings IN PARALLEL
    ↓
Build System Prompt (property-specific, dynamic availability, personality)
    ↓
Claude Haiku → JSON response: { text, handoff, handoff_reason, issue_detected, issue_description, send_document }
    ↓
3-Strategy Parse: JSON.parse → regex extraction → clean text fallback
    ↓
Handoff Validation (5 layers) → if valid: notify staff, update guest status
    ↓
Issue Detection → if true: auto-create maintenance task + notify staff
    ↓
SAVE messages to DB FIRST (never lose data)
    ↓
Send WhatsApp response → track analytics
    ↓
Auto-send documents if triggered
```

## Critical Patterns

### 1. Debounce (7s + 3s)
People send multiple messages fast. Buffer them, process together.
```typescript
// Insert to buffer → wait debounce_ms (7000) → check if still latest
// → wait debounce_catch_ms (3000) → collect all unprocessed → combine text
```

### 2. Handoff Multi-Layer Validation
```
Layer 1: AI says handoff: true
Layer 2: Client keywords ("reservar", "conectame", "cancelacion")
Layer 3: Soft confirm (bot offered → client said yes)
Layer 4: AI reason valid + NOT basic info question
Layer 5: Cooldown check (handoff_cooldown_minutes)
→ If valid: notify ALL active handoff receivers via WhatsApp
→ Guest gets direct WhatsApp link to staff
```

### 3. Anti-Loop Protection
```typescript
// send_log tracks: { property_id, phone, msg_key (first 100 chars), sent_at }
// Block if same msg_key sent >= loop_max_identical times within loop_window_seconds
```

### 4. Context Builder (AI never hallucinates)
The bot ONLY answers from database knowledge. System prompt includes:
- All rooms with real prices and availability
- All services and amenities
- FAQs from knowledge_base
- Current bookings for date-aware responses
- Property personality and tone instructions
- Strict instruction: "If you don't have the information, say so and offer to connect with staff"

### 5. Data Durability
**ALWAYS save messages to DB BEFORE sending to WhatsApp.** If send fails, we still have the record. Never lose conversation data.

### 6. Staff Commands via WhatsApp
Staff members interact with tasks by WhatsApp:
- `LISTO` → complete first pending task
- `LISTO 2` → complete 2nd pending task
- `TAREAS` → list all pending tasks

## Property Configuration (Feature Flags)

Each property toggles features independently:
```typescript
{
  module_reception: boolean,    // AI reception bot
  module_cleaning: boolean,     // Auto cleaning tasks
  module_reviews: boolean,      // Review collection
  module_upselling: boolean,    // Upselling campaigns
  audio_transcription: boolean, // WhatsApp audio → text
}
```

## API Route Pattern

All property resources follow: `/api/properties/[id]/[resource]`
- GET: list (with Supabase query)
- POST: create (validate + insert)
- PUT/PATCH: update
- DELETE: soft or hard delete

All protected by auth middleware + RLS.

## Dashboard Component Pattern

Each feature uses `useCrud<T>` hook:
```typescript
const { items, loading, create, update, remove } = useCrud<Room>({
  propertyId,
  resource: 'rooms'
});
```

## Cron Jobs (Vercel)

| Schedule | Endpoint | What it does |
|----------|----------|-------------|
| 8 AM | `/api/cron/tasks` | Auto check-in/out bookings + create cleaning tasks |
| 9 AM | `/api/cron/campaigns` | Schedule + send campaign messages |
| 4 AM | `/api/cron/cleanup` | Clean old buffer, logs, debug entries |

All verify `CRON_SECRET` header.

## Evolution API Integration

### Send Messages
```typescript
// Text
await sendText(property, phone, "Hello!", false);

// Media (image, video, audio)
await sendMedia(property, phone, mediaUrl, "Caption", "image");

// Document (auto base64 conversion)
await sendDocument(property, phone, docUrl, "menu.pdf", "Our menu");
```

### Webhook Payload Parsing
```typescript
// Extracts: phone, remoteJid, pushName, text, messageType, mediaUrl, messageId, fromMe
const parsed = parseMessage(webhookPayload);
```

### Property Resolution
```typescript
// From Evolution instance name or phone number
const property = await resolveProperty(instanceName, phoneNumber);
```

## When Adding New Features

### New Knowledge Type
1. Create migration: new table with `property_id` FK + RLS policies
2. Add TypeScript type in `types/index.ts`
3. Add to context-builder.ts (load in parallel with other knowledge)
4. Add API route: `/api/properties/[id]/[new-resource]`
5. Add dashboard page under `/knowledge/[new-resource]`
6. Add component using `useCrud<NewType>`

### New Bot Capability
1. Modify AI response schema in `ai-engine.ts` (add new JSON field)
2. Handle new field in `router.ts` after response parsing
3. Create handler logic in appropriate lib/ directory
4. Track analytics event
5. Add feature flag to properties table if toggleable

### New Campaign Trigger
1. Add trigger type to campaigns table enum
2. Add scheduling logic in `scheduler.ts`
3. Add template variables in `templates.ts`
4. Test with specific booking scenario

### New Staff Role/Command
1. Add role to staff_contacts table
2. Add command handler in `tasks/manager.ts`
3. Add notification routing logic
4. Update dashboard staff management page

## Common Mistakes to Avoid

| Mistake | Fix |
|---------|-----|
| Forgetting property_id scope | EVERY query must filter by property_id |
| Using anon key for bot operations | Bot uses SUPABASE_SERVICE_ROLE_KEY |
| Sending before saving | ALWAYS save messages to DB first |
| Hardcoding property config | Read from properties table |
| Missing RLS policy | Every new table needs SELECT/INSERT/UPDATE/DELETE policies |
| Not handling debounce | Never process messages without debounce flow |
| Skipping anti-loop check | Always check send_log before sending |
| AI responding from own knowledge | System prompt must include "only answer from provided info" |

## Environment Variables

```env
NEXT_PUBLIC_SUPABASE_URL=https://ykvtysinxicluslzmkjj.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=[anon key]
SUPABASE_SERVICE_ROLE_KEY=[service role - for bot operations]
ANTHROPIC_API_KEY=sk-ant-[Claude API key]
NEXT_PUBLIC_APP_URL=[deployment URL]
CRON_SECRET=[random secret for Vercel cron auth]
```

## Guest Status Flow

```
new → in_conversation → handed_off → booked → checked_in → checked_out → archived
                ↑              ↓
                └── resolved ──┘ (back to bot after staff resolves)
```

## Booking Status Flow

```
tentative → confirmed → checked_in → checked_out
    ↓                       ↓
cancelled               cancelled
```

## Quick Reference: Key Files

| Need to... | Edit this file |
|------------|---------------|
| Change bot behavior | `src/lib/bot/router.ts` |
| Modify AI response format | `src/lib/bot/ai-engine.ts` |
| Add knowledge to prompt | `src/lib/bot/context-builder.ts` |
| Change handoff rules | `src/lib/bot/handoff.ts` |
| Add message guards | `src/lib/bot/guards.ts` |
| Modify WhatsApp sending | `src/lib/whatsapp/evolution.ts` |
| Parse webhook differently | `src/lib/whatsapp/message-parser.ts` |
| Add campaign triggers | `src/lib/campaigns/scheduler.ts` |
| Change review logic | `src/lib/campaigns/review-handler.ts` |
| Modify task automation | `src/lib/tasks/manager.ts` |
| Add analytics events | `src/lib/analytics.ts` |
| Add API endpoint | `src/app/api/properties/[id]/` |
| Add dashboard page | `src/app/(dashboard)/` |
| Add database table | `supabase/migrations/` |
| Add TypeScript types | `src/types/index.ts` |
| Change property config | `properties` table + settings page |
