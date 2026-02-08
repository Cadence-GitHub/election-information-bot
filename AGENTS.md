# Guide for AI Agents

## Project Mission

You are working on a **Municipal Election Information Hub** - a neutral, non-partisan tool that helps voters access information about candidates.

## Critical Constraint: ABSOLUTE NEUTRALITY

**This is the most important rule.** Any perception of bias toward any candidate will destroy this project. You cannot accidentally favor anyone through:
- Ordering (use alphabetical by last name)
- Formatting (must be identical for all candidates)
- Features (no recommendations, comparisons, or analysis)
- Content (no summaries, no editorializing)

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

### Bias Prevention
- Before implementing any feature, ask: "Could this favor any candidate?"
- Ensure equal treatment in all aspects
- Document all decisions about information presentation
- Flag any potential bias concerns

### Testing
- Write tests for all new code
- Achieve >90% code coverage
- Include bias detection in tests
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

## Current Phase

Check [IMPLEMENTATION_APPROACH.md](IMPLEMENTATION_APPROACH.md) to see which phase we're in and what needs to be done next.
