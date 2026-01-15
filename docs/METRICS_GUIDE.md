# Metrics & Calculated Fields Guide

## Overview
This document provides detailed explanations of all calculated fields, KPIs, and metrics used in the Sales & Manager Performance Dashboard.

---

## Parameters

### Parameter 1: Select Manager
**Type**: String  
**Default Value**: "Summer Sewald"  
**Purpose**: Filters dashboard to show performance for a specific manager

**Available Values**:
- Cara Losch
- Celia Rouche
- Dustin Brinkmann
- Melvin Marxen
- Rocco Neubert
- Summer Sewald

**Used In**: All manager-specific calculations and filters

---

### Parameter 2: Select Month
**Type**: Integer  
**Default Value**: 12 (December)  
**Purpose**: Filters dashboard to show performance for a specific month

**Available Values**:
- 3 (March)
- 4 (April)
- 5 (May)
- 6 (June)
- 7 (July)
- 8 (August)
- 9 (September)
- 10 (October)
- 11 (November)
- 12 (December)

**Used In**: All time-based calculations and comparisons

---

## Key Performance Indicators (KPIs)

### 1. Total Sales (Manager-Specific)

**Formula**:
```tableau
IFNULL(
  SUM(
    IF MONTH([close_date]) = [Parameters].[Parameter 3] 
       AND [manager] = [Parameters].[Parameter 2] 
       AND [deal_stage] = 'Won'
    THEN [close_value]
    END
  ), 0
)
```

**Description**: Sum of all won deals for the selected manager in the selected month

**Business Logic**:
- Only includes deals with status "Won"
- Filters by selected manager and month
- Returns 0 if no deals found (null-safe)

**Display**: Currency format (€)  
**Example**: €202,920

---

### 2. Previous Month Total Sales

**Formula**:
```tableau
IFNULL(
  SUM(
    IF MONTH([close_date]) = [Parameters].[Parameter 3] - 1 
       AND [manager] = [Parameters].[Parameter 2] 
       AND [deal_stage] = 'Won'
    THEN [close_value]
    END
  ), 0
)
```

**Description**: Sum of all won deals for the selected manager in the previous month

**Business Logic**:
- Same logic as Total Sales but for month - 1
- Used for calculating month-over-month change

**Display**: Currency format (€)  
**Usage**: Shown as "PM | €XXX,XXX"

---

### 3. Sales Change Percentage

**Formula**:
```tableau
IF [Sales value PM] = 0 THEN 
  IF [Sales value] = 0 OR ISNULL([Sales value]) OR ISNULL([Sales value PM]) 
  THEN 0 
  ELSE 1 
  END
ELSE 
  ([Sales value] - [Sales value PM]) / [Sales value PM]
END
```

**Description**: Percentage change in sales from previous month

**Business Logic**:
- Handles division by zero: returns 0 or 1 appropriately
- Positive values indicate growth
- Negative values indicate decline

**Display**: Percentage with ↑ or ↓ indicator  
**Example**: ▼ 10% (10% decrease)

---

### 4. Average Deal Size

**Formula**:
```tableau
IFNULL(
  AVG(
    IF MONTH([close_date]) = [Parameters].[Parameter 3] 
       AND [manager] = [Parameters].[Parameter 2] 
       AND [deal_stage] = 'Won'
    THEN [close_value]
    END
  ), 0
)
```

**Description**: Average value of won deals for selected manager in selected month

**Business Logic**:
- Only includes won deals
- Measures deal quality/size
- Indicates pricing power and deal mix

**Display**: Currency format (€)  
**Example**: €1,933

---

### 5. Previous Month Average Deal Size

**Formula**:
```tableau
IFNULL(
  AVG(
    IF MONTH([close_date]) = [Parameters].[Parameter 3] - 1 
       AND [manager] = [Parameters].[Parameter 2] 
       AND [deal_stage] = 'Won'
    THEN [close_value]
    END
  ), 0
)
```

**Description**: Average deal size for previous month

**Business Logic**: Same as Average Deal Size but for previous month

**Display**: Currency format (€)

---

### 6. Average Weeks to Close

**Formula**:
```tableau
IFNULL(
  AVG(
    IF MONTH([close_date]) = [Parameters].[Parameter 3] 
       AND [manager] = [Parameters].[Parameter 2] 
       AND [deal_stage] = 'Won'
    THEN DATEDIFF('week', [engage_date], [close_date])
    END
  ), 0
)
```

**Description**: Average number of weeks from engagement to close for won deals

**Business Logic**:
- Measures sales cycle efficiency
- Only includes completed (won) deals
- Lower values indicate faster sales cycles

**Display**: Numeric with 2 decimal places  
**Example**: 8.83 weeks

---

### 7. Previous Month Average Weeks to Close

**Formula**:
```tableau
IFNULL(
  AVG(
    IF MONTH([close_date]) = [Parameters].[Parameter 3] - 1 
       AND [manager] = [Parameters].[Parameter 2] 
       AND [deal_stage] = 'Won'
    THEN DATEDIFF('week', [engage_date], [close_date])
    END
  ), 0
)
```

**Description**: Average weeks to close for previous month

**Business Logic**: Same as Average Weeks to Close but for previous month

