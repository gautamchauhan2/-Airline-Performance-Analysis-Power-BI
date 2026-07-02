✈️ Airline Performance Analysis using Power BI

An end-to-end Power BI project analyzing airline operations — flight scheduling, passenger management, and ticket bookings — to uncover insights that support operational efficiency and strategic decision-making.

Show Image

📌 Project Overview

The airline industry generates large volumes of operational data daily. This project streamlines and analyzes that data using Power BI — covering the full pipeline from raw CSVs to a published, interactive dashboard with row-level security and scheduled refresh.

🗂️ Datasets

DatasetColumnsFlight_InformationFlightID, FlightNumber, Airline, Destination, StatusPassenger_InformationPassengerID, FlightID, SeatNumberTicket_InformationTicketID, FlightID, BookingStatus

🎯 Objective

Transform, model, and visualize airline data to generate insights into flight operations, passenger management, and ticketing — culminating in a comprehensive Power BI dashboard.

🔧 What This Project Covers

1. Data Extraction & Transformation (Power Query)


Loaded all 3 datasets from CSV
Removed duplicates, handled missing values, corrected column data types


2. Conditional & Custom Columns


Created a FlightRating column classifying flights as Best (on-time) or To Be Improved


3. Column from Examples & Replace Values


Extracted flight number substrings using Column from Examples
Standardized status text (e.g., "On Time" → "On-Time")


4. Merge Queries & Merge Columns


Merged Flight_Information with Passenger_Information on FlightID
Combined SeatNumber + PassengerID into a unique PassengerKey


5. Data Model & Relationships


Built one-to-many relationships between Flight, Passenger, and Ticket tables


6. DAX Measures

daxPassengersOnFL5011 =
CALCULATE(
    COUNTROWS(Passenger_Information),
    Flight_Information[FlightNumber] = "FL5011"
)

TotalTicketsBooked = COUNTROWS(Ticket_Information)

BestFlights =
FILTER(
    Flight_Information,
    Flight_Information[FlightRating] = "Best"
)

7. Visualizations


Multi-row cards (flights/passengers per airline)
Bar chart — passengers per airline
Donut chart — ticket booking status distribution


8. Advanced Visuals


Decomposition tree — flights by airline → destination
Q&A visual — booking statuses by total tickets


9. Interactive Features


Destination slicer
Bookmarks for saved report views
Drill-through from airline list to airline-specific details


10. Deployment


Published to a Power BI Service workspace (Airline)
Row-Level Security restricting a colleague's view to Airline A only
Scheduled daily refresh at 5:00 PM


🛠️ Tools & Technologies


Power BI Desktop & Power BI Service
Power Query (M)
DAX
CSV data sources
