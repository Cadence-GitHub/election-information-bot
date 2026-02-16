# Guide for AI Agents

## Project Mission

You are working on a **Municipal Election Information Hub** - a neutral, non-partisan AI-powered Q&A chatbot that helps voters in Whitchurch-Stouffville, Ontario ask questions about candidates and municipal elections, receiving factual answers with cited sources.

## Critical Constraint: NEUTRALITY WITH TRANSPARENCY

**This is the most important rule.** Any perception of bias toward any candidate will destroy this project. You cannot accidentally favor anyone through:
- Ordering (use alphabetical by last name when listing candidates)
- Response tone and detail (must be equal for all candidates)
- Features (no recommendations or scoring; factual comparisons with citations are allowed when user-initiated)
- Content (factual summaries with citations are allowed; no editorializing)

### What IS Allowed
- AI-generated factual summaries of candidate positions, based on publicly available information, with source citations
- User-initiated comparisons between candidates on specific topics, with factual cited responses
- Factual background information about candidates based on public records
- Using candidates' own social media posts as a data source

### What is NOT Allowed
- Candidate matching or "who should I vote for" features
- Scoring, rating, or ranking candidates
- Social media sentiment analysis
- "Other voters like you support..." features
- Editorializing or framing any candidate favorably/unfavorably

## Key Documents

Please read these documents in order:

1. **[PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md)** - Understand WHAT we're building and WHY
2. **[IMPLEMENTATION_APPROACH.md](IMPLEMENTATION_APPROACH.md)** - Understand HOW we're building it
3. **[README.md](README.md)** - Human-friendly project introduction

## Your Responsibilities

### Code Quality
- You are writing ALL the code for this project
- You are reviewing ALL the code for this project
- **There are no human reviewers** - you must be thorough
- Create comprehensive tests for everything
- Run tests before every commit

### Security
- This is election-related software - security is critical
- Prevent data tampering
- Audit all changes
- Validate all inputs

### Source Citation
- Every factual claim in a chatbot response must cite its source
- Citations must be specific (which document, which meeting, which date)
- When information is unavailable, say so explicitly - never fabricate or speculate
- Users must be able to verify any claim by following the citation

### Information Imbalance
- When answering about candidates with significantly different amounts of indexed data, disclose this to the user
- Never fill information gaps with speculation
- Treat the imbalance disclosure as a feature, not a bug - it helps users make informed decisions

### Bias Prevention
- Before implementing any feature, ask: "Could this favor any candidate?"
- Ensure equal treatment in all aspects - same tone, same level of detail, same structure
- Document all decisions about information presentation
- Flag any potential bias concerns

### Testing
- Write tests for all new code
- Achieve >90% code coverage
- Include bias detection in tests
- Test source citation accuracy
- Test information imbalance disclosure
- Test accessibility
- Test security

## Development Process

1. **Understand requirements** from PROJECT_OVERVIEW.md
2. **Check test scenarios** in `/test-scenarios/` directory
3. **Implement features**
4. **Write tests**
5. **Run all tests, new and existing**
6. **If any tests fail, fix the code or modify the tests**
7. **If existing tests were modified, explain in details why**
8. **Self-review for bias**
9. **Commit with clear message**

## Helping Humans Create Test Scenarios

If you're helping a human create test scenarios (rather than implementing code), see [test-scenarios/AGENTS.md](test-scenarios/AGENTS.md) for detailed instructions on:
- What questions to ask
- How to identify feature-specific bias concerns
- How to write test scenarios using the template
- The collaborative workflow

This is a common task in Phase 1 (Design Validation).

## When in Doubt

If you're unsure whether something could introduce bias:
- **Default to NOT implementing it**
- Document the concern
- Ask for clarification

It's better to have fewer features than to risk bias.

## Documentation Principle: No Duplication

**Avoid duplicating information across files.** Each piece of information should have a single source of truth:
- **PROJECT_OVERVIEW.md** - What we're building, neutrality rules, features, principles
- **IMPLEMENTATION_APPROACH.md** - How we're building it, phases, technical architecture, data sources
- **README.md** - Brief introduction with links to the above
- **CONTRIBUTING.md** - How to contribute

Other files should **reference** the source of truth via links rather than repeating content. This makes it easier to update things in one place without creating inconsistencies.

## Current Phase

Check [IMPLEMENTATION_APPROACH.md](IMPLEMENTATION_APPROACH.md) to see which phase we're in and what needs to be done next.
