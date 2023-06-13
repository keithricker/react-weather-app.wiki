### Welcome to the Weather Balloon App Wiki.

To give a brief history of the project, the base concept was originally developed to deliver real-time updates for a firm's clients based on data fetched from APIs. It has been tested in a number of incarnations, and does it's one job: Displaying dynamically-changing data derived from an API in a grid format.

It uses no outside packages or libraries other than development-only tools, and react.

It uses a custom-developed higher order function for adding bootstrap-like responsiveness, including custom classes for breakpoints (also custom), as well as the ability to re-render and change the component's layout based on custom-set (or default) breakpoints.

It makes use of 3 separate AIP endpoints for geolocation and weather data based on location. You can choose from hourly, weekly, or custom timeframe display. Animated weather icons change dynamically based on weather conditions, and time of day. 

Current conditions will automatically be displayed based on the user's location (provided the user allows it).

**Future Roadmap:** A vacation planning app (find out instantly when the weather conditions are favorable at the closest location to where you are. Intelligent trip planning based on forecasted weather conditions. Automatic hotel cancellation when weather reaches a set threshold of intolerability. Sky's the limit.

