# Election Information Bot - Project Overview

## The Problem

With municipal elections in **Whitchurch-Stouffville, Ontario**, voters struggle to find reliable, unbiased information about candidates to make informed decisions. Currently, information is scattered across various sources, making it difficult for citizens to:
- Find basic candidate information
- Understand candidate positions on issues they care about
- Access official election information
- Understand how municipal government works

Existing AI tools (like ChatGPT or Gemini) lack comprehensive local municipal data and cannot reliably cite their sources. Additionally, incumbents have years of public record (council meeting minutes, voting history, public statements) while new candidates often have very little publicly available information - creating an inherent information imbalance that generic tools do not address.

## The Solution

**A Municipal Election Information Hub** - An AI-powered Q&A chatbot that allows voters to ask natural language questions about candidates and municipal elections, receiving factual answers with cited sources.

The system pre-indexes publicly available data using embeddings and a RAG (Retrieval Augmented Generation) architecture - similar to our existing bylaws bot. Users interact through a conversational interface where they can ask questions and receive answers grounded in verified, sourced data.

**Scope:** The initial focus is on the Town of Whitchurch-Stouffville, Ontario, covering **mayor and ward councillor races** (approximately 6 wards, ~24 candidates total). School board trustees may be added later if capacity allows.

### Core Principle: Neutrality With Transparency

The greatest risk is accidentally favoring any candidate. Even the **perception** of bias would undermine the entire project. We balance usefulness with neutrality through the following rules:

#### Hard NOs (Never Allowed)
- **NO candidate matching or "who should I vote for" features** - The system must never recommend candidates
- **NO scoring, rating, or ranking systems** - No numerical or qualitative ratings of candidates
- **NO "other voters like you support..." features** - No personalized political recommendations
- **NO social media sentiment analysis** - No analysis of public reactions, opinions, or sentiment about candidates

#### Allowed With Conditions
- **AI summaries of candidate positions** - YES, based on publicly available information (council meeting minutes, public statements, published platforms). Every claim must cite its source.
- **User-initiated comparisons** - YES, when a user asks to compare candidates on a specific topic, the system provides factual, cited information about each candidate's stated position. No pre-built comparison charts.
- **Analysis of candidate backgrounds/experience** - YES, based on publicly available information with citations. The system should provide factual background when asked.
- **"Key issues" from user queries** - The AI does not determine or promote "key issues" on its own. But when users ask about specific issues, the system responds with factual, cited information. Community FAQ data (aggregate topic popularity) can surface what other residents are asking about.
- **News and media sources** - YES, as data sources, with transparent citation. The system collects from as many sources as possible and always attributes where information came from.

Note: Candidates' own social media posts (what candidates themselves have written or said) ARE a valid data source for factual information. What is NOT allowed is analyzing public reactions/sentiment about candidates on social media.

#### Mandatory Requirements
- **Source Citation** - Every factual claim in a response must cite its source inline. When the AI makes a claim about a candidate, it must include a reference to where that information was retrieved from. Users must be able to verify claims independently.
- **Information Imbalance Disclosure** - When the system has significantly more data about one candidate (e.g., an incumbent with years of council minutes) than another (e.g., a new challenger), the system must proactively disclose this imbalance to the user. This was identified as a key differentiator - generic AI tools don't tell you when their knowledge is uneven.

### What We WILL Provide

#### 1. AI Q&A Chatbot (The Core)
Users interact through natural language questions and receive factual, cited answers. Capabilities include:
- Ask about any candidate running in Whitchurch-Stouffville - get factual information with sources
- Ask about candidates' publicly stated positions on topics
- Ask to compare candidates on specific issues - get side-by-side factual information
- Ask about candidate backgrounds and experience (based on public record)
- When listing candidates, they are always presented in alphabetical order by last name
- Every response cites its sources so users can verify independently

The underlying directory information (name, ward, photo, website, social media links, contact info, official town-hosted candidate page links) is still collected and available through the chatbot.

#### 2. Election Information
The chatbot can answer questions about:
- Official town election page and resources
- Dates/locations of all-candidates meetings
- How to register to vote
- Voting locations and times
- Town council meeting archives
- Official town budget documents
- Contact info for town clerk

#### 3. "How Municipal Government Works" Explainer
The chatbot can answer plain-language questions such as:
- What does a town councillor actually do?
- What decisions happen at municipal vs. regional vs. provincial level?
- How is the budget set?
- How can residents participate between elections?

#### 4. Community FAQ (Popular Topics)
- Track what topics people commonly ask about (aggregate data only - general topics like "public transportation" or "property taxes", not exact user questions)
- No individual user tracking
- Surface popular areas of interest so voters know what other residents are curious about
- The chatbot answers these popular questions using its indexed data and cited sources

### Key Principles

#### 1. Humans in the Loop for Validation
- Verify data sources and accuracy
- Ensure all candidates get equal treatment in responses
- Check for any potential bias before anything goes live

#### 2. Equal Treatment
- All candidates receive equal treatment in responses - no candidate described more favorably in tone or detail
- When listing candidates, always use alphabetical order by last name
- Same opportunities for all candidates to provide information

#### 3. Source Transparency
- Every factual claim cites its source
- Users can verify any claim by following the citation
- The system is transparent about where its data comes from

#### 4. Information Imbalance Awareness
- The system proactively discloses when it has significantly more or less information about particular candidates
- Never fills gaps with speculation - if information is unavailable, say so explicitly
- Encourages candidates with less available information to provide more

#### 5. Gap Identification
- If a candidate hasn't provided information, note it neutrally
- Don't editorialize missing information

#### 6. Methodology Documentation
- Keep record of every decision about how to present information
- Be transparent about what we include and why

#### 7. Bias Checking
- Review everything and ask "could this be seen as favoring anyone?"

## Success Criteria

- Users can ask natural language questions about candidates and receive factual, cited answers
- Users can ask about election logistics (when, where, how to vote) and get accurate answers
- All candidates receive equal treatment in responses (no candidate described more favorably)
- Every factual claim cites its source
- The system discloses information imbalances between candidates
- No candidate or community member can reasonably claim bias
- Information is verifiable through cited sources

## Out of Scope (For Now)

- **School board trustees** - may be added later if capacity allows
- **Regional or provincial elections** - this tool is for Whitchurch-Stouffville municipal elections only
- **Real-time data** - the system uses pre-indexed, periodically updated data, not live searches
- Endorsements
- Campaign finance information (unless required by law to be public and displayed identically for all)
- Predictions or polling data
- Real-time social media monitoring
- Social media sentiment analysis
