## Customize Visualization Theme
It is very common for products embedding graphic walker to use their own visualization designs: including color schemes, mark size, axis config, and value format.

Graphic Walker is built based on [vega](https://github.com/vega/vega) / [vega-lite](https://github.com/vega/vega-lite), so you can use vega-lite Top-level config to customize visualizations' theme, which is basically how we build a built-in theme for graphic-walker.

> customized theme has been supported since version 0.4.8, try to upgrade your pygwaler to latest: yarn install @kanaries/graphic-walker@0.4.x

One key difference in structure is that graphic-walker requires you to consider visualizations' behavior in both light theme and dark theme. You need to implement an object with 

```ts
interface ThemeProps {
  dark: any; // vega-lite top-level specification for dark theme
  light: any; // vega-lite top-level specification for dark theme
}
```

Once you have a theme config, you can pass it into graphic-walker with
```tsx
const themeConfig = {
  light: {...},
  dark: {...}
}
<GraphicWalker
  themeConfig={themeConfig}
/>
```

Graphic Walker will choose the light/dark based on user's system setting. If you want to control the theme instead of use the system setting, you can add 'dark' props to graphic walker

```tsx
const themeConfig = {
  light: {...},
  dark: {...}
}
<GraphicWalker
  themeConfig={themeConfig}
  theme="dark"
/>
```
If you want to preview how your theme looks like, here is a [vega-lite theme designer](https://kanaries.net/app/theme-designer/) where you can paste your theme config json to have a preview. **Remember to only paste dark or light config at a time.**

Here is an example customized theme for graphic walker designed by [Zeabur](https://zeabur.com):
```json
{
    "light": {
        "area": { "fill": "#590DF5" },
        "bar": { "fill": "#590DF5" },
        "circle": { "fill": "#590DF5" },
        "line": { "stroke": "#590DF5" },
        "point": { "stroke": "#590DF5" },
        "rect": { "fill": "#590DF5" },
        "tick": { "stroke": "#590DF5" },
        "boxplot": { "fill": "#590DF5" },
        "errorbar": { "stroke": "#590DF5" },
        "errorband": { "fill": "#590DF5" },
        "arc": { "fill": "#590DF5" },
        "background": "transparent",
        "range": {
            "category": [
                "#590DF5",
                "#9E00A8",
                "#EB5428",
                "#D1A800",
                "#22D180",
                "#0073A8"
            ],
            "diverging": [
                "#7b3294",
                "#c2a5cf",
                "#f7f7f7",
                "#a6dba0",
                "#008837"
            ],
            "heatmap": [
                "#000000",
                "#7b3294",
                "#c2a5cf",
                "#f7f7f7",
                "#a6dba0",
                "#008837"
            ],
            "ramp": [
                "#EBCCFF",
                "#CCB0FF",
                "#AE95FF",
                "#907BFF",
                "#7262FD",
                "#5349E0",
                "#2F32C3",
                "#001BA7",
                "#00068C"
            ]
        },
        "scale": {
            "continuous": {
                "range": [
                    "#f7fbff",
                    "#08306b"
                ]
            }
        }
    },
    "dark": {
        "background": "transparent",
        "header": {
            "titleColor": "#d1d5db",
            "labelColor": "#d1d5db"
        },
        "axis": {
            "gridColor": "#666",
            "domainColor": "#d1d5db",
            "tickColor": "#d1d5db",
            "labelColor": "#d1d5db",
            "titleColor": "#d1d5db"
        },
        "legend": {
            "labelColor": "#d1d5db",
            "titleColor": "#d1d5db"
        },
        "view": { "stroke": "#666" },
        "area": { "fill": "#590DF5" },
        "bar": { "fill": "#590DF5" },
        "circle": { "fill": "#590DF5" },
        "line": { "stroke": "#590DF5" },
        "point": { "stroke": "#590DF5" },
        "rect": { "fill": "#590DF5" },
        "tick": { "stroke": "#590DF5" },
        "boxplot": { "fill": "#590DF5" },
        "errorbar": { "stroke": "#590DF5" },
        "errorband": { "fill": "#590DF5" },
        "arc": { "fill": "#590DF5" },
        "range": {
            "category": [
                "#5B8FF9",
                "#61DDAA",
                "#65789B",
                "#F6BD16",
                "#7262FD",
                "#78D3F8",
                "#9661BC",
                "#F6903D",
                "#008685",
                "#F08BB4"
            ],
            "diverging": [
                "#7b3294",
                "#c2a5cf",
                "#f7f7f7",
                "#a6dba0",
                "#008837"
            ],
            "heatmap": [
                "#000000",
                "#7b3294",
                "#c2a5cf",
                "#f7f7f7",
                "#a6dba0",
                "#008837"
            ],
            "ramp": [
                "#EBCCFF",
                "#CCB0FF",
                "#AE95FF",
                "#907BFF",
                "#7262FD",
                "#5349E0",
                "#2F32C3",
                "#001BA7",
                "#00068C"
            ]
        },
        "scale": {
            "continuous": {
                "range": [
                    "#f7fbff",
                    "#08306b"
                ]
            }
        }
    }
}
```

## Customize UI components

Now, Graphic Walker does not provide an official UI customization solution yet. But since it is built based on tailwindCSS, you can customize it with [tailwind's theme solution](https://tailwindcss.com/docs/theme)
WIP...