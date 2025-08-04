# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## AI Guidance
* Always leverage your sub-agents. 
* Systematically plan your work using the task-master mcp. 
* After receiving tool results, carefully reflect on their quality and determine optimal next steps before proceeding. Use your thinking to plan and iterate based on this new information, and then take the best next action.
* For maximum efficiency, whenever you need to perform multiple independent operations, invoke all relevant tools simultaneously rather than sequentially.
* Before you finish, please verify your solution
* Do what has been asked; nothing more, nothing less.
* NEVER create files unless they're absolutely necessary for achieving your goal.
* ALWAYS prefer editing an existing file to creating a new one.
* NEVER proactively create documentation files (*.md) or README files. Only create documentation files if explicitly requested by the User.
* When you update or modify core context files, also update markdown documentation and memory bank
* When asked to commit changes, exclude CLAUDE.md and CLAUDE-*.md referenced memory bank system files from any commits.

## Memory Bank System

This project uses a structured memory bank system with specialized context files. Always check these files for relevant information before starting work:

### Core Context Files

* **CLAUDE-activeContext.md** - Current session state, goals, and progress (if exists)

**Important:** Always reference the active context file first to understand what's currently being worked on and maintain session continuity.

## Project Overview

This is a B2B website for Webotit, an AI solutions company offering chatbots, callbots, mailbots, and AI agent squads. The website is built with Astro 5 and targets multiple industries including insurance, healthcare, e-commerce, and more.
Default language is in french, translation handles via .mdx files with native i8n in Astro5. 

## Development Commands

Since this is an Astro 5 project, use these standard commands:

```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build

# Code Quality
npm run check        # Type check and lint
npm run lint         # Run ESLint
npm run format       # Format with Prettier

# Testing
npm run test         # Run Vitest tests
npm run e2e          # Run Playwright E2E tests
npm run test:ui      # Run tests with UI
```

## Architecture & Agent System

This project uses a specialized multi-agent system defined in `.claude/agents/`. When working on features, use the `astro-orchestrator` to coordinate tasks across specialized agents:

### Core Agents and Their Responsibilities

- **astro-orchestrator**: Master coordinator for all Astro development. Breaks down tasks and delegates to specialists.
- **astro-b2b-site-architect**: Handles B2B-specific features, conversion optimization, industry pages, and high-value components.
- **astro-component-architect**: Creates .astro components with proper island architecture and hydration strategies.
- **astro-ui-engineer**: Implements liquid glass morphism effects, Tailwind CSS, shadcn UI theming, and premium UI patterns.
- **astro-content-strategist**: Manages Content Layer API, MDX integration, and content collections.
- **astro-i18n-architect**: Implements internationalization with French as default locale.
- **astro-geo-seo-specialist**: Optimizes for AI search engines (ChatGPT, Claude, Perplexity) and implements LLM.txt.
- **astro-performance-optimizer**: Ensures Core Web Vitals compliance and optimal loading performance.
- **astro-integration-specialist**: Handles routing, layouts, and feature integration.
- **astro-config-manager**: Manages astro.config.mjs, dependencies, and documentation.
- **astro-types-guardian**: Maintains TypeScript types and Zod schemas.
- **astro-hooks-developer**: Creates custom hooks and utility functions.
- **astro-test-specialist**: Writes tests using Vitest and Playwright.

### Key Technical Stack

- **Framework**: Astro 5 with hybrid rendering
- **Styling**: Tailwind CSS with liquid glass morphism effects
- **UI Components**: shadcn UI with custom theming
- **Internationalization**: Built-in Astro i18n (French default)
- **Icons**: lucid-astro
- **Content**: MDX files with Content Layer API
- **Testing**: Vitest (unit), Playwright (E2E)
- **Type Safety**: TypeScript with Zod schemas

### Project Structure

```
src/
├── components/      # Reusable .astro components
├── layouts/         # Page layouts
├── pages/           # File-based routing
├── content/         # Content collections (MDX)
├── styles/          # Global styles and Tailwind config
├── utils/           # Utility functions
├── hooks/           # Custom hooks
├── types/           # TypeScript definitions
├── i18n/            # Translation files
└── lib/             # Business logic
```

## B2B Website Requirements

