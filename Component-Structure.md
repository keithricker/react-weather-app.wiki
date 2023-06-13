Weather Balloon's display relies heavily on two main components (the ones that re-appear most often):

1. **Weather Summary**
2. **Weather Grid**

<img src="https://i.ibb.co/Mfb2JcQ/summary.png" width="50%" />

<pre>

</pre>

<img src="https://i.ibb.co/2hLrHLj/grid.png" width="50%" />

<pre>

</pre>

**The summary** is a dynamic component that receives a **conditions** property, which comes with numerous values, including:
1. Temperature
2. Short forecast
3. isDaytime
4. Chance of Precipitation
5. Wind Speed

The **short forecast** and **isDaytime** props are used to match up with a relevant weather graphic in the `/utils/weather-icons.ts` file.
 
<img src="https://www.amcharts.com/wp-content/themes/amcharts4/css/img/icons/weather/animated/day.svg" width="100px" />

These are open source svg graphics available through [amcharts](https://www.amcharts.com/). The weather properties are then arranged in a three-column grid (using the weather grid component).

<img src="https://i.ibb.co/FYHxjgs/conditions1.png" width="55%" />

The grid is semi-intelligent, in that it rearranges the tiles when the last row doesn't have as many tiles as the previous.

<img src="https://i.ibb.co/MCXBpyb/gridgap.png" width="70%" /> 
<br />

Most all of the css for the grid is done using **flexbox**. And that along with most styling definitions live in **App.css** in the root of the **/src** folder. SASS-like syntax for nesting of style definitions is available through **post-css** and **post-css nesting** packages.

