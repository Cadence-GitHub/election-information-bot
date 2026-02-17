# Contributing to Election Information Hub

Welcome! We're excited to have you contribute to this project. This guide will help you get started.

## About This Project

This is an **open-source, community-driven project** by [AI Circle](https://aicircle.ca). We're building a neutral, non-partisan AI-powered Q&A chatbot to help voters in Whitchurch-Stouffville, Ontario access factual, cited information about municipal election candidates while demonstrating AI-first development practices.

## Core Principles

Before contributing, please understand our core principles:

1. **Neutrality With Transparency** - No feature can favor any candidate; every claim cites its source
2. **Transparency** - All work is done in public
3. **AI-First Development** - Code is written and reviewed by AI agents
4. **Community Collaboration** - Everyone is welcome
5. **Quality Over Speed** - We prioritize correctness and neutrality over rapid delivery

## How to Contribute

### Using Claude Code (Recommended for Easy Contributing)

The easiest way to contribute is using **Claude Code in your browser**. It handles branching, commits, and pull requests automatically!

**Prerequisites:** A free [GitHub account](https://github.com/signup) - if you don't have one yet, it takes about 2 minutes to create.

#### Step 1: Access Claude Code
1. Go to [claude.ai/code](https://claude.ai/code)
2. Click the button to connect to a GitHub repository (authenticate with GitHub if prompted)
3. Enter: `Cadence-GitHub/election-information-bot`

#### Step 2: Make Your Changes
1. Tell Claude what you want to work on
2. Claude will automatically:
   - Create a new branch for your work
   - Make the changes
   - Run tests
   - Commit the changes

#### Step 3: Submit Your Work
1. Ask Claude to create a pull request
2. Claude will:
   - Push your branch to GitHub
   - Create a PR with a description
   - Link to the PR for you

#### Step 4: Wait for Review
- AI agents will review your PR
- If changes are needed, continue working with Claude
- Once approved, your changes will be merged!

### Traditional Git Workflow (Alternative)

If you prefer using git directly:

```bash
# Fork the repository on GitHub

# Clone your fork (or clone the main repo directly if you have write access)
git clone https://github.com/Cadence-GitHub/election-information-bot.git
cd election-information-bot

# Create a branch
git checkout -b feature/your-feature-name

# Make your changes
# ...

# Commit your changes
git add .
git commit -m "Description of changes"

# Push to your fork
git push origin feature/your-feature-name

# Create a Pull Request on GitHub
```

## What Can You Contribute?

### 1. Data Collection & Source Identification
**Critical for the project - no coding required!**

We need to build a comprehensive collection of source data before the chatbot can be useful. You can help by:
- Sharing URLs to relevant data sources (council meeting minutes, news articles, candidate websites)
- Helping identify candidates and their publicly available information
- Helping with transcription of council meeting video recordings
- Reviewing collected data for accuracy
- Flagging sources that may be biased or unreliable
- Sharing findings in the project Slack channel or via GitHub issues

**How to contribute:**
- Post source URLs and information in our Slack channel
- Or open a GitHub issue with data source suggestions

### 2. Design & Documentation
**No coding required!**

- Review [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md) and suggest improvements
- Create new test scenarios in `/test-scenarios/`
- Identify potential bias issues
- Improve documentation clarity
- Add accessibility considerations

**How to contribute:**
- Open an issue describing your suggestion
- Or submit a PR with documentation changes

### 3. Test Scenarios
**Perfect for non-developers!**

We need comprehensive test scenarios that describe:
- User actions
- Expected results
- Bias checks
- Edge cases

See [test-scenarios/01-candidate-directory-display.md](test-scenarios/01-candidate-directory-display.md) for an example.

**How to contribute:**
1. Create a new `.md` file in `/test-scenarios/`
2. Follow the structure in existing scenarios
3. Include comprehensive bias checks
4. Submit a PR

### 4. Code (AI-First Approach)

**Important:** All code must be written by AI agents.

**Process:**
1. Open an issue describing what you want to build
2. Use Claude Code to implement it
3. Ensure Claude creates comprehensive tests
4. Submit a PR
5. AI agents will review the code

**Claude's responsibilities:**
- Write the code
- Write comprehensive tests
- Check for bias in implementation
- Document the changes
- Self-review before submission

### 5. Bias Auditing
**Critical role for humans!**

We need humans to review features for potential bias:
- Review PRs for equal treatment of candidates
- Test chatbot responses for equal treatment across candidates
- Review AI-generated responses for neutral tone and accurate citations
- Check that documentation doesn't favor anyone
- Verify source citation accuracy

**How to contribute:**
- Add bias audit comments to PRs
- Open issues for bias concerns
- Review test scenarios for missed bias cases

### 6. Verification & Testing
**Essential human role!**

- Verify source citation links actually work
- Test chatbot responses for accuracy and source citation
- Test accessibility with screen readers
- Check mobile responsiveness
- Validate that information is accurate

**How to contribute:**
- Comment on PRs with verification results
- Open issues for broken links or inaccurate responses
- Test staging deployments

## Contributing Guidelines

### Before You Start

1. **Read the documentation:**
   - [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md) - What we're building
   - [IMPLEMENTATION_APPROACH.md](IMPLEMENTATION_APPROACH.md) - How we're building it
   - [AGENTS.md](AGENTS.md) - Guidelines for AI agents

2. **Check existing issues:**
   - See if someone is already working on it
   - Avoid duplicate work

3. **Open an issue first for major changes:**
   - Discuss your approach
   - Get feedback before investing time

### Commit Message Guidelines

Use clear, descriptive commit messages:

```
Add candidate information query test scenario

- Created test scenario for chatbot candidate queries
- Included comprehensive bias checks
- Added edge cases for missing information
```

**Format:**
- First line: Brief summary (50 chars or less)
- Blank line
- Detailed description with bullet points

### Pull Request Guidelines

Your PR should include:

1. **Clear Description:**
   - What does this change?
   - Why is it needed?
   - How does it maintain neutrality?

2. **Bias Impact Statement:**
   - "This change does not affect candidate display or comparison"
   - Or: "This change affects all candidates equally by..."

3. **Tests:**
   - For code changes: automated tests must be included
   - For documentation: describe how you verified accuracy

4. **Checklist:**
   ```markdown
   - [ ] Read PROJECT_OVERVIEW.md
   - [ ] Tests added/updated
   - [ ] Documentation updated
   - [ ] Bias impact considered
   - [ ] All tests passing
   ```

### Code Review Process

1. **Automated Checks:**
   - Tests must pass
   - Linting must pass
   - No security vulnerabilities

2. **AI Agent Review:**
   - Code quality
   - Test coverage
   - Bias prevention
   - Security considerations

3. **Human Verification:**
   - Bias audit
   - Link verification (if applicable)
   - Accessibility check (if UI changes)

### What We're Looking For

✅ **Good Contributions:**
- Clear, well-documented changes
- Comprehensive tests
- Bias considerations addressed
- Neutral language
- Accessible features

❌ **Changes We Cannot Accept:**
- Features that could favor any candidate
- Code without tests
- Changes that reduce accessibility
- Undocumented changes
- Bias in documentation or code

## Communication

### Slack
Join our public Slack workspace for discussions:
- Ask questions
- Share ideas
- Coordinate with other contributors
- Participate in meetings

[Slack invitation link - to be added]

### GitHub Issues
- **Bug reports:** Describe the issue and how to reproduce it
- **Feature requests:** Explain the feature and why it maintains neutrality
- **Questions:** Ask for clarification on approach or requirements

### Meetings
We hold regular open meetings:
- Design reviews
- Bias audits
- Technical discussions
- Community Q&A

Check [AI Circle website](https://aicircle.ca) for schedule.

## Getting Help

Stuck? Need help?

1. **Check documentation first** - Most answers are in PROJECT_OVERVIEW.md or IMPLEMENTATION_APPROACH.md
2. **Search existing issues** - Your question might already be answered
3. **Ask in Slack** - Community members are happy to help
4. **Open a GitHub issue** - Label it as "question"
5. **Join a meeting** - Get real-time help from the community

## Recognition

All contributors are recognized:
- Contributors list in README
- Credit in release notes
- Mentioned in community updates

We appreciate every contribution, whether it's code, documentation, bias auditing, or testing!

## Code of Conduct

### Our Standards

- **Be respectful** - Treat everyone with respect
- **Be constructive** - Provide helpful feedback
- **Be neutral** - No political favoritism
- **Be transparent** - All work is public
- **Be collaborative** - We build together

### Unacceptable Behavior

- Harassment of any kind
- Political advocacy for specific candidates
- Attempts to introduce bias
- Destructive criticism
- Private deals or closed-door decisions

### Enforcement

Violations of the code of conduct will result in:
1. First offense: Warning
2. Second offense: Temporary ban
3. Third offense: Permanent ban

Report concerns to AI Circle organizers.

## Questions?

- **General questions:** Ask in Slack
- **Technical questions:** Open a GitHub issue
- **Bias concerns:** Email [to be added] or open a confidential issue
- **Security issues:** Email [to be added] - do not open public issues

## Thank You!

Thank you for contributing to making elections more transparent and accessible. Your work helps voters make informed decisions and strengthens democracy.

Together, we're building something valuable for communities everywhere.

---

**Remember:** When in doubt about neutrality, ask first! It's better to discuss potential bias concerns before implementation than to fix them afterward.
