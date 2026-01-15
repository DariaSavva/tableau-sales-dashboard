# Data Directory

This directory contains the CSV data files used in the Sales & Manager Performance Dashboard.

## Files

### 1. sales_pipeline.csv
**Description**: Primary transaction data containing all sales opportunities

**Size**: ~500 KB (approximately 8,800 records)

**Columns**:
- `opportunity_id`: Unique identifier for each deal
- `sales_agent`: Name of the sales representative
- `product`: Product name
- `account`: Customer account name
- `deal_stage`: Current stage (Engaging, Prospecting, Won, Lost)
- `engage_date`: Date of first engagement
- `close_date`: Date deal was closed/lost
- `close_value`: Deal value in Euros

**Sample Data**:
```csv
opportunity_id,sales_agent,product,account,deal_stage,engage_date,close_date,close_value
OP-001,James Ascencio,GTX Pro,Acme Corp,Won,2017-03-15,2017-04-22,2500
OP-002,Kami Bicknell,MG Advanced,Tech Inc,Lost,2017-04-01,2017-05-30,1800
```

---

### 2. sales_teams.csv
**Description**: Organizational structure mapping agents to managers

**Size**: ~2 KB (approximately 35 records)

**Columns**:
- `sales_agent`: Sales representative name
- `manager`: Team manager name
- `regional_office`: Office location (Central, West, East)

**Sample Data**:
```csv
sales_agent,manager,regional_office
James Ascencio,Summer Sewald,Central
Kami Bicknell,Summer Sewald,Central
Kary Hendrixson,Summer Sewald,Central
```

---

### 3. accounts.csv
**Description**: Customer company information

**Size**: ~15 KB (approximately 85 records)

**Columns**:
- `account`: Company name
- `sector`: Industry sector
- `year_established`: Year company was founded
- `revenue`: Annual revenue
- `employees`: Number of employees
- `office_location`: Company headquarters
- `subsidiary_of`: Parent company (if applicable)

**Sample Data**:
```csv
account,sector,year_established,revenue,employees,office_location,subsidiary_of
Acme Corp,Technology,1995,5000000,250,New York USA,
Tech Inc,Software,2005,2500000,120,San Francisco USA,BigTech Holdings
```

---

### 4. products.csv
**Description**: Product catalog with pricing

**Size**: ~1 KB (7 records)

**Columns**:
- `product`: Product name
- `series`: Product line (GTX Series, MG Series)
- `sales_price`: Standard selling price in Euros

**Sample Data**:
```csv
product,series,sales_price
GTX Pro,GTX Series,1800
GTX Plus Pro,GTX Series,1650
MG Advanced,MG Series,1500
```

---

## Data Source

**Origin**: Maven Analytics CRM Sales Opportunities Dataset

**Time Period**: March 2017 - December 2017

**Geographic Coverage**: Global (multiple countries)

**Industry Focus**: B2B Sales across multiple sectors

---

## Data Quality Notes

### Completeness
- All required fields populated
- No missing `opportunity_id` or `sales_agent` values
- Some `subsidiary_of` values may be empty (independent companies)

### Accuracy
- All dates in YYYY-MM-DD format
- Currency values in Euros (€)
- Deal stages limited to: Engaging, Prospecting, Won, Lost

### Consistency
- Agent names standardized across files
- Product names match exactly between `products.csv` and `sales_pipeline.csv`
- Account names consistent in `accounts.csv` and `sales_pipeline.csv`

---

## Usage Guidelines

### Loading Data into Tableau
1. Keep all CSV files in the same directory
2. Use Tableau's Text File connection
3. Join files based on matching field names
4. Verify relationships in Data Source tab

### Data Updates
If updating data:
- Maintain CSV format
- Keep column names unchanged
- Preserve data types
- Ensure date format consistency (YYYY-MM-DD)
- Verify foreign key relationships

### Privacy Considerations
⚠️ **Important**: This dataset uses sample/anonymized data
- No real customer information
- Revenue figures are illustrative
- Employee counts are approximations
- If using real data, ensure proper anonymization

---

## Data Relationships

```
sales_teams ──► sales_pipeline ──► products
                      │
                      └──────────► accounts
```

**Join Keys**:
- `sales_teams.sales_agent` → `sales_pipeline.sales_agent`
- `products.product` → `sales_pipeline.product`
- `accounts.account` → `sales_pipeline.account`

---

## File Format Standards

### CSV Specifications
- **Delimiter**: Comma (,)
- **Text Qualifier**: Double quotes (")
- **Character Encoding**: UTF-8
- **Line Terminator**: CRLF (Windows) or LF (Unix)
- **Header Row**: Yes (first row)

### Date Format
- **Standard**: ISO 8601 (YYYY-MM-DD)
- **Example**: 2017-12-31

### Numeric Format
- **Integers**: No decimal places or separators
- **Currency**: Integer values (no decimal places)
- **Example**: 2500 (represents €2,500)

---

## Data Dictionary Reference

For detailed field definitions, see: [DATA_DICTIONARY.md](../docs/DATA_DICTIONARY.md)

---

## Refreshing Data

### Manual Refresh
1. Replace CSV files in this directory
2. Open Tableau workbook
3. Right-click data source → Refresh
4. Verify data in visualizations

### Automated Refresh
For automated updates:
- Consider using Tableau Server scheduled refreshes
- Implement ETL pipeline for data preparation
- Document refresh schedule in project README

---

## Known Issues

- December 2017 has the most complete data
- Some months (March, April) have fewer records due to ramp-up
- Regional office data is simplified (3 offices only)

---

## Support

For questions about data:
- Open an issue on GitHub
- Check DATA_DICTIONARY.md for field definitions
- Contact: [your-email@example.com]

---

*Last Updated: May 16, 2025*
