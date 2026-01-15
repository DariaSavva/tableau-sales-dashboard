# Data Dictionary

## Overview
This document provides detailed information about the data structure, field definitions, and relationships used in the Sales & Manager Performance Dashboard.

## Data Sources

### 1. sales_pipeline.csv
Primary transaction data containing all sales opportunities.

| Field Name | Data Type | Description | Example Values | Notes |
|------------|-----------|-------------|----------------|-------|
| opportunity_id | String | Unique identifier for each sales opportunity | "OP-001234" | Primary key |
| sales_agent | String | Name of the sales representative | "James Ascencio" | Foreign key to sales_teams |
| product | String | Product name | "GTX Pro" | Foreign key to products |
| account | String | Customer account name | "Acme Corporation" | Foreign key to accounts |
| deal_stage | String | Current stage of the deal | "Won", "Lost", "Engaging", "Prospecting" | Status field |
| engage_date | Date | Date when opportunity was first engaged | 2017-03-15 | Format: YYYY-MM-DD |
| close_date | Date | Date when deal was closed/lost | 2017-12-20 | Format: YYYY-MM-DD |
| close_value | Integer | Value of the deal in Euros | 2500 | Revenue field |

**Record Count**: ~8,800 opportunities  
**Date Range**: March 2017 - December 2017

---

### 2. sales_teams.csv
Organizational structure mapping agents to managers.

| Field Name | Data Type | Description | Example Values | Notes |
|------------|-----------|-------------|----------------|-------|
| sales_agent | String | Sales representative name | "James Ascencio" | Primary key |
| manager | String | Team manager name | "Summer Sewald" | Foreign key (logical) |
| regional_office | String | Office location | "Central", "West", "East" | Geographic grouping |

**Record Count**: ~35 sales agents  
**Managers**: 6 unique managers

**Manager List**:
- Cara Losch
- Celia Rouche
- Dustin Brinkmann
- Melvin Marxen
- Rocco Neubert
- Summer Sewald

---

### 3. accounts.csv
Customer/company information.

| Field Name | Data Type | Description | Example Values | Notes |
|------------|-----------|-------------|----------------|-------|
| account | String | Company name | "Acme Corporation" | Primary key |
| sector | String | Industry sector | "Technology", "Retail", "Finance" | Categorical field |
| year_established | Integer | Year company was founded | 1995 | Historical data |
| revenue | Float | Annual revenue | 5000000.50 | In company currency |
| employees | Integer | Number of employees | 250 | Headcount |
| office_location | String | Company headquarters location | "New York, USA" | Geographic field |
| subsidiary_of | String | Parent company name | "Parent Corp" | Can be null/empty |

**Record Count**: ~85 unique accounts  
**Sectors**: 10 unique industry sectors

**Sector List**:
- Retail
- Technology
- Medical
- Finance
- Software
- Marketing
- Telecommunications
- Entertainment
- Services
- Employment

---

### 4. products.csv
Product catalog with pricing information.

| Field Name | Data Type | Description | Example Values | Notes |
|------------|-----------|-------------|----------------|-------|
| product | String | Product name | "GTX Pro" | Primary key |
| series | String | Product line/family | "GTX Series" | Grouping field |
| sales_price | Integer | Standard selling price | 1500 | In Euros |

**Record Count**: 7 unique products  
**Product Lines**: GTX Series, MG Series

**Product List**:
- GTX Pro
- GTX Plus Pro
- GTX Plus Basic
- GTX Basic
- GTX 500
- MG Advanced
- MG Special

---

## Data Relationships

### Entity Relationship Diagram

```
sales_teams.csv              sales_pipeline.csv
┌────────────────┐          ┌────────────────┐
│ sales_agent    │◄────────►│ sales_agent    │
│ manager        │          │ opportunity_id │
│ regional_office│          │ product        │◄────┐
└────────────────┘          │ account        │◄───┐│
                            │ deal_stage     │    ││
                            │ engage_date    │    ││
                            │ close_date     │    ││
                            │ close_value    │    ││
                            └────────────────┘    ││
                                                  ││
                            products.csv          ││
                            ┌────────────────┐    ││
                            │ product        │◄───┘│
                            │ series         │     │
                            │ sales_price    │     │
                            └────────────────┘     │
                                                   │
                            accounts.csv           │
                            ┌────────────────┐     │
                            │ account        │◄────┘
                            │ sector         │
                            │ year_established│
                            │ revenue        │
                            │ employees      │
                            │ office_location│
                            │ subsidiary_of  │
                            └────────────────┘
```

### Relationship Types
- **sales_pipeline ↔ sales_teams**: Many-to-One (many opportunities per agent)
- **sales_pipeline ↔ products**: Many-to-One (many opportunities per product)
- **sales_pipeline ↔ accounts**: Many-to-One (many opportunities per account)

---

## Data Quality Notes

### Completeness
- All sales_pipeline records have non-null values for required fields
- Some accounts may have null `subsidiary_of` values (independent companies)
- All date fields use consistent YYYY-MM-DD format

### Consistency
- Agent names are consistent across sales_teams and sales_pipeline
- Product names match exactly between products and sales_pipeline
- Account names standardized in accounts and sales_pipeline

### Data Filters Used in Dashboard
- **Year**: 2017 only
- **Deal Stage**: Primarily "Won" for revenue calculations
- **Date Range**: March through December 2017

---

## Calculated Field Dependencies

### Manager-Specific Calculations
All manager-specific metrics filter on:
```
[manager] = [Parameters].[Parameter 2]
```

### Month-Specific Calculations
All monthly metrics filter on:
```
MONTH([close_date]) = [Parameters].[Parameter 3]
```

### Previous Month (PM) Calculations
Previous month comparisons filter on:
```
MONTH([close_date]) = [Parameters].[Parameter 3] - 1
```

---

## Data Refresh Guidelines

When updating the data:
1. Maintain consistent field names and data types
2. Ensure date format remains YYYY-MM-DD
3. Preserve deal_stage values: "Won", "Lost", "Engaging", "Prospecting"
4. Verify all foreign key relationships are valid
5. Update the dashboard filters if new managers or months are added

---

*Last Updated: May 2025*
