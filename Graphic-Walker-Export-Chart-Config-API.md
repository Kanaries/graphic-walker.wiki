Graphic Walker now does not provide a direct callback to export the view status when changing, it will be supported in version 0.5.0.

Now, in version 4.x, it provides a ref which allows you to get the store inside graphic-walker. You can pass a ref variable to its to get the store and then use all internal API on it.

## Example of export chart config
```tsx
// in a react functional component:
const gw = useRef<IGlobalStore | null>(null);

function exportChartConfigs () {
  let chartConfigList = [];
  if (gw.current) {
    chartConfigList = gw.current.vizStore.exportViewSpec();
  }
  return chartConfigList;
}


return <div>
  <button onClick={exportChartConfigs}>Export Charts</button>
  <GraphicWalker storeRef={gw} />
</div>
```

Or Play with a live demo in [Code Sandbox](https://codesandbox.io/p/sandbox/beautiful-wave-3slqnf)