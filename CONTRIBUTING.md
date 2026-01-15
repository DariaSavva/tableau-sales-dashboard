# Contributing to Sales & Manager Performance Dashboard

Thank you for your interest in contributing! This document provides guidelines for contributing to this project.

## Table of Contents
1. [Code of Conduct](#code-of-conduct)
2. [How Can I Contribute?](#how-can-i-contribute)
3. [Development Setup](#development-setup)
4. [Submission Guidelines](#submission-guidelines)
5. [Style Guidelines](#style-guidelines)
6. [Documentation Standards](#documentation-standards)

---

## Code of Conduct

### Our Pledge
We are committed to providing a welcoming and inclusive experience for everyone. We expect all contributors to:
- Be respectful and considerate
- Accept constructive criticism gracefully
- Focus on what is best for the community
- Show empathy towards others

### Unacceptable Behavior
- Harassment, trolling, or discriminatory comments
- Publishing others' private information
- Unprofessional conduct

---

## How Can I Contribute?

### Reporting Bugs

**Before Submitting**:
1. Check existing [issues](https://github.com/yourusername/tableau-sales-dashboard/issues)
2. Verify you're using the latest version
3. Test with sample data to reproduce

**Submitting a Bug Report**:
1. Use the bug report template
2. Include clear title and description
3. Provide steps to reproduce
4. Include Tableau version
5. Add screenshots if relevant

**Bug Report Template**:
```markdown
**Description**
A clear description of the bug

**To Reproduce**
Steps to reproduce the behavior:
1. Open dashboard
2. Select manager '...'
3. Click on '....'
4. See error

**Expected Behavior**
What you expected to happen

**Screenshots**
If applicable, add screenshots

**Environment**
- Tableau Version: [e.g., 2025.1]
- Operating System: [e.g., Windows 11, macOS 14]
- Browser (if using Server): [e.g., Chrome 120]

**Additional Context**
Any other relevant information
```

---

### Suggesting Enhancements

**Before Suggesting**:
1. Review roadmap in CHANGELOG.md
2. Check if suggestion already exists
3. Consider if it fits project scope

**Enhancement Template**:
```markdown
**Is your feature request related to a problem?**
A clear description of the problem

**Describe the solution you'd like**
Clear description of what you want to happen

**Describe alternatives you've considered**
Alternative solutions or features

**Additional context**
Mock-ups, examples, or references
```

---

### Contributing Code

#### Types of Contributions Welcome

1. **Dashboard Improvements**
   - New visualizations
   - Enhanced interactivity
   - Performance optimizations
   - Mobile-responsive layouts

2. **Data Processing**
   - Data validation scripts
   - ETL improvements
   - Data quality checks

3. **Documentation**
   - Tutorial improvements
   - Example use cases
   - Translation to other languages
   - Video walkthroughs

4. **Testing**
   - Test cases
   - Data validation
   - Browser compatibility

---

## Development Setup

### Prerequisites
- Tableau Desktop 2025.1 or later
- Git installed
- Text editor (VS Code, Sublime, etc.)
- Basic understanding of Tableau

### Setup Steps

1. **Fork the Repository**
```bash
# Visit GitHub and click "Fork"
```

2. **Clone Your Fork**
```bash
git clone https://github.com/YOUR-USERNAME/tableau-sales-dashboard.git
cd tableau-sales-dashboard
```

3. **Create a Branch**
```bash
git checkout -b feature/your-feature-name
```

4. **Open in Tableau**
```bash
# Open the .twbx file in Tableau Desktop
open dashboards/Sales___Manager_Performance_Dashboard.twbx
```

5. **Make Changes**
- Edit dashboard in Tableau
- Update documentation as needed
- Test thoroughly

6. **Save Your Work**
```bash
# Save .twbx file
# Add changes to git
git add .
git commit -m "Add: descriptive commit message"
```

---

## Submission Guidelines

### Pull Request Process

1. **Before Submitting**
   - [ ] Test your changes thoroughly
   - [ ] Update documentation
   - [ ] Add screenshots for visual changes
   - [ ] Follow style guidelines
   - [ ] Write clear commit messages

2. **Commit Message Format**
```
Type: Brief description (50 chars max)

Detailed explanation of what and why (wrap at 72 chars)

- Bullet points for multiple changes
- Each point on its own line

Fixes #123 (if applicable)
```

**Commit Types**:
- `Add:` New features or capabilities
- `Fix:` Bug fixes
- `Update:` Changes to existing features
- `Docs:` Documentation only
- `Style:` Formatting, no code change
- `Refactor:` Code restructuring
- `Test:` Adding tests
- `Perf:` Performance improvements

3. **Submit Pull Request**
```bash
git push origin feature/your-feature-name
# Go to GitHub and create Pull Request
```

4. **Pull Request Template**
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement

## Testing
Describe testing performed

## Screenshots
If applicable

## Checklist
- [ ] Code follows style guidelines
- [ ] Documentation updated
- [ ] Tested thoroughly
- [ ] No warnings/errors in Tableau
```

---

## Style Guidelines

### Tableau Workbook Standards

#### Naming Conventions
- **Worksheets**: Descriptive names (e.g., "Sales by Product")
- **Calculated Fields**: Clear, no abbreviations
- **Parameters**: User-friendly labels
- **Data Sources**: Connection name reflects content

#### Visual Design
- **Color Palette**: Consistent across dashboard
- **Fonts**: Maximum 2 font families
- **Sizing**: Responsive for 1920x1080
- **White Space**: Adequate padding and spacing

#### Calculations
- Use comments for complex formulas
- Name calculations descriptively
- Include null handling (IFNULL)
- Format consistently

**Good Example**:
```tableau
// Calculate month-over-month sales change percentage
// Returns 0 if previous month had no sales
IF [Sales Value PM] = 0 THEN 
  IF [Sales Value] = 0 OR ISNULL([Sales Value]) THEN 0 
  ELSE 1 
  END
ELSE 
  ([Sales Value] - [Sales Value PM]) / [Sales Value PM]
END
```

---

### Documentation Standards

#### Markdown Files
- Use ATX-style headers (#)
- Include table of contents for long docs
- Add "Last Updated" date at bottom
- Use code blocks with language specification

#### Images
- Format: PNG for screenshots
- Resolution: 1920x1080 minimum
- Optimize: < 500KB per image
- Alt text: Descriptive for accessibility

#### Code Examples
- Include language tag
- Add comments explaining logic
- Show both good and bad examples
- Keep examples concise

---

## Testing Checklist

Before submitting changes:

### Dashboard Testing
- [ ] All worksheets display correctly
- [ ] Filters work as expected
- [ ] Parameters update visualizations
- [ ] Tooltips show relevant information
- [ ] No calculation errors
- [ ] Performance is acceptable (<3 seconds load)

### Data Testing
- [ ] Data loads correctly
- [ ] Joins produce expected results
- [ ] Calculated fields return correct values
- [ ] Date filters work properly
- [ ] Null values handled appropriately

### Browser/Device Testing (if published)
- [ ] Chrome
- [ ] Firefox
- [ ] Safari
- [ ] Edge
- [ ] Mobile responsive (if applicable)

### Documentation Testing
- [ ] All links work
- [ ] Code examples are accurate
- [ ] Screenshots are current
- [ ] Instructions are clear

---

## Review Process

1. **Automated Checks**
   - File size validation
   - Link checking (if configured)

2. **Maintainer Review**
   - Code quality
   - Functionality
   - Documentation completeness
   - Style consistency

3. **Feedback**
   - Constructive comments provided
   - Requested changes explained
   - Timeline for revisions

4. **Approval & Merge**
   - At least one approval required
   - CI/CD passes (if configured)
   - Merged into main branch
   - Release notes updated

---

## Recognition

Contributors will be:
- Added to README.md acknowledgments
- Listed in release notes
- Mentioned in project updates

---

## Questions?

- Open a [discussion](https://github.com/yourusername/tableau-sales-dashboard/discussions)
- Email: [your-email@example.com]
- Tag maintainers in issues: @yourusername

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing! 🎉

*Last Updated: May 16, 2025*
