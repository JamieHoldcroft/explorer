# Explorer 🌍

Explorer is a lightweight, interactive web application for tracking countries you've visited, mapping out future travel plans, and visualising your global footprint. 

I created this initially as a quick project during my exchange semester at TUM in Munich, Germany. Traveling around Europe meant my list of visited and planned destinations was growing rapidly, and I wanted a visually clean, private way to map it all out without relying on heavy third-party apps or creating another subscription-based account. 

## Explorer Preview

<p float="left">
  <img src="explorer_images/Explorer%201.png" width="99%" />
  <img src="explorer_images/Explorer%202.png" width="49%" />
  <img src="explorer_images/Explorer%203.png" width="49%" />
</p>

## Features

* **Multiple Map Projections:** Switch seamlessly between a 3D interactive globe, a continuous cylinder map, and a fixed standard map depending on your preference.
* **Custom Status Tracking:** Tag countries as *Visited*, *Planning*, or *Wishlist*. 
* **Live Statistics:** Automatically calculates the percentage of the world you've explored based on a 241-destinations index.
* **Completely Client-Side:** All travel data, custom color preferences, and settings are saved securely in your browser's `localStorage`. This just means no databases, no tracking, no sign-ups.
* **Theming and Customisation:** Includes built-in dark and light modes. Users can also customise the specific hex colors for each of their tracking tags.
* **Satellite Overlay:** Toggleable global satellite imagery mapped directly onto the D3 projections.
* **Quick Search & Directory:** Search for specific countries or view a categorised list of your tagged destinations, with smooth panning and zooming to the selected location.

## Tech Stack

This was built without a build step or heavy framework to keep it fast and simple:
* **HTML/CSS/Vanilla JavaScript**
* **[D3.js](https://d3js.org/)** (v7.8.5) for rendering the map paths, geographic projections, and handling the zoom/pan mechanics.
* **[TopoJSON](https://github.com/topojson/topojson)** (v3.0.2) for lightweight geographical data parsing.
* **World Atlas Data** via jsDelivr CDN.

## Running Locally

Because Explorer has no backend and requires no build tools, running it locally is extremely straightforward.

1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/explorer.git](https://github.com/yourusername/explorer.git)

2. Navigate to the project directory: ```cd explorer```


3. Open explorer.html in your browser.