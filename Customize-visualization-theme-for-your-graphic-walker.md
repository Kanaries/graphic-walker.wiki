It is very common for products embedding graphic walker to use their own visualization designs: including color schemes, mark size, axis config, and value format.

Graphic Walker is built based on [vega](https://github.com/vega/vega) / [vega-lite](https://github.com/vega/vega-lite), so you can use vega-lite Top-level config to customize visualizations' theme, which is basically how we build a built-in theme for graphic-walker.

One key difference in structure is that graphic-walker requires you to consider visualizations' behavior in both light theme and dark theme. You need to implement an object with 