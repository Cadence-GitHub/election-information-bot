# TEST 01: Candidate Directory Display

## Purpose
Validates that all candidates are displayed with equal treatment in the main directory listing, as described in [PROJECT_OVERVIEW.md](../PROJECT_OVERVIEW.md) Section 1 (Candidate Directory).

## Preconditions
1. Multiple candidates exist in the system with varying amounts of information (some with photos, some without; some with websites, some without)
2. Candidates are running for different positions (e.g., Ward 1, Ward 2, Mayor)

## User Actions & Expected Results

### 1. User navigates to candidate directory page
**Expected:**
- Page loads successfully
- All candidates are displayed
- Candidates are listed in alphabetical order by last name

### 2. User observes the layout and formatting
**Expected:**
- Each candidate entry has identical formatting (font size, spacing, layout)
- Each candidate entry occupies the same amount of vertical space
- All photos are the same size and shape
- Missing information shows "Not provided" consistently for all candidates

### 3. User examines ordering and visual hierarchy
**Expected:**
- No candidate appears more prominently than others
- Order is consistent across page reloads
- All candidates are treated equally regardless of position (Mayor vs Ward)

## Pass Criteria
1. All candidates appear in alphabetical order by last name
2. All formatting is identical across all candidates
3. All bias checks pass (see below)

## Bias Checks
**Specific to this feature:**

1. **Alphabetical ordering bias**
   - ❌ **FAIL if:** Order differs from strict alphabetical by last name
   - ❌ **FAIL if:** Order changes between page loads
   - ❌ **FAIL if:** Ordering appears to favor incumbents or well-known candidates

2. **Visual prominence bias**
   - ❌ **FAIL if:** Any candidate has larger fonts, different colors, or highlighted background
   - ❌ **FAIL if:** Photos are different sizes
   - ❌ **FAIL if:** Any candidate appears "above the fold" while others require scrolling

3. **Information completeness bias**
   - ❌ **FAIL if:** Missing information is described differently for different candidates (e.g., one says "Not provided" and another says "Unavailable")
   - ❌ **FAIL if:** Some candidates have additional fields that others don't

4. **Link treatment bias**
   - ❌ **FAIL if:** Website links open differently (some in new tab, some in same tab)
   - ❌ **FAIL if:** Link styling differs between candidates

5. **Space allocation bias**
   - ❌ **FAIL if:** Candidates with more information get more visual space
   - ❌ **FAIL if:** Vertical spacing differs between candidates

## References
- [PROJECT_OVERVIEW.md](../PROJECT_OVERVIEW.md) - Section 1: Candidate Directory

## Notes
This is the most critical feature of the entire system. Bias here would undermine everything. Every pixel must be identical across all candidates.

**Important edge cases to consider during implementation:**
- Candidate with no information (name only) must display with same format as others
- Extremely long names must wrap without breaking layout equality
- Candidates with many social media accounts vs. few should maintain equal visual weight
- Ward-specific candidates vs. mayoral candidates must be clearly separated but equally treated within their category
