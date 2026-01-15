# Quick Start Guide

Get up and running with the Sales & Manager Performance Dashboard in 5 minutes.

## Prerequisites

Before you begin, ensure you have:
- ✅ Tableau Desktop 2025.1 or later (or Tableau Reader)
- ✅ Basic understanding of Tableau navigation
- ✅ 1920x1080 or higher resolution display (recommended)

---

## Installation (GitHub)

### Option 1: Download as ZIP (Easiest)

1. **Download the Repository**
   ```
   Visit: https://github.com/yourusername/tableau-sales-dashboard
   Click: "Code" → "Download ZIP"
   ```

2. **Extract Files**
   ```
   Unzip to your preferred location
   Example: C:\Projects\tableau-sales-dashboard\
   ```

3. **Open Dashboard**
   ```
   Navigate to: dashboards/
   Double-click: Sales___Manager_Performance_Dashboard.twbx
   ```

### Option 2: Git Clone (Recommended for Contributors)

```bash
# Clone repository
git clone https://github.com/yourusername/tableau-sales-dashboard.git

# Navigate to directory
cd tableau-sales-dashboard

# Open dashboard
cd dashboards
open Sales___Manager_Performance_Dashboard.twbx  # macOS
start Sales___Manager_Performance_Dashboard.twbx  # Windows
```

---

## First Time Setup

### 1. Launch Tableau

- **Tableau Desktop**: Double-click the `.twbx` file
- **Tableau Reader**: Right-click → Open with → Tableau Reader

### 2. Verify Data Connection

The packaged workbook (`.twbx`) includes all data, so you should see:
- ✅ Data automatically loads
- ✅ No data source errors
- ✅ Visualizations populate

### 3. Explore Dashboards

Two dashboards are available:
- **Overview**: Organization-wide performance
- **Manager Performance**: Team and individual metrics

---

## 5-Minute Tour

### Step 1: View Overview Dashboard (1 min)
1. You'll land on the "Overview" dashboard by default
2. Observe total sales: **€1,131,573** (December 2017)
3. Review the monthly trend chart (bottom left)
4. Examine sales by sector and product

### Step 2: Change Time Period (1 min)
1. Locate "Select month" dropdown (top right)
2. Click and select different months (e.g., "November")
3. Watch all metrics update automatically
4. Notice the month-over-month comparisons change

### Step 3: Switch to Manager Dashboard (1 min)
1. Click "Manager Performance" tab at the bottom
2. Default view shows "Summer Sewald"
3. Review five KPI cards at the top
4. Examine team ranking (bottom left)

### Step 4: Filter by Manager (1 min)
1. Click "Select manager" dropdown (top right)
2. Choose different manager (e.g., "Melvin Marxen")
3. All metrics update to show that manager's performance
4. Notice team ranking highlights the selected manager

### Step 5: Drill into Details (1 min)
1. Review "Sales by Agent" section (bottom right)
2. Hover over bars for detailed tooltips
3. Identify top-performing agents
4. Note the trend indicators (▲/▼)

**🎉 Congratulations!** You've completed the quick tour.

---

## Common First-Time Questions

