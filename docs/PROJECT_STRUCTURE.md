# Project Structure Documentation

## Repository Organization

This document explains the recommended structure for organizing your Tableau Sales Dashboard project on GitHub.

---

## Recommended Directory Structure

```
tableau-sales-dashboard/
│
├── .gitignore                          # Git ignore rules
├── LICENSE                             # Project license (MIT, Apache, etc.)
├── README.md                           # Main project documentation
│
├── data/                               # Data files
│   ├── sales_teams.csv                # Sales organization structure
│   ├── sales_pipeline.csv             # Transaction/opportunity data
│   ├── accounts.csv                   # Customer information
│   ├── products.csv                   # Product catalog
│   └── README.md                      # Data usage notes
│
├── dashboards/                         # Tableau workbooks
│   ├── Sales___Manager_Performance_Dashboard.twbx  # Packaged workbook
│   └── version_history.md             # Change log
│
├── screenshots/                        # Dashboard images
│   ├── first_db.png                   # Overview dashboard
│   ├── second_db.png                  # Manager performance dashboard
│   └── thumbnail.png                  # Repository thumbnail (optional)
│
├── docs/                              # Additional documentation
│   ├── DATA_DICTIONARY.md            # Field definitions
│   ├── METRICS_GUIDE.md              # Calculated field explanations
│   ├── USER_GUIDE.md                 # End-user instructions
│   └── CHANGELOG.md                  # Project updates
│
└── examples/                          # Sample queries/use cases (optional)
    ├── monthly_review.md             # Example: Monthly review process
    ├── manager_comparison.md         # Example: Comparing managers
    └── export_instructions.md        # Example: Exporting data
```

---

## File Descriptions

### Root Level Files

#### `.gitignore`
**Purpose**: Specifies which files Git should ignore  
**Contents**:
- Temporary Tableau files (.tds, .tdsx backups)
- System files (.DS_Store, Thumbs.db)
- IDE configurations

#### `LICENSE`
**Purpose**: Specifies usage rights  
**Recommended**: MIT License for open-source projects  
**Alternative**: Apache 2.0, GPL v3

#### `README.md`
**Purpose**: Main entry point for the repository  
**Contents**:
- Project overview
- Installation instructions
- Usage examples
- Screenshots/previews
- Links to detailed documentation

---

### `/data/` Directory

**Purpose**: Store all data files used in the dashboard

**Files to Include**:
- `sales_teams.csv` (~1-5 KB)
- `sales_pipeline.csv` (~100-500 KB depending on records)
- `accounts.csv` (~5-20 KB)
- `products.csv` (~1 KB)

**Best Practices**:
- Include a `README.md` explaining data sources
- Add data dictionary reference
- Note any data sensitivity/privacy considerations
- Include sample data if actual data is confidential

**Data Privacy Considerations**:
```markdown
⚠️ **Important**: Never commit sensitive or PII data
- Anonymize customer names
- Remove actual revenue figures if confidential
- Consider using sample/synthetic data
- Document any data transformations applied
```

---

### `/dashboards/` Directory

**Purpose**: Store Tableau workbook files

**Files**:
- `.twbx` - Packaged workbook (includes data)
- `.twb` - Workbook only (requires separate data)

**Recommended**: Include `.twbx` for complete portability

**Version History**:
- Create `version_history.md` to track changes
- Use Git tags for major versions
- Document breaking changes

---

### `/screenshots/` Directory

**Purpose**: Visual documentation of dashboards

**Required Files**:
- `first_db.png` - Overview dashboard
- `second_db.png` - Manager performance dashboard

**Optional Files**:
- `thumbnail.png` - Repository social preview (1280x640px)
- `mobile_view.png` - Mobile-optimized views
- `filter_demo.gif` - Interactive filter demonstrations

**Image Guidelines**:
- Format: PNG for screenshots, GIF for animations
- Resolution: 1920x1080 minimum
- Size: Optimize to < 500KB per image
- Naming: Descriptive, lowercase, underscores

---

### `/docs/` Directory

**Purpose**: Comprehensive documentation beyond README

**Core Documentation Files**:

1. **`DATA_DICTIONARY.md`**
   - Field definitions
   - Data types
   - Relationships
   - Data quality notes

2. **`METRICS_GUIDE.md`**
   - Calculated field formulas
   - Business logic explanations
   - Metric interpretations
   - Benchmarks

3. **`USER_GUIDE.md`**
   - How to use the dashboard
   - Navigation instructions
   - Common use cases
   - Troubleshooting

4. **`CHANGELOG.md`**
   - Version history
   - Feature additions
   - Bug fixes
   - Known issues

---

### `/examples/` Directory (Optional)

**Purpose**: Real-world usage examples and templates

**Suggested Files**:
- `monthly_review.md` - Template for monthly reviews
- `manager_comparison.md` - How to compare managers
- `quarterly_analysis.md` - Quarterly reporting guide
- `export_instructions.md` - Data export procedures

---

## File Naming Conventions

