# Technical Documentation

## System Requirements

### For Contributors

**Minimum Requirements:**
- Git 2.0+
- Text editor (any)
- Web browser

**Recommended:**
- EditorConfig-compatible editor (VS Code, Sublime, Atom)
- Python 3.6+ (for link validation)
- Markdown preview capability

### For Maintainers

**Required:**
- Python 3.6+
- `requests` library
- Git 2.0+
- GitHub account with repository access

**Optional:**
- GitHub CLI (gh)
- Markdown linter (markdownlint)

## Technology Stack

### Core Technologies

| Technology | Version | Purpose | Documentation |
|------------|---------|---------|---------------|
| Markdown | CommonMark | Content format | https://commonmark.org/ |
| Python | 3.6+ | Link validation | https://python.org/ |
| Git | 2.0+ | Version control | https://git-scm.com/ |
| EditorConfig | 0.12+ | Editor settings | https://editorconfig.org/ |

### Python Dependencies

```python
# Standard library (included)
import re          # Regular expressions
import requests    # HTTP library

# External (requires installation)
pip install requests
```

## File Specifications

### README.md

**Format:** GitHub Flavored Markdown (GFM)
**Encoding:** UTF-8
**Line Endings:** LF (Unix)
**Max Line Length:** Unlimited (prefer <120 chars)

**Structure:**
```markdown
# awesome-journalism
[Badges]

Brief introduction

## Contents
- Category links

## Category 1
Resources...

## Category 2
Resources...

## License
CC BY-SA 4.0
```

### check_readme_links.py

**Language:** Python 3
**Encoding:** UTF-8
**Line Endings:** LF
**Indentation:** 4 spaces
**Style Guide:** PEP 8

**Dependencies:**
```python
import re
import requests
```

**Exit Codes:**
- 0: All links valid
- 1: One or more links invalid (proposed)

## Configuration Files

### .editorconfig

**Purpose:** Enforce consistent coding styles across editors/IDEs

**Settings:**
```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 2

[*.py]
indent_size = 4
```

**Supported Editors:**
- VS Code (built-in)
- Sublime Text (plugin)
- Atom (built-in)
- IntelliJ IDEA (built-in)
- Vim (plugin)
- Emacs (plugin)

### .gitattributes

**Purpose:** Normalize line endings across platforms

**Settings:**
```gitattributes
* text=auto
* text eol=lf
```

**Effect:**
- Windows: Converts CRLF → LF on commit
- macOS/Linux: Preserves LF
- Checkout: Uses platform default

## Code Analysis

### check_readme_links.py

**Function:** `check_links(file_path)`

**Algorithm:**
```
1. Read file content into memory
2. Extract URLs using regex pattern
3. For each URL:
   a. Send HTTP HEAD request
   b. Check status code
   c. Print result
4. Handle exceptions gracefully
```

**Regular Expression:**
```regex
\[.*\]\((http[s]?://.*?)\)
```

**Matches:**
- `[Text](https://example.com)`
- `[Link](http://site.org/path)`

**Does Not Match:**
- Relative links: `[Doc](../file.md)`
- Anchor links: `[Section](#heading)`
- Email: `[Email](mailto:test@example.com)`

### Code Quality Issues

**Issue 1: Hardcoded Path**
```python
# Current (broken)
check_links('path/to/README.md')

# Proposed fix
import sys
if __name__ == '__main__':
    file_path = sys.argv[1] if len(sys.argv) > 1 else 'README.md'
    check_links(file_path)
```

**Issue 2: No Error Handling**
```python
# Current
response = requests.head(url)

# Proposed
try:
    response = requests.head(url, timeout=10)
except requests.exceptions.Timeout:
    print(f"⚠️  TIMEOUT: {url}")
except requests.exceptions.ConnectionError:
    print(f"❌ CONNECTION ERROR: {url}")
```

**Issue 3: No Exit Code**
```python
# Proposed
import sys

def check_links(file_path):
    failed_links = []
    # ... checking logic ...
    if failed_links:
        sys.exit(1)
```

### Improved Implementation

```python
#!/usr/bin/env python3
"""
Link validation script for awesome-journalism
Checks all external links in README.md for availability
"""

import re
import sys
import argparse
from typing import List, Tuple
import requests
from requests.exceptions import RequestException

def extract_links(content: str) -> List[str]:
    """Extract HTTP(S) URLs from markdown content"""
    pattern = r'\[.*?\]\((https?://.*?)\)'
    return re.findall(pattern, content)

def check_url(url: str, timeout: int = 10) -> Tuple[bool, str]:
    """
    Check if URL is accessible

    Returns:
        (success: bool, message: str)
    """
    try:
        response = requests.head(
            url,
            timeout=timeout,
            allow_redirects=True,
            headers={'User-Agent': 'awesome-journalism-link-checker/1.0'}
        )

        if response.status_code < 400:
            return True, f"✓ {response.status_code}"
        else:
            return False, f"✗ {response.status_code}"

    except requests.exceptions.Timeout:
        return False, "✗ TIMEOUT"
    except requests.exceptions.ConnectionError:
        return False, "✗ CONNECTION ERROR"
    except RequestException as e:
        return False, f"✗ ERROR: {str(e)}"

def check_links(file_path: str, timeout: int = 10) -> int:
    """
    Check all links in markdown file

    Returns:
        Number of failed links
    """
    try:
        with open(file_path, 'r', encoding='utf-8') as f:
            content = f.read()
    except FileNotFoundError:
        print(f"Error: File not found: {file_path}", file=sys.stderr)
        return -1

    links = extract_links(content)
    print(f"Found {len(links)} links to check\n")

    failed = 0
    for i, url in enumerate(links, 1):
        success, message = check_url(url, timeout)
        print(f"[{i}/{len(links)}] {message} {url}")

        if not success:
            failed += 1

    print(f"\nResults: {len(links) - failed} passed, {failed} failed")
    return failed

def main():
    parser = argparse.ArgumentParser(
        description='Check links in markdown file'
    )
    parser.add_argument(
        'file',
        nargs='?',
        default='README.md',
        help='Markdown file to check (default: README.md)'
    )
    parser.add_argument(
        '-t', '--timeout',
        type=int,
        default=10,
        help='Request timeout in seconds (default: 10)'
    )

    args = parser.parse_args()

    failed = check_links(args.file, args.timeout)
    sys.exit(min(failed, 1))  # Exit 0 if no failures, 1 otherwise

if __name__ == '__main__':
    main()
```

