<template>
  <div :class="className" ref="stationBar" :style="{height:height,width:width}" />
</template>

<script setup>
import * as echarts from 'echarts'
import { nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const animationDuration = 1500

const props = defineProps({
  className: {
    type: String,
    default: 'chart'
  },
  width: {
    type: String,
    default: '100%'
  },
  height: {
    type: String,
    default: '300px'
  },
  yName: {
    type: String,
    default: ''
  },
  xName: {
    type: String,
    default: '日'
  },
  barColor: {
    type: Array,
    default: () => {
      return ['#75c7f7','#3671e8']
    }
  },
  setting: {
    type: Object,
    default: () => {
      return {seriesName: '充电订单数量', yName: ''}
    }
  },
  chartData: {
    type: Object,
    default: () => {
      return {
        xData: ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '11', '12'],
        yData: [79, 52, 200, 334, 390, 330, 34,79, 52, 123, 334, 34, 56]
      }
    }
  },
})

const stationBar = ref()

const chart = ref(null);

onMounted(()=>{
  nextTick(()=>{
    initChart()
  })
})

onBeforeUnmount(()=>{
  if (!chart.value) {
    return
  }
  chart.value.dispose()
  chart.value = null
})

function initChart() {
  chart.value = echarts.init(stationBar.value)
  chart.value.setOption({
    tooltip: {
      trigger: 'axis',
      axisPointer: { // 坐标轴指示器，坐标轴触发有效
        type: 'shadow' // 默认为直线，可选为：'line' | 'shadow'
      },
      backgroundColor: '#fff',
      borderColor: '#ebeef5',
      borderWidth: 1,
      textStyle: {
        color: '#303133'
      },
      padding: [8, 12]
    },
    grid: {
      top: '15%',
      left: '2%',
      right: '4%',
      bottom: '2%',
      containLabel: true
    },
    xAxis: [{
      name: props.xName,
      type: 'category',
      data: props.chartData.xData,
      axisLabel: {
        color: '#606266'
      },
      axisLine: {
        lineStyle: {
          color: '#ebeef5'
        }
      },
      splitLine: {
        show: true,
        lineStyle: {
          color: '#f5f7fa',
          type: 'dashed'
        }
      }
    }],
    yAxis: [{
      type: 'value',
      name: props.setting.yName,
      position: 'left',
      alignTicks: true,
      axisLabel: {
        color: '#606266'
      },
      axisLine: {
        lineStyle: {
          color: '#ebeef5'
        }
      },
      splitLine: {
        show: true,
        lineStyle: {
          color: '#f5f7fa',
          type: 'dashed'
        }
      }
    }],
    series: [{
      name: props.setting.seriesName,
      type: 'bar',
      stack: 'vistors',
      barWidth: '60%',
      data: props.chartData.yData,
      animationDuration,
      itemStyle: {
        color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
          { offset: 1, color: props.barColor[0] || '#66b1ff' },
          { offset: 0, color: props.barColor[1] || '#409eff' },
        ]),
        borderRadius: [4, 4, 0, 0]
      },
      markLine: {
        data: [{ type: 'average', name: '平均值' }],
        lineStyle: {
          color: '#909399',
          type: 'dashed'
        },
        label: {
          color: '#909399'
        }
      }
    }]
  })
}

watch(()=>props.chartData, (value) => {
  nextTick(() => {
    if (!chart.value) {
      initChart();
      return;
    }
    chart.value.dispose();
    chart.value = null;
    initChart();
  });
})
</script>
