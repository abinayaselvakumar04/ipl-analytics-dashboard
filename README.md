Overview

This repository contains a Power BI report that consolidates ball-by-ball and match-level IPL data into a single interactive dashboard. It is designed to help analysts, fans, and cricket enthusiasts explore team and player performance, understand scoring patterns across different phases of play, and track how run production has evolved across seasons.

Key Metrics Tracked


Sum of Runs – Total runs scored across all matches in the dataset
Sum of Fours – Total number of boundary fours hit
Sum of Sixes – Total number of sixes hit
Average of Striker – Average runs scored per striker across matches
Sum of Runs by Batsman – Top run-scorers ranked in descending order
Sum of Wickets by Bowler – Top wicket-takers ranked in descending order
Sum of Runs by Phase – Run distribution across Powerplay, Middle Overs, and Death Overs
Sum of Runs by Season – Year-wise trend of total runs scored from 2008 to 2017


Dashboard Features


Team selection panel listing all IPL franchises with logos for quick navigation
Interactive slicers for Batting Team, Season Range, and Venue to filter the entire report
Bar chart visualization of top-performing batsmen by total runs
Horizontal bar chart of leading wicket-takers among bowlers
Pie chart breakdown of run distribution across match phases
Area chart tracking season-wise run trends over a ten-year period


Data Fields Used

FieldDescriptionBatsmanName of the batsman facing the deliveryBowlerName of the bowler delivering the ballBatTeamBatting team for the deliveryBowlTeamBowling team for the deliveryRunsRuns scored on the deliveryIsFourIndicator for a boundary fourIsSixIndicator for a sixWicketIndicator for a dismissal on the deliveryPhaseMatch phase classification (Powerplay, Middle Overs, Death Overs)SeasonYear of the IPL seasonVenueStadium where the match was played

Tools Used


Power BI Desktop – Report design and DAX-based calculations
Power Query – Data cleaning and transformation
DAX – Measures for aggregated run, wicket, and average calculations


How to Use


Clone or download this repository.
Open the .pbix file in Power BI Desktop.
Refresh the data source if connected to a live dataset.
Use the team panel or slicers (Batting Team, Season, Venue) to filter the report.
Hover over visuals for tooltips with detailed breakdowns.


Potential Future Enhancements


Add head-to-head team comparison analysis
Include venue-wise performance and pitch behavior insights
Incorporate player-of-the-match and award-based analytics
Extend the dataset to include seasons beyond 2017


License

This project is intended for educational and portfolio demonstration purposes.

Author

Prepared as part of a data analytics portfolio project focused on sports business intelligence reporting.
