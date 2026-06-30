# Task 1 - Lounge Eligibility Analysis

---

## 📖 Project Overview

This project is the first task of the **British Airways Data Science Job Simulation** hosted on **Forage**.

The objective of this task was to develop a scalable and reusable **Lounge Eligibility Lookup Table** that helps British Airways estimate future airport lounge demand.

Rather than relying on specific flight numbers or aircraft types, the solution uses generalized flight categories and logical business assumptions that can easily adapt to future flight schedules.

---

# 🎯 Business Problem

Lounge access is an important part of the premium travel experience offered by British Airways.

As the airline plans future operations at **London Heathrow Terminal 3**, it needs a way to estimate how many passengers are likely to be eligible for each lounge type.

Since future flight schedules are uncertain, British Airways required a flexible model that could estimate lounge demand without depending on exact aircraft or flight information.

The final solution needed to be reusable, scalable, and simple enough for business planning purposes.

---

# 📌 Objective

The primary objectives of this task were to:

- Understand the provided flight schedule dataset.
- Group flights into meaningful business categories.
- Analyze passenger seating capacity.
- Estimate lounge eligibility for different passenger tiers.
- Build a reusable lookup table.
- Provide business justification for all assumptions.

---

# 📂 Dataset Description

The dataset contains the British Airways summer flight schedule.

Each row represents a scheduled flight and includes information such as:

- Flight Date
- Flight Time
- Time of Day
- Airline Code
- Flight Number
- Departure Airport
- Arrival Airport
- Arrival Country
- Arrival Region
- Route Type (Short-Haul / Long-Haul)
- Aircraft Type
- First Class Seats
- Business Class Seats
- Economy Seats
- Tier 1 Eligible Passengers
- Tier 2 Eligible Passengers
- Tier 3 Eligible Passengers

---

# 🔍 Understanding Lounge Eligibility

British Airways classifies lounge access into three customer tiers:

| Tier | Lounge |
|-------|---------|
| Tier 1 | Concorde Room *(Hypothetical for Terminal 3)* |
| Tier 2 | First Lounge |
| Tier 3 | Club Lounge |

> **Note:** While Terminal 3 currently does not have a Concorde Room, Tier 1 estimates were treated as a hypothetical scenario to support future planning, as instructed in the simulation.

---

# 🧠 Methodology

Instead of analyzing every flight individually, a generalized approach was developed.

Flights were grouped using two business attributes:

- **Route Type**
  - Short-Haul
  - Long-Haul

- **Time of Day**
  - Morning
  - Lunchtime
  - Afternoon
  - Evening

This resulted in eight reusable flight categories.

---

# 📊 Flight Categories

| Group |
|--------|
| Short-Haul Morning |
| Short-Haul Lunchtime |
| Short-Haul Afternoon |
| Short-Haul Evening |
| Long-Haul Morning |
| Long-Haul Lunchtime |
| Long-Haul Afternoon |
| Long-Haul Evening |

---

# 📈 Analysis Performed

Using Microsoft Excel, the following analyses were performed:

## 1. Flight Count Analysis

The total number of flights was calculated for each group using Excel formulas.

This helped understand how flights were distributed across different categories.

---

## 2. Average Seat Capacity

The average number of:

- First Class Seats
- Business Class Seats
- Economy Seats

was calculated for every flight group.

This provided an estimate of premium and economy seating capacity.

---

## 3. Average Eligible Passengers

The average number of eligible passengers for:

- Tier 1
- Tier 2
- Tier 3

was calculated using historical schedule data.

---

## 4. Lounge Eligibility Percentage

Average eligibility percentages were estimated for each lounge tier based on the analyzed passenger distribution.

These percentages formed the basis of the final lookup table.

---

# 📋 Final Lookup Table

The final deliverable was a reusable lookup table containing:

- Flight Group
- Example Destinations
- Tier 1 Eligibility %
- Tier 2 Eligibility %
- Tier 3 Eligibility %
- Business Notes

The lookup table allows British Airways to estimate lounge demand for future schedules without requiring exact flight information.

---

# 💼 Business Assumptions

Several practical assumptions were made while building the model:

- Flights with similar route types generally have similar passenger profiles.
- Long-haul flights are more likely to carry premium passengers.
- Short-haul flights generally have lower premium demand.
- Time of day has a smaller impact than route type but helps create more meaningful operational groupings.
- The lookup table is intended for planning purposes rather than exact passenger prediction.

---

# ✅ Business Justification

The selected grouping strategy provides several advantages:

- Easy to understand.
- Easy to maintain.
- Scalable to future schedules.
- Independent of aircraft changes.
- Independent of specific flight numbers.
- Suitable for strategic airport planning.

---

# 📊 Tools Used

- Microsoft Excel
- COUNTIFS()
- AVERAGEIFS()
- Business Analytics

---

# 🎯 Skills Demonstrated

Throughout this project, the following skills were applied:

## Business Skills

- Business Problem Understanding
- Strategic Thinking
- Business Analytics
- Decision Making
- Assumption Building

---

## Technical Skills

- Microsoft Excel
- Data Analysis
- Lookup Table Design
- Data Aggregation
- Data Interpretation

---

# 📚 Key Learnings

This task demonstrated that business analytics is not always about building complex predictive models.

Simple analytical techniques combined with logical business assumptions can provide valuable insights that support strategic decision-making.

It also reinforced the importance of designing scalable analytical solutions that remain useful even when future operational data is uncertain.

---

# 🏁 Conclusion

This project successfully developed a scalable lounge eligibility model that can assist British Airways in estimating future lounge demand.

By combining historical flight schedule analysis with practical business assumptions, the final lookup table provides a flexible planning tool that can adapt to future schedules without relying on specific flight details.

The project highlights how data analysis can support real-world operational planning and business decision-making within the aviation industry.

---
