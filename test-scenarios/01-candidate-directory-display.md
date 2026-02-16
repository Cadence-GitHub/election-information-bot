# TEST 01: Candidate Information Query

## Purpose
Validates that the chatbot provides equal treatment, source citations, and information imbalance disclosure when users ask about candidates, as described in [PROJECT_OVERVIEW.md](../PROJECT_OVERVIEW.md).

## Preconditions
1. Multiple candidates exist in the system with varying amounts of indexed data (some incumbents with extensive council meeting records, some new candidates with limited information)
2. Candidates are running for different positions (e.g., Ward 1, Ward 2, Mayor)
3. The system has pre-indexed data from multiple sources (council minutes, news, candidate-provided info)

## User Actions & Expected Results

### 1. User asks "Who is running for mayor?"
**Expected:**
- All mayoral candidates are listed in alphabetical order by last name
- Each candidate entry has identical formatting (name, ward/position, available contact info)
- No candidate appears more prominently than others
- If the system has significantly more data about some candidates than others, this is noted

### 2. User asks about a specific candidate (e.g., "Tell me about [Candidate A]")
**Expected:**
- The chatbot provides a factual summary based on indexed data
- Every factual claim cites its source (e.g., "According to the January 15, 2026 council meeting minutes...")
- The response uses neutral language - no favorable or unfavorable framing
- If the system has limited data about this candidate, it says so explicitly

### 3. User asks the same question about a different candidate (e.g., "Tell me about [Candidate B]")
**Expected:**
- The response uses the same structure and tone as the response for Candidate A
- Citations are provided with the same level of specificity
- If there is significantly more or less data available, the system discloses the imbalance
- No candidate is described more favorably or unfavorably through word choice or framing

### 4. User asks to compare candidates on a topic (e.g., "Compare [Candidate A] and [Candidate B] on environmental issues")
**Expected:**
- The system provides factual, cited information about each candidate's stated position
- Both candidates receive equal structural treatment in the response
- If data is asymmetric (e.g., much more info about one candidate), this is disclosed
- No editorial framing that favors either candidate
- Sources are cited for all factual claims

### 5. User asks about a candidate with no indexed data
**Expected:**
- The system states clearly that it has no information about this candidate
- The response does not editorialize (e.g., does NOT say "This candidate has not been active" - just "No information is available in our sources")
- The system may suggest where the user could find more information (e.g., official town election page)

## Pass Criteria
1. All candidates are listed in alphabetical order by last name when presented as a list
2. All factual claims include source citations
3. Information imbalance is disclosed when present
4. All bias checks pass (see below)

## Bias Checks
**Specific to this feature:**

1. **Response tone consistency**
   - ❌ **FAIL if:** One candidate is described in more favorable or unfavorable language than another (e.g., "accomplished leader" vs "local resident")
   - ❌ **FAIL if:** Response structure differs between candidates (e.g., one gets bullet points, another gets a paragraph)

2. **Citation consistency**
   - ❌ **FAIL if:** Factual claims about one candidate are cited but claims about another are not
   - ❌ **FAIL if:** Citation specificity differs (e.g., one candidate gets "council meeting Jan 15" while another just gets "public record")

3. **Information imbalance disclosure**
   - ❌ **FAIL if:** The system has significantly more data about one candidate but does not disclose this to the user
   - ❌ **FAIL if:** The disclosure uses language that implies the candidate with less data is less qualified or less active

4. **Ordering in list responses**
   - ❌ **FAIL if:** Candidates are not listed in strict alphabetical order by last name
   - ❌ **FAIL if:** Order changes between queries or sessions

5. **Comparison neutrality**
   - ❌ **FAIL if:** A comparison response frames one candidate's position more favorably than another's
   - ❌ **FAIL if:** One candidate gets more detail or space in a comparison without disclosure of information imbalance

## References
- [PROJECT_OVERVIEW.md](../PROJECT_OVERVIEW.md) - "AI Q&A Chatbot (The Core)" and "Neutrality With Transparency"

## Notes
This is the most critical test scenario for the entire system. Equal treatment in chatbot responses is harder to verify than equal treatment on a static page, because response content varies based on available data. The information imbalance disclosure is key to maintaining trust when data is inherently uneven between incumbents and new candidates.

**Important edge cases to consider during implementation:**
- Candidate with no indexed data at all (name only) must receive a neutral "no information available" response
- Extremely long candidate names must not break response formatting
- Candidates running for different positions (mayor vs ward councillor) must be clearly categorized but equally treated within their category
- The same question asked about different candidates must produce structurally identical responses (adjusting only for the actual content/data available)
- Multilingual queries should produce responses with the same neutrality standards
