How do we want this to look

This app is for displaying the timetables.

- you need to be able to select a region - Dunedin and Queenstown. 
- you need to be able to select a route while showing the region you are in
- you need to be able to select a service while showing a region and route
- you need to show the timetable in columns for each trip
- colour a yellow but not too bright - this can be tested for the UX part.
- Like to include a map of the selected route
- and if time permits one that shows all the routes
- everything needs to be conditionally rendered in regards to the timetable. 
- it should be responsive for use on a small screen so it is still readable
- show the route on a map when route selected 
- show stops on the map
- timetable data showing




With the updated API routes response.
You make an array out of the trips, that have a day code for today.
Then you make the timetable with the stops from the current trips stops and use the increment to make the time.
The time for each stop will be the trip start time plus the increment that each stop has.
