# Implementation Approach

## Core Development Principles

### 1. AI-First Development
**All code will be written by AI agents.** No manual coding allowed.

**Rationale:** This project serves as an experiment in fully AI-driven development, allowing us to understand how AI agents organize code, make architectural decisions, and handle complex requirements.

### 2. AI-Only Code Reviews
**All code reviews will be performed by AI agents.** No human reviews required for merge approval.

**Important Implications:**
- AI agents must create robust, comprehensive test suites
- AI agents cannot rely on human reviewers to catch issues
- Tests must run automatically before any commit or merge to main
- AI agents are responsible for code quality, security, and correctness

**Human Role:** Humans may perform random ad-hoc reviews for learning purposes. If major issues are discovered, we note them and ask AI agents to fix them, but the fix still goes through AI-only review process.

### 3. Test-Driven Approach

#### Automated Tests
AI agents must create and maintain:
- Unit tests for all components
- Integration tests for system interactions
- End-to-end tests for critical user flows
- Security tests (especially important given the sensitive nature of election information)
- Bias detection tests (ensure equal treatment of all candidates)
- Source citation tests (verify every factual claim includes a citation)

All tests must pass before code can be merged to main.

#### Test Scenarios (Pre-Code Testing)
Before writing any code, we'll create test scenarios as Markdown files that document:
- Specific user actions
- Expected results
- Edge cases
- Potential bias scenarios

These scenarios will be tested against our design documentation first, ensuring the design is solid before implementation begins.

**Example Test Scenario:**
```markdown
## Scenario: User Asks About a Candidate's Position

### User Action
User asks the chatbot: "What is [Candidate X]'s position on public transportation?"

### Expected Result
- The chatbot provides a factual summary based on indexed data
- Every claim cites its source (e.g., council meeting minutes, public statement, campaign platform)
- The response uses neutral language - no favorable or unfavorable framing
- If the system has limited data about this candidate, it discloses the information imbalance
- If no information is available, the system says so explicitly without editorializing

### Bias Checks
- Verify the same question about a different candidate produces a response with identical structure and tone
- Verify citations are included for all factual claims
- Verify information imbalance is disclosed when applicable
- Verify no candidate is described more favorably or unfavorably
```

## Technical Architecture

### RAG (Retrieval Augmented Generation) Approach
The system follows the same proven architecture as our bylaws bot:

1. **Data Collection** - Gather publicly available information from identified sources
2. **Processing** - Clean, structure, and create metadata for each source document
3. **Embedding Generation** - Generate vector embeddings for all processed content
4. **Storage** - Store embeddings and metadata in a vector database
5. **Query Pipeline** - When a user asks a question:
   - Convert the question to an embedding
   - Search the vector database for the most relevant source documents
   - Pass the relevant documents to the LLM along with the user's question
   - Generate a response that cites the specific sources used
6. **Source Citation** - Every response includes inline citations linking back to original sources

### Data Sources
The following data sources have been identified for collection:

| Source | Description | Status |
|--------|-------------|--------|
| Town council meeting minutes (PDFs) | Historical records from the town website | Available |
| Town council meeting minutes (new platform) | 2025+ meetings on a newer hosting platform | Available |
| Council meeting video recordings | Audio extracted and transcribed | Available (requires transcription) |
| Official town website | Municipal information and documents | Available |
| Randy Barba's Stouffville Bullet Point News | Local journalism covering municipal affairs | Pending permission |
| Candidate-provided information | Direct submissions from candidates | Pending outreach |
| Candidates' own social media posts | Public posts by candidates themselves | Available (collection needed) |
| Susan Tucker / election registration info | Official candidate registration data | Pending outreach |

## Technical Decisions (To Be Determined)

The following technical decisions will be made once the data collection phase validates our approach:

### Programming Language & Framework
**Status:** TBD
**Considerations:**
- Web accessibility requirements
- Conversational interface support (text input, potentially voice)
- Performance for RAG query pipeline
- Security best practices
- AI agent familiarity/capability

### Database
**Status:** TBD - vector database required
**Considerations:**
- Vector database for embeddings storage and similarity search
- Metadata storage for source documents and citations
- Audit trail of changes
- Backup and recovery
- Data validation

### LLM Selection
**Status:** TBD
**Considerations:**
- Quality of generated responses
- Ability to follow citation instructions
- Cost per query
- Response latency
- Ability to handle multilingual queries (observed value in bylaws bot)

### Embedding Model
**Status:** TBD
**Considerations:**
- Quality of embeddings for municipal/political content
- Compatibility with chosen vector database
- Cost and performance

