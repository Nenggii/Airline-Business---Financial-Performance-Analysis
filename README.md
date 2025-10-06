# Airline Business & Financial Performance Analysis

## Project Overview ✈️

This project serves as a comprehensive business intelligence and financial performance analysis for a startup airline operating out of the Chicago, Illinois area. The goal was to provide data-driven insights to the management team, who lacked dedicated data analytics experience, focusing on profitability, operational efficiency, and key route performance.

The entire analysis was performed using **Pivot Tables and Pivot Charts in Excel** to generate clear, actionable answers to seven core business cases.

---

## Data Model

The analysis utilizes a relational dataset composed of five interlinked Excel files (which were linked within the Excel analysis):

| File Name | Data Focus | Key Fields Used |
| :--- | :--- | :--- |
| **Flights** | Transactional Flight Data | Total Revenue, Total Expenses, Profit, Departure Delay, Date |
| **Routes** | Route Information | RouteID, Distance, ListPrice |
| **Aircraft** | Fleet Details | AircraftType, FuelCostperSeatMile |
| **Airports** | Airport Information | AirportID, AirportName |
| **Cases** | Final Answers/Summary | Contains the Pivot Tables and Charts for each Case. |

---

## Analytical Objectives (Cases 1 - 7)

The project addresses seven distinct business cases, ranging from fleet composition and cost analysis to identifying the most and least profitable routes.

| Case | Business Question & Focus | Analytical Approach |
| :--- | :--- | :--- |
| **Case 1** | **Fleet Composition**: Quantifying flights by aircraft type and identifying the most common aircraft. | Counting flights per `Aircraft Type` and aggregating `Avg Ticket Price` by aircraft. |
| **Case 2** | **Cost & Revenue Metrics**: Calculating the fuel cost per mile and total revenue with tax factored in. | Creating calculated fields/columns based on data in `Aircraft` and `Flights` tables. |
| **Case 3** | **Profitability: Highest Losses**: Identifying the route where the airline is losing the most money (most negative total profit). | Pivot Table analysis of `Sum of Profit` by `RouteID`. |
| **Case 4** | **Profitability: Highest Gains**: Identifying the route that is most profitable for the airline (highest positive total profit). | Pivot Table analysis of `Sum of Profit` by `RouteID`. |
| **Case 5** | **Route Volume**: Determining the total number of flights on a specific route (O'Hare to Los Angeles). | Simple count of flights filtered by `RouteID`. |
| **Case 6** | **Revenue Share**: Identifying the route that accounts for the lowest percentage of the total company revenue. | Pivot Table with `RouteID` and calculating revenue as a **% of Grand Total**. |
| **Case 7** | **Seasonal Demand**: Identifying the most popular month to fly to a specific destination (Fort Lauderdale - FLL). | Counting flights by `Flight Month Name` filtered by the FLL destination. |

---

## Key Insights & Deliverables

* **Financial Clarity**: Established clear metrics for total revenue (including tax) and profit per route.
* **Strategic Route Focus**: Identified **ORD-LAX** as the most profitable route and **ORD-SLC** as the one resulting in the highest losses.
* **Operational Metrics**: Confirmed the **B737** as the most common aircraft and provided the count of flights for targeted routes.

---

## Technical Stack

* **Analysis Tool:** Microsoft Excel
* **Methodology:** Advanced Pivot Tables, Calculated Fields, Conditional Formatting, and comprehensive Pivot Chart visualization.

---

## How to Review the Project

1.  **Open the Excel File**: Open the main analysis workbook (`Airline Data.xlsx`).
2.  **Review the Cases**: All final outputs are clearly organized in the **Cases** sheet (or the one containing the final pivot tables) where the Pivot Tables and supporting charts provide the definitive answer for each of the seven business questions.
