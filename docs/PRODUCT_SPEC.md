# CreatorHub — Product Specification

## Product
CreatorHub is a practical workspace for creators and small businesses to plan campaigns, manage creative assets and produce reusable content briefs and social copy.

## Target users
Independent designers, social media managers, small businesses, student organisations and content creators.

## MVP journey
Create workspace → set brand profile → create a campaign → add content tasks → upload assets → draft captions and creative briefs → review status → export/share deliverables.

## MVP modules
1. Authentication and personal workspace
2. Brand profiles: name, description, colours, voice and logo
3. Campaigns and content calendar
4. Content items with platform, format, status and due date
5. Asset library with folders, tags and previews
6. Caption and brief editor with reusable templates
7. Approval comments and revision status
8. Exportable campaign overview

## Core data model
User, Workspace, WorkspaceMember, BrandProfile, Campaign, ContentItem, Asset, AssetTag, Comment, Template.

## AI integration boundary
AI generation is an optional provider-backed capability behind a server-side adapter. API keys remain server-side. Show users when content is AI-generated, allow editing, and handle provider errors and usage limits. The product must remain useful without AI credentials.

## Security
Workspace membership governs access. Validate uploads, enforce file size/type limits, use signed URLs for private assets and rate-limit generation endpoints. Never expose provider keys to browsers.

## Suggested stack
Next.js, TypeScript, Tailwind, Supabase/Postgres/Storage, provider adapter for optional AI, Vitest and Playwright.

## Non-goals for MVP
No full Photoshop/Canva replacement, automated posting to every social network or unlimited AI generation.

## Acceptance criteria
- Users can create a campaign and manage its content workflow.
- Assets are private to authorised workspace members.
- Campaigns can be exported.
- AI provider absence does not break core workflows.
- Usage limits and provider failures are handled clearly.
