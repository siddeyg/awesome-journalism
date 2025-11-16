# Architecture Documentation

## Overview

The **awesome-journalism** project follows a documentation-as-code architecture pattern, optimized for simplicity, maintainability, and community contribution.

## Design Philosophy

### Core Principles

1. **Simplicity First**
   - No complex build systems
   - Minimal dependencies
   - Clear file structure
   - Easy onboarding for contributors

2. **Quality Over Quantity**
   - Manual curation ensures high-quality resources
   - Peer review process maintains standards
   - Regular link validation prevents decay

3. **Community-Driven**
   - Open contribution model
   - Transparent governance
   - Clear guidelines and standards

4. **Sustainability**
   - Low maintenance overhead
   - No infrastructure costs
   - Version-controlled content

## Architecture Patterns

### Curated List Pattern

```
┌─────────────────────────────────────┐
│         README.md                   │
│  (Single Source of Truth)           │
│                                     │
│  ┌───────────────────────────┐     │
│  │  Category 1               │     │
│  │  - Resource Link 1        │     │
│  │  - Resource Link 2        │     │
│  └───────────────────────────┘     │
│                                     │
│  ┌───────────────────────────┐     │
│  │  Category 2               │     │
│  │  - Resource Link 3        │     │
│  └───────────────────────────┘     │
└─────────────────────────────────────┘
```

### Quality Assurance Flow

```
┌──────────────┐
│ Contribution │
└──────┬───────┘
       │
       v
┌──────────────┐
│ Manual Review│
└──────┬───────┘
       │
       v
┌──────────────┐
│ Link Check   │
└──────┬───────┘
       │
       v
┌──────────────┐
│ Merge to Main│
└──────────────┘
```

## File Organization

### Current Structure

```
awesome-journalism/
├── README.md              # Main content - curated resource list
├── CLAUDE.md             # Technical analysis and findings
├── CODE_OF_CONDUCT.md    # Community standards
├── CONTRIBUTING.md       # Contribution guidelines
├── check_readme_links.py # Link validation utility
├── .editorconfig         # Editor configuration
├── .gitattributes        # Git settings
└── docs/                 # Extended documentation
    ├── architecture.md   # This file
    ├── technical.md      # Technical specifications
    ├── quality.md        # Quality guidelines
    └── commands.md       # Command reference
```

### Rationale

- **Flat structure:** Easy navigation, no deep nesting
- **Markdown-first:** Human-readable, version-controlled
- **Separation of concerns:** Content (README) vs. governance (CODE_OF_CONDUCT, CONTRIBUTING)
- **Tooling:** Single utility script for maintenance

## Data Model

### Resource Entry Schema

```markdown
- [Resource Name](URL) - Brief description highlighting key value
```

**Components:**
- **Resource Name:** Clear, descriptive title
- **URL:** Direct link to resource (HTTPS preferred)
- **Description:** 1-2 sentences explaining value and use case

**Example:**
```markdown
- [ProPublica](https://www.propublica.org/) - Award-winning investigative journalism focusing on public interest stories
```

### Category Schema

```markdown
## Category Name

Brief category description (1-2 sentences)

- Resource 1
- Resource 2
- Resource 3
```

## Technology Decisions

### Why Markdown?

**Advantages:**
- Universal readability (GitHub renders natively)
- Version control friendly (line-based diffs)
- No build step required
- Portable across platforms
- Simple syntax for contributors

**Trade-offs:**
- Limited styling capabilities
- No interactive features
- Manual link management

### Why Python for Tooling?

**Advantages:**
- Widely installed (developer-friendly)
- Excellent HTTP library (requests)
- Easy to read and modify
- Standard library batteries included

**Trade-offs:**
- Runtime dependency
- Not integrated into Git hooks (yet)

### Why No Build System?

**Rationale:**
- Content is consumed directly (README)
- No compilation needed
- Reduces contributor friction
- Eliminates build failures

## Scaling Considerations

### Current Capacity

- **Resources:** 46 links (low)
- **Categories:** 12 sections (optimal)
- **File size:** 7.5 KB (negligible)

### Growth Projections

| Resources | File Size | Complexity | Strategy |
|-----------|-----------|------------|----------|
| 0-100 | <15 KB | Low | Single README |
| 100-500 | 15-75 KB | Medium | Consider category files |
| 500+ | 75+ KB | High | Multi-file structure + index |

