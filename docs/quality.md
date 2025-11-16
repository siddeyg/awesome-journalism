# Resource Quality Guidelines

## Overview

This document establishes quality standards for resources included in the **awesome-journalism** curated list. These guidelines ensure that all resources provide genuine value to journalism professionals, students, and enthusiasts.

## Quality Criteria

### 1. Relevance

**Definition:** Resource must directly relate to journalism practice, education, or professional development.

**Acceptable Categories:**
- Journalism education and training
- Investigative reporting tools and techniques
- Data journalism resources
- Fact-checking and verification tools
- Media ethics and press freedom
- Digital security for journalists
- News APIs and developer tools
- Professional journalism organizations

**Examples:**

✅ **Accepted:**
- ProPublica (investigative journalism outlet)
- Poynter Institute (journalism training)
- Committee to Protect Journalists (press freedom advocacy)

❌ **Rejected:**
- General blogging platforms
- Generic writing tools (unrelated to journalism)
- Social media platforms (unless journalism-specific)

### 2. Quality

**Requirements:**

✅ **Professional Standard:**
- Maintained by reputable organizations
- Regular updates and active maintenance
- Professional design and usability
- Accurate, well-researched content

✅ **Credibility Indicators:**
- Recognized industry authority
- Citations and references
- Transparent methodology
- Expert contributors

❌ **Red Flags:**
- Abandoned projects (no updates >2 years)
- Poor documentation
- Unsubstantiated claims
- Spam or low-quality content

### 3. Accessibility

**Requirements:**
- Publicly accessible (free or paid)
- Clear documentation or instructions
- No excessive registration barriers
- Functional links (no 404 errors)

**Access Tiers:**

**Free Resources:**
- Completely open access
- No account required (or simple signup)
- No paywalls

**Freemium Resources:**
- Core features available free
- Premium features clearly marked
- Free tier provides genuine value

**Paid Resources:**
- Clear pricing information
- Industry-standard or below pricing
- Exceptional value justifying cost
- Free trial available (preferred)

### 4. Trustworthiness

**Evaluation Criteria:**

✅ **Trust Signals:**
- HTTPS encryption
- Privacy policy
- Terms of service
- Contact information
- About/Team page
- Industry recognition or awards

✅ **Authority:**
- Domain expertise demonstrated
- Credentials of authors/creators
- Endorsements from reputable sources
- Academic or institutional backing

❌ **Warning Signs:**
- No HTTPS
- Anonymous operators
- Suspicious domain names
- Excessive advertising
- Request for unnecessary permissions

## Submission Standards

### Link Format

**Required Structure:**
```markdown
- [Resource Name](URL) - Brief description
```

**Example:**
```markdown
- [The Intercept](https://theintercept.com/) - Independent news organization focused on adversarial journalism
```

### Description Guidelines

**Requirements:**
- Length: 10-150 characters
- Tone: Neutral and informative
- Focus: Key value proposition
- Style: No marketing hype

**Good Descriptions:**

✅ "Award-winning investigative journalism focusing on public interest stories"
✅ "Digital security tools and training for journalists at risk"
✅ "Open-source platform for analyzing and publishing documents"

**Poor Descriptions:**

❌ "The best journalism site ever!"
❌ "Amazing resources for reporters"
❌ "Click here for journalism stuff"
❌ [Too long description that goes on and on explaining every detail...]

### URL Standards

**Requirements:**
- Use HTTPS (preferred)
- Link directly to primary resource
- Use clean URLs (no tracking parameters)
- Avoid URL shorteners
- Prefer official domains

**Examples:**

✅ `https://www.propublica.org/`
✅ `https://cpj.org/`

❌ `http://propublica.org/` (use HTTPS)
❌ `https://propublica.org/?utm_source=...` (remove tracking)
❌ `https://bit.ly/xyz123` (no shorteners)

## Category Assignment

### Existing Categories

1. **General Resources** - Broad journalism education and innovation
2. **Courses & Learning** - Structured educational programs
3. **Organizations & Associations** - Professional bodies and networks
4. **Investigative Journalism** - Deep-dive reporting resources
5. **Data Journalism** - Data-driven storytelling tools
6. **Digital & Online Journalism** - Digital media and verification
7. **Media Ethics & Press Freedom** - Ethical standards and freedom advocacy
8. **Fact-Checking & Verification** - Misinformation debunking
9. **Legal & Safety Resources** - Digital security and legal support
10. **News APIs & Tools** - Developer resources
11. **Open Source Projects** - Newsroom software and tools
12. **Related Awesome Lists** - Cross-references

### Category Selection

**Guidelines:**
- Choose the most specific applicable category
- Resources can only appear once (no duplicates)
- If uncertain, choose broader category
- Propose new category if none fit (must justify)

**Decision Tree:**

```
Is it an organization?
├─ Yes → Organizations & Associations
└─ No
   Is it educational?
   ├─ Yes → Courses & Learning
   └─ No
      Is it a tool/API?
      ├─ Yes → News APIs & Tools
      └─ No → [Continue evaluation]
```

## Review Process

### Self-Review Checklist

Before submitting, verify:

