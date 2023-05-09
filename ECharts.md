
### 多Y轴示例
多Y轴，多分段示例
~~~JavaScript
const colors = ['#5470C6', '#91CC75', '#EE6666'];
option = {
  color: colors,
  tooltip: {
    trigger: 'axis',
    axisPointer: {
      type: 'cross'
    }
  },
  grid: {
    left: '20%'
  },
  toolbox: {
    feature: {
      dataView: { show: true, readOnly: false },
      restore: { show: true },
      saveAsImage: { show: true }
    }
  },
  legend: {
    data: ['Evaporation', 'Precipitation', 'Temperature']
  },
  xAxis: [
    {
      type: 'category',
      axisTick: {
        alignWithLabel: true
      },
      // prettier-ignore
      data: ['Y11', 'Y12', 'Y13', 'Y14', '', 'Y21', 'Y22', 'Y23', 'Y24', '', 'Y31', 'Y32', 'Y33', 'Y34']
    }
  ],
  yAxis: [
    {
      type: 'value',
      name: 'Evap',
      position: 'left',
      alignTicks: true,
      offset: 50,
      axisLine: {
        show: true,
        lineStyle: {
          color: colors[0],
          fontSize: 8
        }
      }
    },
    {
      type: 'value',
      name: 'Prec',
      position: 'left',
      alignTicks: true,
      offset: 100,
      axisLine: {
        show: true,
        lineStyle: {
          color: colors[1],
          fontSize: 6
        }
      }
    },
    {
      type: 'value',
      name: '温度',
      position: 'left',
      alignTicks: true,
      axisLine: {
        show: true,
        lineStyle: {
          color: colors[2]
        }
      },
      axisLabel: {
        formatter: '{value} °C'
      }
    }
  ],
  series: [
    {
      name: 'Evaporation',
      type: 'line',
        yAxisIndex: 0,
      data: [
        2.0, 4.9, 7.0, 23.2, '--', 25.6, 76.7, 135.6, 162.2, '--', 32.6, 20.0, 6.4, 3.3
      ]
    },
    {
      name: 'Precipitation',
      type: 'line',
      yAxisIndex: 1,
      data: [
        2.6, 5.9, 9.0, 26.4, '--', 28.7, 70.7, 175.6, 182.2, '--', 48.7, 18.8, 6.0, 2.3
      ]
    },
    {
      name: 'Temperature',
      type: 'line',
      yAxisIndex: 2,
      data: [2.0, 2.2, 3.3, 4.5, '--', 6.3, 10.2, 20.3, 23.4, '--', 23.0, 16.5, 12.0, 6.2]
    }
  ]
};
~~~

![echarts](https://user-images.githubusercontent.com/6821171/237061632-01245bec-45d3-43be-abe5-c32477f83a14.png)