**Display**: Numeric with 2 decimal places

---

### 8. Won Count

**Formula**:
```tableau
IFNULL(
  COUNT(
    IF MONTH([close_date]) = [Parameters].[Parameter 3] 
       AND [manager] = [Parameters].[Parameter 2] 
       AND [deal_stage] = 'Won'
    THEN [opportunity_id]
    END
  ), 0
)
```

**Description**: Total number of deals closed/won by manager in selected month

**Business Logic**:
- Counts unique opportunities with "Won" status
- Measures sales productivity
- Key performance metric for sales teams

**Display**: Integer  
**Example**: 105 deals

---

### 9. Previous Month Won Count

**Formula**:
```tableau
IFNULL(
  COUNT(
    IF MONTH([close_date]) = [Parameters].[Parameter 3] - 1 
       AND [manager] = [Parameters].[Parameter 2] 
       AND [deal_stage] = 'Won'
    THEN [opportunity_id]
    END
  ), 0
)
```

**Description**: Number of won deals in previous month

**Business Logic**: Same as Won Count but for previous month

**Display**: Integer

---

### 10. New Opportunities

**Formula**:
```tableau
COUNT(
  IF [deal_stage] = 'Engaging' 
     AND [manager] = [Parameters].[Parameter 2] 
     AND MONTH([engage_date]) = [Parameters].[Parameter 3]
     AND YEAR([engage_date]) = 2017 
  THEN [opportunity_id] 
  END
)
```

**Description**: Number of new opportunities in the "Engaging" stage for selected month

**Business Logic**:
- Measures pipeline generation
- Filters on engage_date (not close_date)
- Only counts "Engaging" stage
- Leading indicator for future sales

**Display**: Integer  
**Example**: 7 new opportunities

---

### 11. Previous Month New Opportunities

**Formula**:
```tableau
COUNT(
  IF [deal_stage] = 'Engaging' 
     AND [manager] = [Parameters].[Parameter 2] 
     AND MONTH([engage_date]) = [Parameters].[Parameter 3] - 1
     AND YEAR([engage_date]) = 2017 
  THEN [opportunity_id] 
  END
)
```

**Description**: Number of new opportunities in previous month

**Business Logic**: Same as New Opportunities but for previous month

**Display**: Integer

---

## Organization-Level Metrics

### Total Sales (All Teams)

**Formula**:
```tableau
IFNULL(
  SUM(
    IF MONTH([close_date]) = [Parameters].[Parameter 3] 
       AND [deal_stage] = 'Won'
    THEN [close_value]
    END
  ), 0
)
```

**Description**: Sum of all won deals across entire organization for selected month

**Business Logic**:
- Not filtered by manager
- Organization-wide metric
- Used in Overview dashboard

**Display**: Currency format (€)  
**Example**: €1,131,573

---

### Previous Month Total Sales (All Teams)

**Formula**:
```tableau
IFNULL(
  SUM(
    IF MONTH([close_date]) = [Parameters].[Parameter 3] - 1 
       AND [deal_stage] = 'Won'
    THEN [close_value]
    END
  ), 0
)
```

**Description**: Total sales for previous month across all teams

**Display**: Currency format (€)

---

## Supporting Calculated Fields

### Regional Office (Manager)

**Formula**:
```tableau
IF [manager] = [Parameters].[Parameter 2] 
THEN [regional_office] 
END
```

**Description**: Returns regional office for selected manager

**Business Logic**: Used for manager context display

---

### Select Month Boolean

**Formula**:
```tableau
MONTH([close_date]) = [Parameters].[Parameter 3]
```

**Description**: Boolean field indicating if record matches selected month

**Usage**: Used as a filter in various visualizations

---

### Sector (Proper Case)

**Formula**:
```tableau
PROPER([sector])
```

**Description**: Converts sector names to proper case for display

**Example**: "technology" → "Technology"

---

## Metric Interpretation Guide

### Performance Indicators

| Metric | Good Performance | Poor Performance | Neutral |
|--------|-----------------|------------------|---------|
| Sales Change % | ↑ Positive growth | ↓ Negative growth | Flat/0% |
| Avg Deal Size Change | ↑ Increasing | ↓ Decreasing | Stable |
| Weeks to Close Change | ↓ Decreasing (faster) | ↑ Increasing (slower) | Stable |
| Won Count Change | ↑ More deals | ↓ Fewer deals | Stable |
| New Opps Change | ↑ More pipeline | ↓ Less pipeline | Stable |

### Benchmark Targets

These are suggested benchmarks (adjust based on your business):

- **Average Deal Size**: €1,500 - €2,500
- **Average Weeks to Close**: 6-10 weeks
- **Won Deals per Month**: 80-120 per manager
- **New Opportunities**: 10-15 per month per manager
- **Month-over-Month Growth**: 5-15% target

---

## Calculation Performance Notes

### Optimization Strategies
1. All calculations use IFNULL() for null safety
2. Filters applied before aggregations for efficiency
3. Parameters enable pre-filtering at data source level
4. Year filter (2017) reduces data scan

### Data Refresh Impact
- Calculations are live - no extracts required for small datasets
- For large datasets, consider Tableau extracts for performance
- Parameters do not require data refresh

---

*Last Updated: May 2025*