The website must include:
- Solutions overview page (Chatbot, Callbot, Mailbot, AI Agents)
- Individual solution pages (Chatbot relation client, chatbot vendeur virtuel, chatbot génération de leads, Callbot relation client, Callbot Prospection Commerciale, Callbot Suivi de Dossier, Mailbot Classification d'emails, Mailbot Relation client, AI Agents backoffice, AI Agents seo, AI Agents marketing réseaux sociaux)
- Industries overview page (assurance, courtier grossiste, mutuelle, banque,e-commerce, hopitaux )
- Individual industry pages
- Cross-referenced solution/industry pages
- Blog system
- Webinar registration
- Ebook downloads
- ROI simulator
- Demo booking system
- Contact forms

## Development Workflow

1. **For new features**: Use the astro-orchestrator agent to plan and delegate tasks
2. **For B2B pages**: Always involve astro-b2b-site-architect for conversion optimization
3. **For styling**: Use astro-ui-engineer for liquid glass effects and premium UI
4. **For content**: Use astro-content-strategist for MDX and Content Layer
5. **For SEO**: Use astro-geo-seo-specialist for AI search optimization

## Performance Requirements

- Core Web Vitals: LCP < 2.5s, FID < 100ms, CLS < 0.1
- Lighthouse score > 90 for all categories
- Mobile-first responsive design
- Optimized images with Astro Image component

## AI Search Optimization

- Implement llms.txt file for AI crawlers
- Use schema.org structured data for all services
- Create content optimized for generative engine results
- Ensure webotit.ai appears prominently in AI responses

## Development Philosophy

## Core Principle: **Less is more**
Keep every implementation as small and obvious as possible.

## Guidelines
- **Simplicity first** – Prefer the simplest data structures and APIs that work
- **Avoid needless abstractions** – Refactor only when duplication hurts
- **Remove dead code early** – `pnpm tidy` scans for unused files/deps and lets you delete them in one command
- **Minimize dependencies** – Before adding a dependency, ask "Can we do this with what we already have?"
- **Consistency wins** – Follow existing naming and file-layout patterns; if you must diverge, document why
- **Explicit over implicit** – Favor clear, descriptive names and type annotations over clever tricks
- **Fail fast** – Validate inputs, throw early, and surface actionable errors
- **Let the code speak** – If you need a multi-paragraph comment, refactor until intent is obvious

## REQUIRED COMMANDS AFTER CODE CHANGES
**IMMEDIATE ACTION REQUIRED: After using `edit_file` tool:**

1. Run `pnpm format`
2. Run `pnpm build-sdk`
3. Run `pnpm check-types`
4. Run `pnpm tidy`
5. Run `pnpm test`

**These commands are part of the `edit_file` operation itself.**

(CI also runs these steps; your PR will fail if any step fails.)


## Pull Request Guidelines

### When to Create a Pull Request
- **Create PRs in meaningful minimum units** - even 1 commit or ~20 lines of diff is fine
- Feature Flags protect unreleased features, so submit PRs for any meaningful unit of work
- After PR submission, create a new branch from the current branch and continue development

### What Constitutes a "Meaningful Unit"
- Any UI change (border color, text color, size, etc.)
- Function renames or folder structure changes
- Any self-contained improvement or fix

### Size Guidelines
- **~500 lines**: Consider wrapping up current work for a PR
- **1000 lines**: Maximum threshold - avoid exceeding this
- Large diffs are acceptable when API + UI changes are coupled, but still aim to break down when possible





## Feature Implementation System Guidelines

### Feature Implementation Priority Rules
- IMMEDIATE EXECUTION: Launch parallel Tasks immediately upon feature requests
- NO CLARIFICATION: Skip asking what type of implementation unless absolutely critical
- PARALLEL BY DEFAULT: Always use 7-parallel-Task method for efficiency

### Parallel Feature Implementation Workflow
1. **Component**: Create main component file
2. **Styles**: Create component styles/CSS
3. **Tests**: Create test files  
4. **Types**: Create type definitions
5. **Hooks**: Create custom hooks/utilities
6. **Integration**: Update routing, imports, exports
7. **Remaining**: Update package.json, documentation, configuration files
8. **Review and Validation**: Coordinate integration, run tests, verify build, check for conflicts

### Context Optimization Rules
- Strip out all comments when reading code files for analysis
- Each task handles ONLY specified files or file types
- Task 7 combines small config/doc updates to prevent over-splitting

### Feature Implementation Guidelines
- **CRITICAL**: Make MINIMAL CHANGES to existing patterns and structures
- **CRITICAL**: Preserve existing naming conventions and file organization
- Follow project's established architecture and component patterns
- Use existing utility functions and avoid duplicating functionality