### General Rules
- Use lowercase for directories
- Use underscores for separating words
- Use descriptive names
- Avoid spaces (use underscores or hyphens)

### Examples

**Good**:
- `sales_pipeline.csv`
- `manager_performance.png`
- `data_dictionary.md`

**Bad**:
- `Sales Pipeline.csv` (spaces)
- `Dashboard.png` (not descriptive)
- `Doc.md` (abbreviation)

---

## Version Control Strategy

### Git Workflow

#### Initial Commit
```bash
git init
git add .
git commit -m "Initial commit: Sales & Manager Performance Dashboard"
```

#### Feature Branches
```bash
git checkout -b feature/new-kpi
# Make changes
git add .
git commit -m "Add sales velocity KPI"
git push origin feature/new-kpi
```

#### Versioning
Use semantic versioning: `MAJOR.MINOR.PATCH`
- **MAJOR**: Breaking changes
- **MINOR**: New features
- **PATCH**: Bug fixes

**Example Tags**:
```bash
git tag -a v1.0.0 -m "Initial release"
git tag -a v1.1.0 -m "Added product performance KPI"
git push origin --tags
```

---

## File Size Considerations

### GitHub Limits
- Individual files: 100 MB maximum
- Repository: 1 GB recommended maximum
- Large File Storage (LFS): For files > 50 MB

### Typical File Sizes
| File | Typical Size |
|------|--------------|
| `.twbx` workbook | 200 KB - 2 MB |
| `.csv` data files | 100 KB - 5 MB |
| `.png` screenshots | 100 KB - 500 KB |
| `.md` documentation | 10 KB - 100 KB |

### Optimization Tips
1. **Data Files**: Remove unnecessary columns
2. **Images**: Compress using TinyPNG or similar
3. **Workbooks**: Remove unused data sources
4. **Extracts**: Consider `.hyper` file size

---

## Documentation Standards

### Markdown Formatting

**Headers**: Use ATX-style (#)
```markdown
# H1 - Main Title
## H2 - Sections
### H3 - Subsections
```

**Code Blocks**: Specify language
```markdown
```tableau
SUM([close_value])
``  `
```

**Tables**: Use pipe format
```markdown
| Column 1 | Column 2 |
|----------|----------|
| Data 1   | Data 2   |
```

**Links**: Use descriptive text
```markdown
[View Dashboard](./screenshots/first_db.png)
```

---

## `.gitignore` Recommendations

```gitignore
# Tableau Temporary Files
*.twb~
*.tbm~
Tableau Temp/

# Backups
*.bak
*backup/

# macOS
.DS_Store
.AppleDouble
.LSOverride

# Windows
Thumbs.db
Desktop.ini

# IDE
.vscode/
.idea/
*.swp
*.swo

# Large Data Files (if using LFS)
*.hyper

# Personal Notes
notes.md
todo.txt
```

---

## Maintenance Guidelines

### Regular Updates
- **Weekly**: Update CHANGELOG.md with changes
- **Monthly**: Review and update documentation
- **Quarterly**: Check for broken links
- **Annually**: Major version release with new features

### Quality Checks
- [ ] All links work
- [ ] Screenshots are current
- [ ] Data dictionary matches actual fields
- [ ] Examples are tested and work
- [ ] License is appropriate

---

## Collaboration Best Practices

### For Contributors
1. Fork the repository
2. Create a feature branch
3. Make changes with clear commits
4. Submit pull request with description
5. Respond to review feedback

### For Maintainers
1. Review pull requests promptly
2. Provide constructive feedback
3. Maintain consistent code style
4. Update documentation with changes
5. Tag releases appropriately

---

## Integration with Other Tools

### Tableau Server
- Include connection instructions in README
- Document authentication requirements
- Provide embed codes if applicable

### Slack/Email Reports
- Document automated reporting setup
- Include webhook configurations
- Provide subscription management instructions

### Data Sources
- Document ETL processes
- Include connection strings (sanitized)
- Explain refresh schedules

---

## Checklist: Before Pushing to GitHub

- [ ] Remove sensitive data
- [ ] Update README.md
- [ ] Add meaningful commit messages
- [ ] Include LICENSE file
- [ ] Optimize image sizes
- [ ] Test all links
- [ ] Add .gitignore
- [ ] Tag version if releasing
- [ ] Update CHANGELOG.md
- [ ] Review file naming conventions

---

## Additional Resources

### Tableau Best Practices
- [Tableau Documentation](https://help.tableau.com/)
- [Tableau Community Forums](https://community.tableau.com/)
- [Tableau Public Gallery](https://public.tableau.com/gallery/)

### GitHub Resources
- [GitHub Markdown Guide](https://guides.github.com/features/mastering-markdown/)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Best Practices](https://docs.github.com/en/repositories)

### Data Visualization
- [Storytelling with Data](http://storytellingwithdata.com/)
- [The Big Book of Dashboards](https://www.bigbookofdashboards.com/)

---

*Last Updated: May 2025*
