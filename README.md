# 🚖 Uber Ride Analytics Dashboard | Power BI Business Analytics Project

An interactive **Power BI business analytics dashboard** designed to analyze ride-hailing data and generate actionable insights across **bookings, revenue, vehicle performance, customer behavior, cancellations, and locations**.

This project focuses on transforming ride-level transactional data into meaningful business insights using **Power BI, DAX, data modeling, time intelligence, KPI design, and interactive dashboard development**.

---

## 📌 Project Overview

Ride-hailing platforms generate large volumes of transactional data across bookings, customers, vehicles, payments, cancellations, ratings, and locations. Transforming this raw data into meaningful insights is essential for understanding operational performance and supporting data-driven decisions.

This project presents an interactive **six-page Power BI dashboard**, consisting of one landing page and five analytical pages, to explore key business questions related to:

- Booking and operational performance
- Revenue trends and potential revenue loss
- Vehicle-wise performance
- Customer behavior and cancellations
- Geographic and time-based demand patterns

---

## 🎯 Business Objectives

The dashboard is designed to:

- Monitor overall ride-booking and revenue performance
- Identify major revenue drivers and potential loss areas
- Analyze vehicle-wise contribution and ride completion efficiency
- Understand customer behavior and cancellation patterns
- Measure the estimated revenue impact of cancelled rides
- Identify high-demand pickup and drop-off locations
- Analyze peak demand across different days and time slots
- Support data-driven operational and strategic decision-making

---

## 📂 Dataset Overview

The project uses a sample ride-hailing dataset containing approximately **150,000 ride records** and more than **10 features**.

The dataset includes information related to:

- Booking ID and booking status
- Booking value and revenue
- Vehicle type
- Customer ID
- Pickup and drop-off locations
- Ride distance
- Booking date and time
- Payment method
- Customer ratings
- Driver ratings
- Cancellation reasons

The data is analyzed across **monthly and quarterly periods**, vehicle categories, customer segments, locations, payment methods, weekdays, and time slots.

---

## 🧱 Dashboard Architecture

The dashboard consists of **six interactive pages**:

1. **Home** — Landing and navigation page
2. **Overview** — Executive-level business performance
3. **Vehicle** — Vehicle-wise performance analysis
4. **Revenue** — Revenue trends and financial risk analysis
5. **Customer** — Customer behavior and cancellation analysis
6. **Location** — Geographic and time-based demand analysis

Interactive navigation buttons allow seamless movement between dashboard pages.

---

## 📊 Dashboard Pages & Business Analysis

### 1️⃣ Home | Landing Page

**Purpose**

The Home page introduces the Uber Ride Analytics Dashboard and provides a clean navigation interface for accessing all analytical sections.

**Key Features**

- Dashboard introduction and context
- Clean visual design
- Navigation buttons for all analytical pages
- Consistent dashboard branding

**Business Value**

- Improves report navigation and user experience
- Provides clear context before users explore detailed analytics
- Creates a professional entry point for the dashboard

<p align="center">
  <img src="Home.png" alt="Uber Ride Analytics Home Dashboard" width="1000"/>
</p>

---

### 2️⃣ Overview | Executive Performance Analysis

**Business Requirement**

Provide a high-level snapshot of overall ride-booking, revenue, distance, location, and service performance.

**Key KPIs**

- Total Bookings
- Lost Bookings
- Total Revenue
- Total Distance
- Average Distance per Ride

**Analysis Provided**

- Monthly and quarterly booking trends
- Monthly and quarterly revenue trends
- Revenue contribution by vehicle type
- Top pickup location
- Top drop-off location
- Average customer rating
- Average driver rating

**Business Value**

- Provides a consolidated executive view of business performance
- Highlights important trends and operational patterns
- Helps identify potential areas of growth or inefficiency

<p align="center">
  <img src="Overview.png" alt="Uber Ride Analytics Overview Dashboard" width="1000"/>
</p>

---

### 3️⃣ Vehicle | Fleet Performance Analysis

**Business Requirement**

Analyze performance across different vehicle categories to understand revenue contribution, booking volume, and ride completion efficiency.

**Key Metrics**

- Customer count by vehicle type
- Revenue by vehicle type
- Completed bookings
- Revenue contribution percentage
- Ride completion rate
- Ride incomplete rate

**Analysis Provided**

- Identification of the highest revenue-generating vehicle categories
- Comparison of booking performance across vehicle types
- Ride completion and incomplete-rate analysis
- Monthly booking trends using sparklines

**Business Value**

- Supports vehicle-category performance analysis
- Helps identify high-performing and underperforming segments
- Provides insights that could support fleet allocation and pricing decisions

<p align="center">
  <img src="Vehicle.png" alt="Uber Vehicle Performance Dashboard" width="1000"/>
</p>

---

### 4️⃣ Revenue | Financial Performance Analysis

**Business Requirement**

Analyze revenue trends, payment behavior, customer contribution, and potential revenue loss.

**Key Analysis**

- Monthly and quarterly revenue trends
- Revenue by vehicle type
- Revenue by payment method
- Revenue contribution by top customers

**Efficiency & Risk Metrics**

- Month-on-Month revenue change
- Average revenue per booking
- Revenue per kilometer
- Estimated lost revenue

**Business Value**

- Identifies high-performing revenue segments
- Highlights potential revenue leakage
- Reveals customer and payment-method contribution patterns
- Supports financial performance analysis and planning

<p align="center">
  <img src="Revenue.png" alt="Uber Revenue Analysis Dashboard" width="1000"/>
</p>