### Deployment Platform
**Status:** TBD
**Considerations:**
- Reliability (critical for election season)
- Security
- Cost
- Geographic location (local hosting?)

### Authentication & Access Control
**Status:** TBD
**Considerations:**
- Who can update source data?
- Audit trail of all data changes
- Protection against data tampering

### Content Management / Data Ingestion Pipeline
**Status:** TBD
**Considerations:**
- How are new source documents added to the system?
- How are embeddings regenerated when data changes?
- How do humans verify data accuracy before indexing?
- Version control for all data changes
- Periodic refresh schedule for data sources

## Development Workflow

### Phase 1: Design Validation (Current Phase - Nearing Completion)
1. Create comprehensive design documentation
2. Write test scenarios in Markdown
3. Test scenarios against design documentation
4. Iterate on design until all scenarios pass
5. Get stakeholder approval on design

### Phase 2: Data Collection & Preparation (Next Phase)
1. Create a Slack channel for the project for source URL sharing
2. Outreach to Randy Barba for permission to use Stouffville Bullet Point News content
3. Outreach to Susan Tucker for candidate registration information
4. Candidate outreach - draft email explaining the project, prepare video/presentation concept
5. Collect town council meeting minutes (PDFs from town website + newer meeting platform)
6. Extract and transcribe audio from council meeting video recordings
7. Collect publicly available candidate information
8. Define data storage schemas and metadata structure
9. Establish data quality and verification processes
10. Begin building the source document collection

### Phase 3: Technical Architecture
1. AI agents propose technical stack based on requirements (RAG pipeline, vector database, LLM, embedding model)
2. Document architectural decisions
3. Design data ingestion pipeline
4. Design embedding generation workflow
5. Design query pipeline with source citation mechanism
6. Design information imbalance detection
7. Plan deployment strategy

### Phase 4: Implementation
1. AI agents implement features following TDD approach
2. Build data ingestion pipeline
3. Build embedding generation system
4. Build RAG query pipeline with source citation
5. Build conversational interface
6. Build information imbalance disclosure
7. Build community FAQ tracking
8. All code includes comprehensive tests
9. Automated testing on every commit
10. AI agents review and merge code
11. Continuous deployment to staging environment

### Phase 5: Validation
1. Run all automated tests
2. Execute manual test scenarios
3. Bias audit by humans
4. Security audit
5. Accessibility testing
6. Verify source citations are accurate and links work
7. Test information imbalance disclosure accuracy

### Phase 6: Launch
1. Deploy to production
2. Monitor for issues
3. AI agents handle bug fixes
4. Regular bias audits
5. Periodic data refresh from sources

## Quality Assurance

### Automated Checks (AI-Enforced)
- Code quality standards
- Test coverage thresholds
- Security vulnerability scanning
- Performance benchmarks
- Accessibility compliance
- Source citation verification

### Bias Prevention Checks (AI + Human)
- Equal treatment verification across all candidate responses
- Neutral language validation
- Information imbalance disclosure verification
- Source diversity checks (not over-relying on a single source)

### Documentation Requirements
Every feature must include:
- Technical documentation
- Test coverage report
- Bias impact assessment
- Security considerations

## Risk Management

### Technical Risks
- AI-generated code quality → Mitigated by comprehensive testing
- Security vulnerabilities → Mitigated by automated security scanning
- Performance issues → Mitigated by performance testing
- RAG response quality → Mitigated by source citation verification and human review

### Bias Risks
- Unintentional favoritism → Mitigated by equal treatment checks and bias audits
- Perception of bias → Mitigated by transparent methodology and source citations
- Information imbalance → Mitigated by proactive disclosure to users
- Source bias → Mitigated by collecting from multiple sources and transparent attribution

### Operational Risks
- System downtime during election → Mitigated by redundancy and monitoring
- Data tampering → Mitigated by audit trails and access controls
- Misinformation → Mitigated by source citation and verification processes
- Stale data → Mitigated by periodic refresh schedule

## Success Metrics

### Technical Metrics
- Test coverage > 90%
- All accessibility standards met
- Zero critical security vulnerabilities
- Query response time < 5 seconds

### Bias Metrics
- All candidates receive factually accurate, cited responses
- Information imbalance is disclosed when present
- No candidate's information is presented more favorably in tone or detail
- All source citations verified and working
- Zero complaints about unfair treatment

### User Metrics
- Users receive relevant, cited answers to questions about candidates
- 100% of users can access all features (accessibility)
- System uptime > 99.9% during election period