### When to Refactor

**Indicators:**
1. README exceeds 500 lines
2. Load time becomes noticeable
3. Contributors report navigation difficulty
4. More than 20 categories needed

**Recommended Approach:**
```
awesome-journalism/
├── README.md              # Overview + index
└── resources/
    ├── investigative.md
    ├── data-journalism.md
    ├── fact-checking.md
    └── ...
```

## Integration Points

### Current

- **Git/GitHub:** Version control and collaboration
- **Badges:** External CDN for social/donation badges
- **HTTP:** Link validation via requests library

### Future Possibilities

- **GitHub Actions:** CI/CD automation
- **GitHub Pages:** Static website generation
- **RSS/Atom:** Update notifications
- **API:** Programmatic resource access
- **Search:** Algolia, Lunr.js integration

## Security Considerations

### Current Security Posture

**Low Risk Profile:**
- No executable code in production
- No user authentication
- No data storage
- No external services

**Minor Risks:**
- Malicious link submissions (mitigated by review)
- Link hijacking (external resources changing)

### Security Best Practices

1. **Link Validation:**
   - Check HTTPS availability
   - Verify certificate validity
   - Monitor for redirects

2. **Contribution Vetting:**
   - Review all PRs manually
   - Check contributor history
   - Validate resource legitimacy

3. **Content Integrity:**
   - Git commit signing (optional)
   - Branch protection rules
   - Review requirements

## Performance Characteristics

### Load Time

- **README.md:** <100ms (GitHub rendering)
- **Link checker:** ~2-5 seconds for 46 links
- **Git operations:** <1 second

### Optimization Opportunities

1. **Link Checking:**
   - Parallel requests (current: sequential)
   - Caching results (avoid redundant checks)
   - HEAD requests only (current implementation)

2. **Content Delivery:**
   - Badge CDN is already optimized
   - GitHub CDN handles markdown rendering

## Extensibility

### Plugin Architecture (Future)

```python
# Hypothetical plugin system
class ResourceValidator:
    def validate(self, url, description):
        pass

class HTTPSValidator(ResourceValidator):
    def validate(self, url, description):
        return url.startswith('https://')

class DescriptionLengthValidator(ResourceValidator):
    def validate(self, url, description):
        return 10 <= len(description) <= 200
```

### Custom Validators

- HTTPS enforcement
- Description length limits
- Domain blocklists
- Content freshness checks
- Social proof verification (follower counts, ratings)

## Migration Paths

### From Current to Multi-File

```bash
# Step 1: Create category files
mkdir -p resources
split-readme.py README.md resources/

# Step 2: Update README to index
generate-index.py resources/ > README.md

# Step 3: Update links
update-internal-links.py resources/
```

### From Markdown to Database

```sql
CREATE TABLE resources (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255),
    url TEXT,
    description TEXT,
    category VARCHAR(100),
    added_date TIMESTAMP,
    verified_date TIMESTAMP
);
```

**Trade-off:** Loses simplicity, gains query power

## Maintenance Architecture

### Automated Tasks (Proposed)

```yaml
# .github/workflows/link-check.yml
name: Link Validation
on:
  schedule:
    - cron: '0 0 * * 0'  # Weekly
  pull_request:

jobs:
  check-links:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: python check_readme_links.py README.md
```

### Manual Tasks

- **Weekly:** Review new PR submissions
- **Monthly:** Curate new resources
- **Quarterly:** Full link validation sweep
- **Annually:** Category reorganization

## Design Decisions Log

| Date | Decision | Rationale |
|------|----------|-----------|
| Initial | Markdown-only | Simplicity, GitHub native |
| Initial | Python for tooling | Widely available, easy to use |
| Initial | Flat structure | <100 resources expected |
| Initial | CC BY-SA 4.0 | Content sharing encouraged |

## Future Architecture Vision

### Phase 1: Automation (0-3 months)
- GitHub Actions integration
- Automated link checking
- PR validation

### Phase 2: Enhancement (3-6 months)
- Website generation
- Search functionality
- Resource metadata

### Phase 3: Platform (6-12 months)
- API development
- Community features
- Mobile optimization

---

**Last Updated:** November 16, 2025
**Document Owner:** Technical Documentation Team
