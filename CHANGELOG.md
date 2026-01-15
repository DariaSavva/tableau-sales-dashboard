# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Features to be added in next release

### Changed
- Changes to existing functionality

### Fixed
- Bug fixes

---

## [1.0.0] - 2025-05-16

### Added
- Initial release of Sales & Manager Performance Dashboard
- Overview dashboard with organization-wide metrics
  - Total sales KPI card with month-over-month comparison
  - Sales by country interactive map
  - Sales by sector horizontal bar chart
  - Sales by product horizontal bar chart
  - Monthly trend visualization
- Manager Performance dashboard with team-level metrics
  - Five key performance indicators (Total Sales, Avg Deal Size, Avg Weeks to Close, Won Deals, New Opportunities)
  - Sales by all teams comparative view
  - Sales by agent detailed breakdown with trend indicators
- Interactive parameters
  - Select manager dropdown (6 managers)
  - Select month dropdown (March - December)
- Comprehensive calculated fields
  - Month-over-month change calculations for all KPIs
  - Null-safe formulas to handle missing data
  - Dynamic filtering based on manager and month selection
- Data integration
  - Four CSV data sources: sales_teams, sales_pipeline, accounts, products
  - Federated data connection
  - Hyper extract for optimized performance (327KB)
- Documentation
  - Complete README.md with project overview
  - DATA_DICTIONARY.md with field definitions
  - METRICS_GUIDE.md with calculated field formulas
  - USER_GUIDE.md with usage instructions
  - PROJECT_STRUCTURE.md with repository organization guidelines

### Technical Details
- Built with Tableau Desktop 2025.1
- Data covers March - December 2017
- Focus on B2B sales pipeline management
- 10 industry sectors analyzed
- 7 product lines tracked
- 6 sales managers monitored
- ~35 sales agents included

### Data Schema
- `sales_pipeline.csv`: ~8,800 opportunities
- `sales_teams.csv`: ~35 sales agents
- `accounts.csv`: ~85 customer accounts
- `products.csv`: 7 product SKUs

---

## Version History Format

### [Version Number] - YYYY-MM-DD

#### Added
- New features or capabilities
- New visualizations
- New data sources
- New calculated fields

#### Changed
- Modifications to existing functionality
- Updated calculations
- Improved visualizations
- Documentation updates

#### Deprecated
- Features scheduled for removal
- Old calculation methods

#### Removed
- Deleted features
- Removed data sources
- Eliminated redundant calculations

#### Fixed
- Bug fixes
- Calculation errors corrected
- Performance improvements
- Data quality issues resolved

#### Security
- Security-related changes
- Data privacy enhancements

---

## Future Roadmap

### Version 1.1.0 (Planned)
- [ ] Add year-over-year comparison
- [ ] Include sales funnel conversion rates
- [ ] Add predictive analytics for forecasting
- [ ] Create win/loss analysis dashboard
- [ ] Add customer segmentation view

### Version 1.2.0 (Planned)
- [ ] Mobile-optimized dashboard layouts
- [ ] Automated PDF report generation
- [ ] Email subscription functionality
- [ ] Real-time data refresh integration
- [ ] Custom alerts for threshold violations

### Version 2.0.0 (Planned)
- [ ] Complete redesign with new UI/UX
- [ ] Integration with CRM system
- [ ] Machine learning-based insights
- [ ] Advanced filtering and drill-down capabilities
- [ ] Multi-year historical analysis

---

## Versioning Guidelines

- **Major version (X.0.0)**: Breaking changes, major redesigns, significant new features
- **Minor version (0.X.0)**: New features, new visualizations, non-breaking changes
- **Patch version (0.0.X)**: Bug fixes, documentation updates, minor improvements

---

## Links

- [Repository](https://github.com/yourusername/tableau-sales-dashboard)
- [Issues](https://github.com/yourusername/tableau-sales-dashboard/issues)
- [Releases](https://github.com/yourusername/tableau-sales-dashboard/releases)

---

*Last Updated: May 16, 2025*
