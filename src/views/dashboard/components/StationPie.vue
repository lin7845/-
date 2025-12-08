<template>
  <div :class="className" ref="stationPieRef" :style="{height:height,width:width}" />
</template>

<script setup>
import * as echarts from 'echarts'
import { nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'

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
  unit: {
    type: String,
    default: '个'
  },
  pieData: {
    type: Array,
    default: function () {
      return [
        { value: 23, name: "园区仓" },
        { value: 11, name: "盛泽仓" },
        { value: 5, name: "常熟仓" },
        { value: 0, name: "吴江仓" },
        { value: 0, name: "南京仓" },
      ];
    },
  },
})

const chart = ref(null);
const totalCount = ref(0)
const stationPieRef = ref();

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

watch(()=>props.pieData, (value) => {
  nextTick(() => {
    if (!chart.value) {
      return;
    }
    chart.value.dispose();
    chart.value = null;
    initChart();
  });
})

function initChart() {
  chart.value = echarts.init(stationPieRef.value)

  // 计算总值
  let total = 0
  props.pieData.forEach(item => {
    total = total + item.value
  })
  totalCount.value = total

  // 定义默认颜色方案
  const defaultColors = [
    '#409eff', '#67c23a', '#e6a23c', '#f56c6c', 
    '#909399', '#5369f8', '#722ed1', '#fa8c16'
  ]

  // 为数据项分配颜色
  const pieDataWithColors = props.pieData.map((item, index) => ({
    ...item,
    itemStyle: {
      color: item.itemStyle?.color || defaultColors[index % defaultColors.length]
    }
  }))

  chart.value.setOption({
    tooltip: {
      trigger: 'item',
      appendToBody: true,
      formatter: (params) => {
        return params.seriesName + '<br/>' + params.marker + params.data.name + '： <strong>' + params.data.value + '</strong> ' + props.unit
      },
      backgroundColor: '#fff',
      borderColor: '#ebeef5',
      borderWidth: 1,
      textStyle: {
        color: '#303133'
      },
      padding: [8, 12]
    },
    legend: {
      bottom: '0%',
      formatter: (param) => {
        let item = props.pieData.find(c => c.name === param)
        if(!item) return ''
        let rate = !totalCount.value ? 0 : item.value / totalCount.value * 100
        return `{name|${param}}    占比： {percent|${rate.toFixed(1)}%}`
      },
      itemWidth: 12,
      itemGap: 12,
      textStyle: {
        color: '#606266',
        fontSize: 12,
        rich: {
          name: {
            color: '#606266',
            width: 50
          },
          count: {
            color: '#303133',
            width: 50
          },
          percent: {
            color: '#303133',
            width: 50
          }
        },
      }
    },
    series: [
      {
        name: '分项占比',
        type: 'pie',
        radius: ['40%', '60%'],
        center: ['50%', '40%'],
        data: pieDataWithColors,
        animationDuration: 1500,
        label: {
          show: false
        },
        emphasis: {
          label: {
            show: true,
            fontWeight: 'bold',
            fontSize: 14,
            formatter: '{b}: {d}%'
          },
          itemStyle: {
            shadowBlur: 10,
            shadowOffsetX: 0,
            shadowColor: 'rgba(0, 0, 0, 0.2)'
          }
        }
      }
    ]
  })
}
</script>
