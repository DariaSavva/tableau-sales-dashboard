# Sales & Manager Performance Dashboard

An interactive Tableau dashboard for tracking sales performance across teams, managers, products, and sectors with month-over-month analysis and drill-down capabilities. Provides executive-level insights and manager-specific KPIs to drive data-driven decision making.

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=Tableau&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success)

## 📊 Live Dashboard

**GitHub Repository:** [tableau-sales-dashboard](https://github.com/DariaSavva/tableau-sales-dashboard)

---

## 🖼️ Dashboard Previews

### Overview Dashboard
![Overview Dashboard](screenshots/first_db.png)

*Organization-wide sales performance with geographic distribution, sector analysis, and product breakdown*

### Manager Performance Dashboard
![Manager Performance Dashboard](screenshots/second_db.png)

*Detailed team and individual performance metrics with comparative rankings*

---

## 💼 Business Value

### What This Dashboard Solves

Sales organizations struggle with fragmented data across teams, products, and time periods. This dashboard provides:

- **Executive Visibility**: High-level organizational performance at a glance
- **Manager Accountability**: Track team performance with month-over-month trends
- **Performance Insights**: Identify top performers and areas needing attention
- **Strategic Planning**: Analyze performance by product, sector, and geography
- **Sales Cycle Optimization**: Monitor average time to close deals
- **Pipeline Health**: Track new opportunity generation

### Critical Business Questions Answered

1. **"How are we performing vs last month?"**  
   Automatic month-over-month comparisons with trend indicators

2. **"Which managers/teams are hitting targets?"**  
   Comparative rankings across all managers

3. **"What products/sectors drive revenue?"**  
   Revenue breakdown by product line and industry sector

4. **"Where should we focus geographically?"**  
   Sales distribution map highlighting top-performing regions

5. **"How efficient is our sales process?"**  
   Average deal size and weeks-to-close metrics

6. **"Is our pipeline healthy?"**  
   New opportunities generation tracking

---

## ✨ Key Features

### Two Integrated Dashboards

**1. Overview Dashboard**
- Total sales KPI with trend indicator
- Monthly sales trend (March - December 2017)
- Geographic sales map with country-level performance
- Sales by sector
- Sales by product

**2. Manager Performance Dashboard**
- Five KPI cards: Total Sales, Avg Deal Size, Avg Weeks to Close, Won Deals, New Opportunities
- All with month-over-month comparisons and trend arrows
- Manager ranking comparison (sales by all teams)
- Individual agent performance breakdown
- Interactive filtering by manager and month

### Interactive Parameters
- **Select Manager**: Choose from 6 sales managers
- **Select Month**: Filter by month (March - December)
- Filters apply across all visualizations

---

## 📊 Dashboard Components

### KPI Metrics Explained

#### Total Sales
Sum of all closed/won deals for selected manager and month
- Shows actual revenue generated
- Compares to previous month
- Trend indicator (▲ growth / ▼ decline)

#### Average Deal Size
Mean value of won deals
- Indicates deal quality and pricing power
- Higher values suggest larger contracts or premium products
- Track changes in deal mix over time

#### Average Weeks to Close
Mean time from engagement to deal closure
- Measures sales cycle efficiency
- Lower is better (faster deals)
- Identifies bottlenecks in sales process

#### Won Deals
Count of successfully closed opportunities
- Volume metric showing sales productivity
- High count + low deal size = many small wins
- Low count + high deal size = fewer large deals

#### New Opportunities
Count of new engagements in selected month
- Leading indicator for future sales
- Measures pipeline generation
- Critical for forecasting

### Visualizations

**Geographic Map**
- Filled map showing sales by country
- Color intensity = performance level
- Percentage indicators show growth/decline
- Hover for detailed country metrics

**Sales by Sector**
- Horizontal bar chart
- Ranked from highest to lowest revenue
- Current month Revenue represented as Bar, previous month - as gantt bar
- Color intensity: If the current month’s performance is lower than the previous month’s, the bar is displayed in a lighter shade compared to months with stronger performance.

**Sales by Product**
- Horizontal bar chart  
- Identifies best-selling products
- Current month Revenue represented as Bar, previous month - as gantt bar
- Color intensity: If the current month’s performance is lower than the previous month’s, the bar is displayed in a lighter shade compared to months with stronger performance.

**Sales by All Teams**
- Comparative manager ranking
- Selected manager highlighted
- Total sales for each team
- Context for individual performance

**Sales by Agent**
- Three-column view: Total Sales, Number of Sales, Trend vs Previous Month
- Color-coded performance indicators
- Shows individual contributor metrics
- Only displays agents for selected manager

---

## 🛠️ Technical Implementation

### Data Architecture

**Four Connected Data Sources:**
1. **sales_pipeline.csv**: Opportunity details, deal stages, dates, values (~8,800 records)
2. **sales_teams.csv**: Agent-manager relationships, regional offices (~35 agents)
3. **accounts.csv**: Customer company information, sectors, revenue (~85 accounts)
4. **products.csv**: Product catalog, pricing, series (7 products)

**Data Model:**
- Federated connection with relationships
- Optimized with Tableau extract (327KB)
- Year filtered to 2017

### Key Calculated Fields

#### Month-over-Month Sales for Sales Dashboard
```tableau
// Current Month Sales
IFNULL(
  SUM(
    IF MONTH([close_date]) = [Select Month] 
       AND [deal_stage] = 'Won'
    THEN [close_value]
    END
  ), 0
)

// Previous Month Sales
IFNULL(
  SUM(
    IF MONTH([close_date]) = [Select Month] - 1 
       AND [deal_stage] = 'Won'
    THEN [close_value]
    END
  ), 0
)

// Percentage Change
IF [Sales Value PM] = 0 THEN 
  IF [Sales Value] = 0 OR ISNULL([Sales Value]) THEN 0 
  ELSE 1 
  END
ELSE 
  ([Sales Value] - [Sales Value PM]) / [Sales Value PM]
END
```
#### Month-over-Month Sales for Managers Performance Dashboard
```tableau
// Current Month Sales
IFNULL(
  SUM(
    IF MONTH([close_date]) = [Select Month]
       AND [Manager]=[Select manager] 
       AND [deal_stage] = 'Won'
    THEN [close_value]
    END
  ), 0
)

// Previous Month Sales
IFNULL(
  SUM(
    IF MONTH([close_date]) = [Select Month] - 1 
       AND [Manager]=[Select manager]
       AND [deal_stage] = 'Won'
    THEN [close_value]
    END
  ), 0
)

#### Average Deal Size
```tableau
IFNULL(
  AVG(
    IF MONTH([close_date]) = [Select Month] 
       AND [manager] = [Select Manager] 
       AND [deal_stage] = 'Won'
    THEN [close_value]
    END
  ), 0
)
```

#### Average Weeks to Close
```tableau
IFNULL(
  AVG(
    IF MONTH([close_date]) = [Select Month] 
       AND [manager] = [Select Manager] 
       AND [deal_stage] = 'Won'
    THEN DATEDIFF('week', [engage_date], [close_date])
    END
  ), 0
)
```

#### Won Count
```tableau
IFNULL(
  COUNT(
    IF MONTH([close_date]) = [Select Month] 
       AND [manager] = [Select Manager] 
       AND [deal_stage] = 'Won'
    THEN [opportunity_id]
    END
  ), 0
)
```

#### New Opportunities
```tableau
COUNT(
  IF [deal_stage] = 'Engaging' 
     AND [manager] = [Select Manager] 
     AND MONTH([engage_date]) = [Select Month]
     AND YEAR([engage_date]) = 2017 
  THEN [opportunity_id] 
  END
)
```

### Technical Highlights

- **Null-safe calculations**: All metrics handle missing data gracefully
- **Dynamic filtering**: Parameters enable real-time filtering without refreshing
- **Conditional logic**: Complex IF statements for month-over-month comparisons
- **LOD calculations**: Fixed-level-of-detail for aggregate metrics
- **Date intelligence**: DATEPART, DATEDIFF, DATETRUNC functions
- **Color-coded indicators**: Automatic up/down arrows based on performance

---


## 🎯 Use Cases by Role

### Executives
- Monitor overall sales health
- Identify top-performing sectors and products
- Track geographic expansion opportunities
- Make strategic resource allocation decisions

### Sales Managers
- Review team performance vs peers
- Track individual agent productivity
- Identify coaching opportunities
- Monitor pipeline health

### Sales Operations
- Analyze sales cycle efficiency
- Identify process bottlenecks
- Forecast based on trends
- Optimize territory assignments

### Product Teams
- Understand product performance
- Identify best-selling products
- Plan inventory and development priorities

---

## 📝 Files Included

```
tableau-sales-dashboard/
├── data/
│   ├── sales_teams.csv              # Sales organization structure
│   ├── sales_pipeline.csv           # Transaction/opportunity data
│   ├── accounts.csv                 # Customer information
│   └── products.csv                 # Product catalog
├── dashboards/
│   └── Sales___Manager_Performance_Dashboard.twbx
├── screenshots/
│   ├── first_db.png                 # Overview dashboard
│   └── second_db.png                # Manager performance dashboard
├── .gitignore
├── LICENSE
└── README.md                        # This file
```

---

## 🚀 Getting Started

### Prerequisites
- Tableau Desktop 2025.1 or later (or Tableau Public for viewing)
- Dataset with sales pipeline data (included in repository)

### Quick Start

1. **Clone the Repository**
```bash
git clone https://github.com/DariaSavva/tableau-sales-dashboard.git
cd tableau-sales-dashboard
```

2. **Open the Dashboard**
- Navigate to `dashboards/` folder
- Double-click `Sales___Manager_Performance_Dashboard.twbx`
- Dashboard opens in Tableau Desktop

3. **Explore Interactively**
- Use "Select Manager" dropdown to filter by team
- Use "Select Month" dropdown to change time period
- Hover over visualizations for detailed tooltips
- All views update automatically

---

## 📊 Data Dictionary

### Sales Pipeline Fields
- `opportunity_id`: Unique deal identifier
- `sales_agent`: Sales representative name
- `product`: Product sold
- `account`: Customer account
- `deal_stage`: Engaging, Prospecting, Won, Lost
- `engage_date`: Initial engagement date
- `close_date`: Deal closure date
- `close_value`: Deal value in euros

### Sales Teams Fields
- `sales_agent`: Sales representative name
- `manager`: Team manager name
- `regional_office`: Office location

### Accounts Fields
- `account`: Company name
- `sector`: Industry sector
- `year_established`: Company founding year
- `revenue`: Annual revenue
- `employees`: Employee count
- `office_location`: Company headquarters

### Products Fields
- `product`: Product name
- `series`: Product line
- `sales_price`: Standard price

---

## 🤝 Use This Dashboard

This project is open source and available for:
- Learning Tableau techniques
- Portfolio demonstration
- Adapting to your own sales data
- Teaching dashboard design
- Business presentations

Feel free to:
- Download and modify
- Use for educational purposes
- Adapt for your organization
- Share with proper attribution

---

## 📄 License

This project is available under the MIT License - feel free to use and modify.

---

## 👤 Author

**Daria Savvateeva**
- GitHub: [@DariaSavva](https://github.com/DariaSavva)
- Tableau Public: [@daria.savvateeva](https://public.tableau.com/app/profile/daria.savvateeva)

---

## 🙏 Acknowledgments

- Data source: Maven Analytics CRM Sales Opportunities dataset
- Built with Tableau Desktop 2025.1
- Inspired by enterprise sales analytics best practices

---

**Built with Tableau | Comprehensive Sales Analytics | January 2025**