---

### 5️⃣ Customer | Customer Behavior & Cancellation Analysis

**Business Requirement**

Understand customer behavior, repeat usage, cancellation patterns, and the potential financial impact of cancelled bookings.

**Customer Segmentation**

- First-time customers
- Returning customers
- Regular customers

**Key Metrics**

- Customer cancellation rate
- Customer cancellation count
- Customer revenue risk percentage
- Estimated revenue impact of customer cancellations

**Analysis Provided**

- Customer trends over time
- Payment-method preferences
- Top customer cancellation reasons
- Detailed customer-level booking analysis
- Estimated revenue impact of cancelled rides

**Business Value**

- Supports customer retention analysis
- Helps identify cancellation patterns
- Highlights customers and behaviors associated with potential revenue risk
- Provides insights for improving the overall customer experience

<p align="center">
  <img src="Customer.png" alt="Uber Customer Analysis Dashboard" width="1000"/>
</p>

---

### 6️⃣ Location | Geographic & Demand Analysis

**Business Requirement**

Analyze geographic activity, travel distance, and time-based demand patterns.

**Key Analysis**

- Total distance by vehicle type
- Distance covered across locations
- High-activity areas
- Peak demand time slots
- Day-wise and time-slot heatmap analysis
- Monthly and quarterly distance trends

**Business Value**

- Helps identify areas with higher ride activity
- Supports driver-allocation analysis
- Reveals peak-demand periods
- Provides insights that could support operational planning and dynamic pricing strategies

<p align="center">
  <img src="Location.png" alt="Uber Location and Demand Analysis Dashboard" width="1000"/>
</p>

---

## 📈 Key Dashboard KPIs

| KPI | Value |
|---|---:|
| Total Bookings | 93K |
| Lost Bookings | 57K |
| Total Revenue | 52M |
| Total Distance | 2.51M |
| Average Distance per Ride | 24.64 |
| Average Customer Rating | 4.40 |
| Average Driver Rating | 4.23 |

> KPI values shown above are based on the sample dataset and may change depending on dashboard filters and selected vehicle categories.

---

## 💡 Key Business Insights

Based on the dashboard analysis:

- **Auto** generated the highest revenue contribution among the analyzed vehicle categories.
- **UPI** was the leading payment method by total revenue.
- Average customer and driver ratings remained above **4.0**, indicating positive overall service ratings within the sample dataset.
- Different vehicle categories showed significant variation in booking volume, revenue contribution, and ride completion.
- Certain weekdays and time slots experienced higher ride activity than others.
- Cancellation analysis revealed measurable potential revenue loss.
- Geographic analysis highlighted high-activity pickup and drop-off areas.
- Customer-level analysis helped identify repeat usage, cancellation behavior, and potential revenue risk.

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** — Dashboard development and interactive data visualization
- **DAX (Data Analysis Expressions)** — KPI calculations and business measures
- **Power Query** — Data preparation and transformation
- **Data Modeling** — Table relationships and analytical model design
- **Time Intelligence** — Monthly and quarterly trend analysis
- **Data Visualization** — Interactive charts, KPI cards, heatmaps, tables, and sparklines
- **Dashboard UX Design** — Navigation, layout, and visual consistency

---

## 📂 Project Structure

```text
Uber-Ride-Analytics-PowerBI/
│
├── Uber.pbix
├── Home.png
├── Overview.png
├── Vehicle.png
├── Revenue.png
├── Customer.png
├── Location.png
├── Uber Power BI Dashboard Insight Report.docx
└── README.md
```

---

## 📈 Potential Business Applications

This dashboard demonstrates how ride-hailing data analytics could help stakeholders:

- Monitor overall booking and revenue performance
- Identify high-performing vehicle categories
- Understand customer behavior and repeat usage
- Analyze cancellation patterns and potential revenue loss
- Identify high-demand locations and time slots
- Support fleet allocation and operational planning
- Make informed, data-driven business decisions

---

## 📚 Key Learnings

Through this project, the following Power BI and business analytics concepts were explored:

- Multi-page Power BI dashboard development
- Translating business requirements into analytical views
- KPI development using DAX
- Data modeling and table relationships
- Time-intelligence analysis
- Customer segmentation
- Cancellation and revenue-risk analysis
- Geographic and time-based demand analysis
- Data storytelling through interactive dashboards
- Dashboard navigation and UX design

---

## 🚀 Future Enhancements

Potential improvements include:

- Real-time or near-real-time data integration
- Predictive demand forecasting
- Customer churn prediction
- Cancellation-risk prediction
- Driver performance analytics
- Dynamic pricing analysis
- Advanced geographic mapping
- AI-assisted business insights

---

## 👤 Author

**Sanika Khandelwal**

B.Tech — Artificial Intelligence & Data Science  
Focused on **Data Analytics, Machine Learning, Python, SQL, and Power BI**

📌 GitHub:  
https://github.com/Sanikaaa27

📌 Project Repository:  
https://github.com/Sanikaaa27/Uber-Ride-Analytics-PowerBI

---

## 📎 Note & Attribution

This project is intended for **learning, portfolio, and demonstration purposes** and uses a sample dataset containing approximately **150,000 ride records** and more than **10 features**.

The dashboard is based on and adapted from the **Uber Power BI Project by parlhad**. It was used as a foundation for hands-on learning and portfolio development involving Power BI, DAX, data modeling, business analytics, and dashboard design.

**Original project repository:**  
https://github.com/parlhad/Uber_Power-BI_Project

---

⭐ If you found this project useful, consider starring the repository.