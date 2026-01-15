# User Guide: Sales & Manager Performance Dashboard

## Table of Contents
1. [Getting Started](#getting-started)
2. [Dashboard Navigation](#dashboard-navigation)
3. [Overview Dashboard](#overview-dashboard)
4. [Manager Performance Dashboard](#manager-performance-dashboard)
5. [Using Filters](#using-filters)
6. [Interpreting Visualizations](#interpreting-visualizations)
7. [Common Use Cases](#common-use-cases)
8. [Troubleshooting](#troubleshooting)

---

## Getting Started

### Opening the Dashboard

1. **Using Tableau Desktop**:
   - Double-click `Sales___Manager_Performance_Dashboard.twbx`
   - Dashboard opens in Tableau Desktop

2. **Using Tableau Reader** (Free):
   - Download Tableau Reader from [tableau.com](https://www.tableau.com/products/reader)
   - Open the `.twbx` file with Tableau Reader

3. **Publishing to Tableau Server/Online**:
   - Upload the `.twbx` file to your Tableau Server
   - Access via web browser

### System Requirements
- **Tableau Desktop**: Version 2025.1 or later
- **Tableau Reader**: Version 2025.1 or later
- **RAM**: 8GB minimum, 16GB recommended
- **Display**: 1920x1080 or higher recommended

---

## Dashboard Navigation

### Dashboard Tabs

The workbook contains two main dashboards accessible via tabs at the bottom:

1. **Overview**: Organization-wide sales performance
2. **Manager Performance**: Team and individual metrics

### Navigation Tips
- Click dashboard names at the bottom to switch views
- Use browser back/forward buttons if viewing in Tableau Server
- Reset filters by clicking the reset button (if enabled)

---

## Overview Dashboard

### Purpose
Provides a high-level view of organizational sales performance across all teams, products, sectors, and geographies.

### Components

#### 1. Total Sales Card
- **Location**: Top left
- **Shows**: Total revenue for selected month
- **Format**: €X,XXX,XXX
- **Includes**: 
  - Previous month value (PM)
  - Month-over-month change percentage
  - Trend indicator (▲ or ▼)

**Example**:
```
Total Sales
€ 1,131,573
PM | € 938,943 | ▲ 21%
```

#### 2. Monthly Trend Chart
- **Location**: Below Total Sales
- **Shows**: Sales by month (March - December)
- **Type**: Bar chart
- **Current month**: Highlighted in darker blue
- **Previous months**: Light mint green
- **Interaction**: Hover for exact values

#### 3. Sales by Country Map
- **Location**: Top right
- **Shows**: Geographic distribution of sales
- **Type**: Filled map with Mapbox background
- **Features**:
  - Countries colored by sales volume
  - Percentage change indicators
  - Hover for detailed country information
- **Insight**: Identifies top-performing regions

#### 4. Sales by Sector
- **Location**: Bottom left
- **Shows**: Revenue by industry sector
- **Type**: Horizontal bar chart
- **Sorted**: Highest to lowest revenue
- **Features**:
  - Percentage labels on bars
  - Vertical reference line for comparison
- **Sectors**: Retail, Technology, Medical, Finance, etc.

#### 5. Sales by Product
- **Location**: Bottom right
- **Shows**: Revenue by product line
- **Type**: Horizontal bar chart
- **Sorted**: Highest to lowest revenue
- **Features**:
  - Percentage labels
  - Clear product hierarchy
- **Products**: GTX Pro, GTX Plus Pro, MG Advanced, etc.

---

## Manager Performance Dashboard

### Purpose
Detailed analysis of individual manager and team member performance with comparative metrics.

### Components

#### 1. KPI Summary Cards (Top Row)

**Total Sales**
- Manager's total revenue for selected month
- Previous month comparison
- Trend indicator

**AVG Deal Size**
- Average value per won deal
- Indicates deal quality
- Trend vs. previous month

**AVG Weeks to Close**
- Average sales cycle length
- Lower is better (faster deals)
- Efficiency metric

**Won Deals**
- Number of successfully closed deals
- Volume metric
- Compared to previous month

**New Opportunities**
- New engagements in selected month
- Pipeline health indicator
- Leading indicator for future sales

#### 2. Sales by All Teams
- **Location**: Bottom left
- **Shows**: Comparative ranking of all managers
- **Type**: Horizontal bar chart
- **Features**:
  - Selected manager highlighted in blue
  - Other managers in mint green
  - Sorted by total sales
  - Exact values displayed
- **Purpose**: Context for manager's performance relative to peers

#### 3. Sales by Agent
- **Location**: Bottom right
- **Shows**: Individual sales rep performance
- **Type**: Stacked bar chart with three sections:
  - **Total Sales**: Revenue generated
  - **No. of Sales**: Deal count
  - **Sales vs PM**: Trend indicator
- **Features**:
  - Color-coded trend indicators
  - Detailed metrics for each agent
  - Only shows agents reporting to selected manager

---

## Using Filters

### Parameter Controls

Located in the top-right corner of the dashboard.

#### Select Month
1. **Click** the dropdown menu
2. **Select** desired month (March - December)
3. Dashboard automatically updates all metrics
4. Both dashboards filter simultaneously

**Use Cases**:
- Review specific month performance
- Month-over-month comparison
- Quarterly analysis (combine multiple months)

#### Select Manager
1. **Click** the dropdown menu
2. **Select** manager name
3. Manager Performance dashboard updates
4. Overview dashboard remains organization-wide

**Use Cases**:
- Review individual manager performance
- Compare managers (switch between selections)
- Team-specific analysis

### Filter Behavior

| Dashboard | Month Filter | Manager Filter |
|-----------|--------------|----------------|
| Overview | ✓ Applied | ✗ Not Applied |
| Manager Performance | ✓ Applied | ✓ Applied |

---

## Interpreting Visualizations

### Understanding Trend Indicators

**▲ Positive Percentage** (Green/Blue)
- Sales increase
- More deals won
- Good performance indicator

**▼ Negative Percentage** (Red/Orange)
- Sales decrease
- Fewer deals won
- May require attention

**Special Case: Weeks to Close**
- ▼ (Decrease) = GOOD (faster deals)
- ▲ (Increase) = Attention needed (slower deals)

### Reading KPI Cards

Format:
```
[Metric Name]
[Current Value]
PM | [Previous Month Value] | [Change %] [Trend]
```

Example:
```
Total Sales
€ 202,920
PM | € 225,799 | ▼ 10%
```

**Interpretation**: Sales decreased by 10% compared to previous month

### Color Coding

- **Dark Blue**: Current selection or current period
- **Light Mint Green**: Non-selected items or previous periods
- **Neutral Gray**: Background or inactive elements

---

## Common Use Cases

### 1. Monthly Performance Review

**Goal**: Review last month's performance

**Steps**:
1. Open Manager Performance dashboard
2. Select manager from dropdown
3. Select relevant month
4. Review all five KPIs
5. Check agent performance table
6. Note areas of improvement

**Questions to Ask**:
- Are we meeting targets?
- Which metrics improved/declined?
- Who are the top performers?
- What's our sales cycle efficiency?

---

### 2. Quarterly Business Review

**Goal**: Summarize quarter performance

**Steps**:
1. Note Q4 months: October, November, December
2. Review each month individually using month filter
3. Document total sales for each month
4. Analyze trends across the quarter
5. Switch to Overview dashboard for organizational context

**Deliverable**: Summary of trends, top products, top sectors

---

### 3. Manager Comparison

**Goal**: Compare performance across managers

**Steps**:
1. Open Manager Performance dashboard
2. Select December (or current month)
3. Note first manager's metrics
4. Switch to next manager
5. Repeat for all 6 managers
6. Use "Sales by All Teams" chart for quick ranking

**Output**: Ranking of managers by total sales, deal count, efficiency

---

### 4. Territory Analysis

**Goal**: Understand geographic performance

**Steps**:
1. Open Overview dashboard
2. Select relevant month
3. Examine "Sales by Country" map
4. Note top-performing countries
5. Identify underperforming regions
6. Hover for detailed percentages

**Insight**: Geographic expansion or improvement opportunities

---

### 5. Product Performance Analysis

**Goal**: Identify best-selling products

**Steps**:
1. Open Overview dashboard
2. Review "Sales by Product" chart
3. Note top 3 products
4. Compare across different months
5. Identify seasonal trends

**Application**: Inventory planning, marketing focus

---

### 6. Sales Cycle Optimization

**Goal**: Improve time to close

**Steps**:
1. Open Manager Performance dashboard
2. Select manager with longest average weeks to close
3. Review agent-level performance
4. Identify agents with efficient cycles
5. Best practice sharing opportunity

**Benefit**: Reduce sales cycle, increase velocity

---

## Troubleshooting

### Dashboard Not Loading
**Issue**: Tableau file won't open  
**Solution**:
- Verify Tableau Desktop/Reader is version 2025.1+
- Check file isn't corrupted (re-download if needed)
- Ensure sufficient RAM available

---

### Data Not Showing
**Issue**: Blank visualizations  
**Solution**:
- Check if filters are too restrictive
- Verify month selection includes data
- Ensure manager has deals in selected period

---

### Incorrect Values
**Issue**: Numbers don't match expectations  
**Solution**:
- Verify correct month selected
- Check if previous month exists (January has no PM)
- Confirm only "Won" deals counted for revenue

---

### Performance Issues
**Issue**: Dashboard loads slowly  
**Solution**:
- Close other applications
- Consider using Tableau extract instead of live connection
- Update to latest Tableau version

---

### Map Not Displaying
**Issue**: Country map shows errors  
**Solution**:
- Check internet connection (Mapbox requires connection)
- Verify geographic fields properly mapped
- Update Tableau to latest version

---

## Best Practices

### For Executives
- Focus on Overview dashboard for organization health
- Review month-over-month trends
- Identify top-performing sectors and products
- Make data-driven strategic decisions

### For Sales Managers
- Start with your own performance (Manager Performance)
- Review all five KPIs regularly
- Monitor individual agent performance
- Use insights for coaching and development

### For Sales Operations
- Track trends across multiple months
- Document patterns and seasonality
- Identify process improvement opportunities
- Validate data quality regularly

### For Analysts
- Explore cross-filtering opportunities
- Document insights and anomalies
- Create additional calculated fields as needed
- Share findings with stakeholders

---

## Tips & Tricks

1. **Quick Compare**: Use Ctrl/Cmd + click to switch managers quickly
2. **Export Data**: Right-click any visualization → View Data → Export
3. **Take Snapshots**: Dashboard → Copy → Image to save current view
4. **Print Reports**: File → Print → PDF for sharing
5. **Hover Details**: Hover over any chart element for detailed tooltips

---

## Support & Feedback

### Getting Help
- Review this guide for common questions
- Check Tableau documentation at [tableau.com/support](https://www.tableau.com/support)
- Contact your Tableau administrator

### Providing Feedback
- Use GitHub issues to report bugs
- Suggest enhancements via pull requests
- Share your use cases and insights

---

## Glossary

| Term | Definition |
|------|------------|
| **PM** | Previous Month - comparison period for metrics |
| **BAN** | Big Number - KPI display card |
| **Won** | Successfully closed deal |
| **Engaging** | Active opportunity in sales process |
| **Deal Stage** | Status of opportunity (Engaging, Prospecting, Won, Lost) |
| **Close Value** | Revenue from completed deal |
| **Sales Cycle** | Time from engagement to close |

---

*Last Updated: May 2025*
