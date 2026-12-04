# 🏨Hotel Bookings Insights Dashboard | Power BI

## 📌Project Overview

This project analyzes hotel booking data using Microsoft Power BI to explore booking trends, customer behavior, cancellation patterns, and revenue-related metrics.

The interactive dashboard provides key performance indicators (KPIs), visualizations, and slicers to help users understand hotel booking performance across different years, hotel types, countries, and market segments.

## 🎯Objectives

- Analyze hotel booking trends over time.

- Identify the countries generating the highest number of bookings.

- Understand booking cancellation patterns.

- Compare cancellation rates between City Hotels and Resort Hotels.

- Explore booking distribution across market segments.

- Build an interactive dashboard for data-driven analysis.

## 🗒️Dataset

- hotel
- is-cancelled
- lead_time
- arrival_date_year
- arrival_date_month
- arrival_date_week_number
- arrival_date_day_of_month
- stays_in_weekend_nights
- stays_in_week_nights
- adults
- children
- babies
- meal
- country
- market_segment
- distribution_channel
- is_repeated_guest
- previous_cancellations
- previous_bookings_not_cancelled
- reserved_room_type
- assigned_room_type
- booking_changes
- deposit_type
- agent
- company
- days_in_waiting_list
- customer_type
- adr
- required_car_parking_spaces
- total_of_special_requests
- reservation_status
- reservation_status_date

## 🧹Data Cleaning & Preparation

Data cleaning and preparation were performed using Power Query to improve data quality and prepare the hotel booking dataset for analysis.

The main cleaning steps included:

1. Removed Duplicates: Removed duplicate records from the dataset.

2. Promoted Column Headers: Ensured that the first row was used as the column headers.

3. Created Arrival Date: Combined "arrival_date_year", "arrival_date_month", and "arrival_date_day_of_month" into a single "arrival_date" column.

4. Standardized Boolean Values: Converted the numeric values in "is_canceled" from "0" and "1" into "No" and "Yes".

5. Reviewed Numeric Columns: Checked columns containing numeric values, including "lead_time", "previous_cancellations", "previous_bookings_not_canceled", and "days_in_waiting_list".

6. Reviewed Missing Values: Identified columns containing NULL values, including "company", and examined their data types before deciding how to handle them.

7. Verified Data Types: Reviewed column data types to ensure that numeric, text, and date fields were suitable for analysis.

## 🔎Analysis Questions

This project aims to answer the following questions:

- How do hotel bookings change over time?

- Which countries generate the highest number of bookings?

- What is the overall booking cancellation rate?

- How do cancellation rates vary by hotel type and deposit type?

- Which market segments generate the most bookings?

- What is the average lead time between booking and arrival?

- What is the average daily rate (ADR)?

- Key Performance Indicators (KPIs)

The dashboard includes four KPIs:

- Total Bookings: Total number of hotel bookings.

- Average Lead Time: Average number of days between booking and arrival.

- Cancellation Rate: Percentage of bookings that were canceled.

- Average ADR: Average daily rate of hotel bookings.

## 📈 Dashboard Visualizations

1. Bookings Over Time

A line chart showing booking trends across the years 2015, 2016, and 2017.

2. Top 10 Countries by Bookings

A horizontal bar chart identifying the ten countries with the highest number of hotel bookings.

3. Cancellation Rate by Hotel & Deposit Type

A clustered column chart comparing cancellation rates between City Hotels and Resort Hotels across different deposit types:

No Deposit

Non Refund

Refundable

4. Total Bookings by Market Segment

A donut chart showing the distribution of hotel bookings across different market segments, including:

Online TA

Offline TA/TO

Direct

Groups

Corporate

Complementary

Aviation

## Dashboard Preview

![Hotel Analytics Dashboard](Hotel_Dashboard.png)

## 🎛️Interactive Slicers

The dashboard includes three slicers:

- Hotel: Filter bookings by City Hotel or Resort Hotel.

- Arrival Date: Explore bookings by arrival date and period.

- Cancellation Status: Filter between canceled and non-canceled bookings.

These slicers allow users to interact with the dashboard and explore how booking patterns and cancellation rates change across different selections.

## 🛠️Tools

- Microsoft Power BI — Dashboard creation and data visualization.

- Power Query — Data cleaning and transformation.

- DAX — Creating measures and calculating KPIs.

- Data Analytics — Exploring booking trends and customer behavior.

## 💡Key Insights

The dashboard helps users explore:

- Changes in booking activity across different years.

- Countries with the highest booking volumes.

- Cancellation patterns across hotel types and deposit policies.

- The contribution of different market segments to total bookings.

- The relationship between booking lead time and hotel booking behavior.

## 🚀Conclusion

This project demonstrates how Microsoft Power BI can transform hotel booking data into an interactive dashboard. By combining KPIs, charts, and slicers, it provides a clear overview of booking performance, cancellation behavior, and market segment distribution.

## 📚Dataset & License

Dataset Source: [Hotel Booking Demand – Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)

Please refer to the original dataset page for licensing and usage terms.

## 👨‍💻Author

anis-mo