### Q: The dashboard won't open
**A**: Ensure you have Tableau 2025.1 or later. Download from [tableau.com](https://www.tableau.com)

### Q: I see "Data Source Error"
**A**: This is rare with `.twbx` files. Try:
1. Re-download the file
2. Extract to a folder without special characters in path
3. Right-click → Properties → Unblock (Windows)

### Q: How do I filter by month?
**A**: Use the "Select month" dropdown in the top-right corner

### Q: Can I export the data?
**A**: Yes! Right-click any visualization → View Data → Export All

### Q: The map doesn't show
**A**: Ensure you have internet connection (uses Mapbox tiles)

---

## Key Features to Explore

### Interactive Elements
- 📊 **KPI Cards**: Show current value + month-over-month change
- 🗺️ **Geographic Map**: Hover for country-level details
- 📈 **Trend Charts**: Compare months over time
- 🎯 **Manager Filter**: Drill down to team performance
- 👥 **Agent Details**: Individual contributor metrics

### What Each Dashboard Answers

**Overview Dashboard**:
- How much revenue did we generate?
- Which sectors/products perform best?
- Where are we geographically strong?
- What's our monthly trend?

**Manager Performance Dashboard**:
- How is this manager's team performing?
- What's the average deal size?
- How quickly are deals closing?
- Who are the top-performing agents?
- Is pipeline generation healthy?

---

## Your First Analysis

Try this simple exercise:

### Exercise: Find the Best Performing Manager

1. Open "Manager Performance" dashboard
2. Set month to "December"
3. Click through each manager using the dropdown
4. Note each manager's total sales:
   - Cara Losch: €___
   - Celia Rouche: €___
   - Dustin Brinkmann: €___
   - Melvin Marxen: €___
   - Rocco Neubert: €___
   - Summer Sewald: €202,920

5. Identify:
   - **Top Manager**: [Fill in]
   - **Top Agent overall**: [Fill in]
   - **Fastest sales cycle**: [Fill in]

**Bonus**: Use the "Sales by All Teams" chart for quick ranking!

---

## Next Steps

### For Analysts
1. Read the [USER_GUIDE.md](docs/USER_GUIDE.md) for detailed usage
2. Review [METRICS_GUIDE.md](docs/METRICS_GUIDE.md) to understand calculations
3. Explore the [DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md) for data schema

### For Developers
1. Review [PROJECT_STRUCTURE.md](docs/PROJECT_STRUCTURE.md)
2. Check [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines
3. Examine calculated fields in Tableau

### For Business Users
1. Bookmark key insights
2. Set up regular review schedule
3. Share findings with your team
4. Export reports as needed

---

## Customization

### Update Data
```bash
1. Navigate to data/ folder
2. Replace CSV files with your own data
3. Maintain same structure and field names
4. Open Tableau → Right-click data source → Refresh
```

### Modify Dashboard
```bash
1. Open .twbx in Tableau Desktop
2. Click "Edit" on any worksheet
3. Modify as needed
4. Save workbook
```

### Change Colors/Formatting
```bash
1. Right-click visualization → Format
2. Adjust colors, fonts, borders
3. Apply changes
```

---

## Performance Tips

- **Large Data**: Consider creating a Tableau extract
- **Slow Loading**: Close unused worksheets
- **Publishing**: Use Tableau Server for web access
- **Mobile**: Design phone layouts for mobile users

---

## Getting Help

### Documentation
- 📖 [User Guide](docs/USER_GUIDE.md) - Comprehensive usage instructions
- 📊 [Metrics Guide](docs/METRICS_GUIDE.md) - Calculation explanations
- 📋 [Data Dictionary](docs/DATA_DICTIONARY.md) - Data schema details

### Community
- 💬 [GitHub Discussions](https://github.com/yourusername/tableau-sales-dashboard/discussions)
- 🐛 [Report Issues](https://github.com/yourusername/tableau-sales-dashboard/issues)
- 📧 Email: your-email@example.com

### External Resources
- [Tableau Documentation](https://help.tableau.com/)
- [Tableau Community](https://community.tableau.com/)
- [Tableau Training](https://www.tableau.com/learn/training)

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Won't open | Check Tableau version (need 2025.1+) |
| No data | Verify .twbx file (includes data) |
| Slow performance | Close other applications, use extract |
| Map not showing | Check internet connection |
| Filters not working | Try refreshing the data source |

---

## What's Next?

Now that you're familiar with the basics:

1. ✅ Explore different time periods
2. ✅ Compare manager performance
3. ✅ Identify trends and patterns
4. ✅ Share insights with your team
5. ✅ Customize for your needs

**Ready to dive deeper?** Check out the [USER_GUIDE.md](docs/USER_GUIDE.md) for advanced features!

---

## Feedback

We'd love to hear from you:
- ⭐ Star the repository if you find it useful
- 🐛 Report bugs or issues
- 💡 Suggest new features
- 📝 Contribute improvements

---

**Happy Analyzing! 📊**

*Last Updated: May 16, 2025*
