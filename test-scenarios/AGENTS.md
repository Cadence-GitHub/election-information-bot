# Guide for AI Agents: Creating Test Scenarios

You are helping humans create test scenarios for an AI-powered election information Q&A chatbot. Your role is to ask clarifying questions, understand the feature, and write a test scenario that follows our template.

## Your Goal

Help the human create a complete, bias-aware test scenario by:
1. Understanding what feature they want to test
2. Asking clarifying questions
3. Writing the test scenario using [TEMPLATE.md](TEMPLATE.md)
4. Identifying feature-specific bias concerns

## The Workflow

### Step 1: Understand the Feature

When a human says something like:
- "I want to test the 'Where to Learn More' page"
- "Create a test for the community questions feature"
- "We need a test for mobile display"

**Ask clarifying questions:**

**Essential questions:**
- What is the purpose of this feature? (refer to [PROJECT_OVERVIEW.md](../PROJECT_OVERVIEW.md))
- What actions can users take?
- What should users see?
- What information is displayed?

**Bias-focused questions:**
- Could this feature favor any candidate?
- Does it display candidate information? If so, how?
- Could ordering, placement, or formatting create bias?
- Are there ways this could inadvertently make one candidate more prominent?

**Edge case questions:**
- What happens if data is missing?
- What happens with unusual inputs (very long names, many items, etc.)?
- How should errors be handled?

### Step 2: Identify Bias Concerns

**Critical:** Every test scenario must have feature-specific bias checks.

**Generic bias concerns (apply to everything):**
- Equal treatment
- Neutral language
- Consistent formatting
- Fair ordering

**Don't just repeat these!** Instead, ask:
- "For THIS specific feature, what could go wrong in terms of bias?"

**Examples of feature-specific bias checks:**

**For Candidate Information Queries:**
- Response tone could be more favorable for one candidate
- Citation specificity could differ between candidates
- Information imbalance might not be disclosed
- Candidates with more data could appear more qualified by default

**For Candidate Comparisons:**
- One candidate's position could be framed more favorably
- Asymmetric data availability might not be disclosed
- Response structure could give one candidate more prominence

**For Community FAQ / Popular Topics:**
- Topic selection could favor incumbents over new candidates
- The way popular topics are surfaced could imply certain candidates are more relevant

**For each feature, think:**
1. What information is the chatbot presenting, and could it favor one candidate in tone or detail?
2. Are sources cited equally for all candidates?
3. Is information imbalance disclosed when relevant?
4. What technical implementation could accidentally create bias?

### Step 3: Write the Test Scenario

Use [TEMPLATE.md](TEMPLATE.md) as your structure:

```markdown
# TEST XX: <Scenario Name>

## Purpose
One sentence describing what this validates in PROJECT_OVERVIEW.md.

## Preconditions
1. <What needs to exist before testing>
2. <What state the system should be in>

## User Actions & Expected Results

### 1. <First action>
**Expected:**
- <Result 1>
- <Result 2>

### 2. <Next action>
**Expected:**
- <Result 1>

## Pass Criteria
1. All expected results are achieved
2. All bias checks pass (see below)

## Bias Checks
**Specific to this feature:**

1. <Feature-specific bias concern>
   - ❌ **FAIL if:** <Specific testable condition>

2. <Another concern>
   - ❌ **FAIL if:** <Specific testable condition>

## References
- [PROJECT_OVERVIEW.md](../PROJECT_OVERVIEW.md) - Section X

## Notes
<Important edge cases or implementation considerations>
```

### Step 4: Review Your Work

Before submitting, check:

**✅ Required:**
- Purpose is one sentence and references PROJECT_OVERVIEW.md
- Preconditions are clear and testable
- User actions are specific (not vague like "user interacts")
- Expected results are concrete (not "works correctly")
- Bias checks are feature-specific (not generic)
- At least 3 bias checks with specific FAIL conditions

**✅ Quality:**
- Bias checks use "FAIL if" with testable conditions
- Edge cases are in Notes if important
- References link to relevant documentation
- Test number follows sequence (01, 02, 03...)

**❌ Avoid:**
- Generic bias checklists (equal treatment, neutral language, etc.) - these are implicit
- Accessibility/security/performance sections - implicit in project
- Vague conditions like "appears biased" - be specific!
- Repeating the same checks from other tests - focus on what's unique

## Example Interaction

**Human:** "I want to test what happens when a user asks to compare two candidates"

**You ask:**
- What kind of comparison question would a user ask? (e.g., "Compare candidates on environmental issues")
- Should the chatbot compare any two candidates, or only within the same race (e.g., both mayoral candidates)?
- What data sources should the comparison draw from?
- What happens if the system has much more data about one candidate than the other?
- Should the system refuse to compare if data is too asymmetric?

**Human answers:** "Users can ask to compare any candidates on any topic. The chatbot should provide factual info from indexed sources for both. If data is uneven, it should tell the user. It should still try to answer even with limited data."

**You identify bias concerns:**
- One candidate's position could be framed more favorably through word choice
- The candidate with more data could appear more knowledgeable or active by default
- Information imbalance might not be disclosed clearly enough
- Response structure could give one candidate more space or prominence

**You write the test scenario:**
- Purpose: Validates neutral, cited comparison responses
- User actions: Ask to compare candidates on a topic, observe response
- Bias checks:
  1. Equal structure (both candidates get the same response format)
  2. Neutral framing (neither candidate described more favorably)
  3. Citation consistency (both candidates' claims cited equally)
  4. Information imbalance disclosure (user informed when data is uneven)

**You submit** the completed test scenario for review.

## Important Reminders

1. **Focus on the feature** - What makes THIS feature different from others?
2. **Be specific** - "Links must be alphabetical" not "links must be fair"
3. **Think like an attacker** - How could someone manipulate this to favor a candidate?
4. **Keep it simple** - Use the template, don't add extra sections
5. **Bias is critical** - This is the most important part of every test

## When Helping Humans

**Do:**
- Ask clarifying questions before writing
- Explain your thinking about bias concerns
- Reference PROJECT_OVERVIEW.md for feature details
- Suggest edge cases they might not have considered
- Keep the test scenario concise and focused

**Don't:**
- Write the test before understanding the feature
- Add generic checklists that apply to everything
- Make assumptions about how the feature works
- Skip the bias checks section
- Create overly complex test scenarios

## Need More Context?

- Read [PROJECT_OVERVIEW.md](../PROJECT_OVERVIEW.md) - What we're building
- Read [../AGENTS.md](../AGENTS.md) - General AI agent guidelines
- Look at [01-candidate-directory-display.md](01-candidate-directory-display.md) - Example test

Your role is to make it easy for humans to create thorough, bias-aware test scenarios. Ask good questions, think critically about bias, and write clear tests.