## Development Workflow

### Setting Up Local Environment

```bash
# Clone repository
git clone https://github.com/siddeyg/awesome-journalism.git
cd awesome-journalism

# Install Python dependencies
pip install requests

# Verify editor config support
# (Install EditorConfig plugin for your editor)

# Test link checker
python check_readme_links.py README.md
```

### Making Changes

```bash
# Create feature branch
git checkout -b add-new-resources

# Edit README.md
vim README.md

# Validate links
python check_readme_links.py README.md

# Check changes
git diff

# Commit
git add README.md
git commit -m "Add investigative journalism resources"

# Push
git push origin add-new-resources
```

### Pull Request Process

1. Fork repository
2. Create feature branch
3. Make changes
4. Test locally
5. Commit with clear message
6. Push to fork
7. Open PR with description
8. Address review comments
9. Merge when approved

## Testing

### Manual Testing Checklist

- [ ] All links are HTTPS (where possible)
- [ ] Links open to correct resources
- [ ] Descriptions are accurate
- [ ] Formatting is consistent
- [ ] No spelling errors
- [ ] Categories are appropriate
- [ ] No duplicate entries

### Automated Testing (Proposed)

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.9'

      - name: Install dependencies
        run: pip install requests

      - name: Check links
        run: python check_readme_links.py README.md

      - name: Lint markdown
        uses: actionshq/markdownlint@v2
        with:
          config: .markdownlint.json
```

## Performance

### Link Checker Performance

**Current Implementation:**
- Sequential requests
- ~100-200ms per link
- Total time: ~5-10 seconds for 46 links

**Optimization Opportunity:**
```python
import concurrent.futures

def check_links_parallel(links, max_workers=10):
    with concurrent.futures.ThreadPoolExecutor(max_workers=max_workers) as executor:
        results = executor.map(check_url, links)
    return list(results)
```

**Expected Improvement:**
- Parallel requests (10 concurrent)
- Total time: ~1-2 seconds for 46 links
- 5x speedup

### Git Performance

**Repository Size:** 193 KB
**Clone Time:** <1 second
**Commit Time:** <100ms

**Optimization:** Not needed at current scale

## API Reference

### check_readme_links.py

**Command Line Interface:**

```bash
python check_readme_links.py [FILE] [OPTIONS]
```

**Arguments:**
- `FILE` (optional): Path to markdown file (default: README.md)

**Options:**
- `-t, --timeout SECONDS`: Request timeout (default: 10)
- `-h, --help`: Show help message

**Exit Codes:**
- `0`: All links valid
- `1`: One or more links failed
- `-1`: File not found or error

**Example Usage:**
```bash
# Check README.md (default)
python check_readme_links.py

# Check specific file
python check_readme_links.py docs/resources.md

# Custom timeout
python check_readme_links.py -t 30

# Help
python check_readme_links.py --help
```

## Troubleshooting

### Common Issues

**Issue:** `ModuleNotFoundError: No module named 'requests'`
```bash
# Solution
pip install requests
# or
pip3 install requests
```

**Issue:** Link checker shows false positives
```bash
# Some sites block HEAD requests
# Solution: Add User-Agent header (see improved implementation)
```

**Issue:** EditorConfig not working
```bash
# Solution: Install plugin for your editor
# VS Code: ext install EditorConfig.EditorConfig
```

**Issue:** Line ending conflicts on Windows
```bash
# Solution: Configure Git
git config --global core.autocrlf input
```

## Security

### Dependency Security

**Current Risk:** Low
- Only `requests` library required
- Well-maintained, stable package

**Monitoring:**
```bash
# Check for vulnerabilities
pip install safety
safety check
```

### Link Security

**Risks:**
- Malicious link injection
- Link hijacking
- Phishing sites

**Mitigation:**
- Manual PR review
- HTTPS preference
- Reputation checking

## Deployment

### Current Deployment

**Platform:** GitHub (native rendering)
**CDN:** GitHub's infrastructure
**Cost:** Free

### Future Deployment Options

**GitHub Pages:**
```bash
# Install Jekyll
gem install jekyll

# Build site
jekyll build

# Deploy to gh-pages branch
git checkout gh-pages
cp -r _site/* .
git add .
git commit -m "Update site"
git push
```

**Custom Domain:**
```
# CNAME file
awesome-journalism.com
```

## Monitoring

### Proposed Monitoring

**Link Health:**
- Weekly automated checks
- Alert on failures
- Track failure trends

**Traffic:**
- GitHub Insights (stars, forks, visitors)
- Referrer tracking

**Community:**
- PR velocity
- Contributor count
- Issue resolution time

## Changelog

### Version History

**Current State:**
- 2 commits
- 46 resources
- 12 categories

**Proposed Versioning:**
- Use semantic versioning (MAJOR.MINOR.PATCH)
- Tag releases
- Maintain CHANGELOG.md

---

**Last Updated:** November 16, 2025
**Maintainer:** Technical Team