- [ ] Resource is directly relevant to journalism
- [ ] Link uses HTTPS (or HTTP if unavoidable)
- [ ] Link is not broken (returns 200 status)
- [ ] Description is 10-150 characters
- [ ] Description is clear and informative
- [ ] Resource is from reputable source
- [ ] No duplicate entry exists
- [ ] Proper category selected
- [ ] Markdown formatting is correct
- [ ] Alphabetical order within category (if applicable)

### Maintainer Review

**Evaluation Criteria:**

1. **Technical Check:**
   - Link validation (HTTP status)
   - HTTPS availability
   - Mobile responsiveness

2. **Content Review:**
   - Relevance to journalism
   - Quality of resource
   - Accuracy of description

3. **Community Fit:**
   - Aligns with project values
   - No commercial spam
   - Genuine educational value

### Approval Criteria

**Automatic Approval** (fast-track):
- Recognized journalism organizations
- Academic institutions
- Government transparency initiatives
- Established news outlets

**Standard Review** (2-7 days):
- New tools or services
- Individual projects
- Emerging resources

**Rejection Reasons:**
- Not journalism-related
- Low quality or spam
- Duplicate entry
- Broken link
- Inappropriate content

## Quality Maintenance

### Regular Audits

**Frequency:** Quarterly

**Audit Checklist:**
- [ ] All links return 200 status
- [ ] Resources still actively maintained
- [ ] Descriptions remain accurate
- [ ] No better alternatives exist
- [ ] Categories still appropriate

### Link Health

**Monitoring:**
- Automated weekly link checks
- Manual verification on failures
- Update or remove dead links

**Actions for Broken Links:**

1. **Temporarily Unavailable** (503, timeout)
   - Retry in 24 hours
   - If persistent >1 week, investigate

2. **Moved** (301, 302)
   - Update to new URL
   - Verify content unchanged

3. **Permanently Gone** (404, 410)
   - Search for replacement
   - If no replacement, remove

### Resource Deprecation

**Indicators:**
- No updates >2 years (for tools/projects)
- Organization dissolved
- Better alternative available
- Community consensus to remove

**Process:**
1. Mark as "possibly outdated"
2. Seek community feedback (7 days)
3. Remove if consensus reached
4. Document in changelog

## Special Cases

### Commercial Resources

**Acceptance Criteria:**
- Widely used in journalism industry
- Reasonable pricing
- No viable free alternative
- Disclosure of commercial nature (if needed)

**Examples:**
- LexisNexis (industry standard research tool)
- ProQuest (academic journalism archive)

### Regional Resources

**Inclusion:**
- International organizations welcome
- Regional resources if broadly applicable
- Non-English resources (if internationally recognized)

**Note:** Primary language is English, but international resources are valued.

### Controversial Resources

**Policy:**
- Focus on tools/resources, not ideology
- Include diverse perspectives
- Exclude extremist content
- Prioritize factual reporting standards

### Emerging Technologies

**Acceptance:**
- AI journalism tools (if proven useful)
- Blockchain verification (if adopted)
- New platforms (with caution)

**Criteria:**
- Demonstrated real-world use
- Early adoption by reputable outlets
- Clear benefit over existing solutions

## Examples

### Excellent Submissions

**Example 1:**
```markdown
- [GIJN](https://gijn.org/) - Global Investigative Journalism Network connecting reporters worldwide
```
✅ Clear, reputable organization, perfect description length

**Example 2:**
```markdown
- [DocumentCloud](https://www.documentcloud.org/) - Open-source platform for analyzing and annotating documents
```
✅ Well-known tool, accurate description, proper category

**Example 3:**
```markdown
- [First Draft](https://firstdraftnews.org/) - Essential resources for verifying eyewitness media and debunking misinformation
```
✅ Authoritative source, clear value proposition

### Poor Submissions

**Example 1:**
```markdown
- [JournalismRocks](http://example.com) - Best site ever!!!
```
❌ HTTP not HTTPS, vague name, hyperbolic description

**Example 2:**
```markdown
- [My Blog](https://myblog.wordpress.com) - I write about news sometimes
```
❌ Not professional resource, self-promotion, low quality

**Example 3:**
```markdown
- [News Aggregator](https://bit.ly/xyz) - Click here for all the news you need to stay informed about current events happening around the world
```
❌ URL shortener, description too long, vague

## Dispute Resolution

### Disagreements

**Process:**
1. Submitter makes case in PR comments
2. Maintainer explains concerns
3. Community feedback invited
4. Decision made within 14 days

**Criteria:**
- Evidence-based arguments
- Community consensus
- Alignment with guidelines

### Appeals

**Policy:**
- Appeals accepted via GitHub issue
- Must provide new information or context
- Reviewed within 30 days

## Future Guidelines

### Under Consideration

- Star/rating system for resources
- Verification badges (official, verified, etc.)
- "Last verified" dates
- Resource tiers (essential, recommended, supplementary)
- Contribution points for submitters

### Community Input

**Feedback Welcome:**
- Open GitHub issue for guideline suggestions
- Discuss in PR comments
- Email maintainer: brandon@himpfen.com

---

**Version:** 1.0
**Last Updated:** November 16, 2025
**Status:** Active
