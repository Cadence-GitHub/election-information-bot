# Test Scenarios

Test scenarios describe how the chatbot should work, what users should experience, and what bias concerns must be checked.

## Why Test Scenarios?

1. **Design before code** - We validate our design against these scenarios before writing any code
2. **Bias prevention** - Explicit bias checks force us to think about neutrality
3. **Test automation** - These become specifications for automated tests
4. **Documentation** - Clear examples of expected behavior

## Current Scenarios

- [01-candidate-directory-display.md](01-candidate-directory-display.md) - Candidate information queries, comparisons, and equal treatment

## Planned Scenarios

- [ ] Election logistics Q&A (when, where, how to vote)
- [ ] Candidate comparison queries (user-initiated comparisons on specific topics)
- [ ] Source citation verification (every response cites sources correctly)
- [ ] Information imbalance disclosure (system warns when data is uneven between candidates)
- [ ] Municipal government explainer queries (how does council work, budget process, etc.)
- [ ] Community FAQ / popular topics display
- [ ] Out-of-scope question handling (provincial matters, "who should I vote for", personal opinions)
- [ ] Data source transparency (user asks where information comes from)
- [ ] Error handling (question about candidate not in system, ambiguous queries)
- [ ] Mobile responsive chatbot interface

## How to Create Test Scenarios

### Preferred: Use Claude Code (Recommended)

The easiest way is to describe what you want to test to Claude Code, and Claude will help you write it.

**Steps:**
1. Go to [claude.ai/code](https://claude.ai/code) and connect to this repository
2. Tell Claude what feature you want to test:
   ```
   "I want to create a test scenario for the source citation feature"
   ```
3. Answer Claude's clarifying questions about the feature
4. Claude will write the test scenario using the template
5. Review and submit the PR

Claude will ask questions like:
- What should users see when they ask this question?
- What actions can users take?
- What could create bias in this feature?
- What edge cases should we consider?

### Alternative: Manual Creation

If you prefer to write manually:

1. Copy [TEMPLATE.md](TEMPLATE.md) to `##-brief-description.md`
2. Fill in all sections (especially Bias Checks!)
3. Update this README's "Current Scenarios" list
4. Submit a PR

See [TEMPLATE.md](TEMPLATE.md) for the structure.

## What Makes a Good Test Scenario?

- **Clear purpose** - One sentence explaining what this validates
- **Specific actions** - Step-by-step user actions (what the user asks the chatbot)
- **Feature-specific bias checks** - Not generic, but tailored to this feature
- **Edge cases in Notes** - Important unusual situations to consider

Avoid generic checklists - accessibility, security, etc. are implicit in our project design.
Don't duplicate the same bias checks in every test - focus on what's unique to this feature.

## Need Help?

- Ask in Slack
- Look at [01-candidate-directory-display.md](01-candidate-directory-display.md) as an example
- Read [PROJECT_OVERVIEW.md](../PROJECT_OVERVIEW.md) to understand what we're building

## For AI Agents

If you're Claude Code or another AI agent, see [AGENTS.md](AGENTS.md) for instructions on how to help humans create test scenarios.
