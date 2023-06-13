Weather Balloon's display relies heavily on two main components (the ones that re-appear most often):

1. **Weather Summary**
2. **Weather Grid**

<img src="https://i.ibb.co/Mfb2JcQ/summary.png" width="70%" />

<pre>

</pre>

<img src="https://i.ibb.co/2hLrHLj/grid.png" width="70%" />

<pre>

</pre>

**The summary** is a dynamic component that receives a **conditions** property, which comes with numerous values, including:
1. Temperature
2. Short forecast
3. isDaytime
4. Chance of Precipitation
5. Wind Speed

The grid is semi-intelligent, in that it rearranges the tiles when the last row doesn't have as many tiles as the previous.
<pre>
</pre>
<img src="https://i.ibb.co/xqtC4NQ/resptiles.png" width="70%" />
