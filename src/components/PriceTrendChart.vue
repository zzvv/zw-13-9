<template>
  <div class="price-trend-chart">
    <div class="chart-header">
      <div class="title">
        <el-icon><TrendCharts /></el-icon>
        <span>近7天价格走势</span>
      </div>
      <div class="price-status" :class="statusClass">
        <el-icon v-if="statusClass === 'low'"><ArrowDown /></el-icon>
        <el-icon v-else-if="statusClass === 'high'"><ArrowUp /></el-icon>
        <el-icon v-else><Minus /></el-icon>
        <span>{{ statusText }}</span>
      </div>
    </div>
    <div class="chart-body">
      <svg :viewBox="`0 0 ${width} ${height}`" preserveAspectRatio="none">
        <defs>
          <linearGradient id="areaGradient" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="#409EFF" stop-opacity="0.3" />
            <stop offset="100%" stop-color="#409EFF" stop-opacity="0" />
          </linearGradient>
        </defs>
        <path :d="areaPath" fill="url(#areaGradient)" />
        <path :d="linePath" fill="none" stroke="#409EFF" stroke-width="2" stroke-linejoin="round" stroke-linecap="round" />
        <circle
          v-for="(point, index) in points"
          :key="index"
          :cx="point.x"
          :cy="point.y"
          :r="index === points.length - 1 ? 5 : 3"
          :fill="index === points.length - 1 ? '#F56C6C' : '#409EFF'"
          :stroke="index === points.length - 1 ? '#fff' : 'none'"
          stroke-width="2"
        />
        <line
          v-for="i in 3"
          :key="'grid-' + i"
          :x1="paddingLeft"
          :y1="paddingTop + (chartHeight / 4) * i"
          :x2="width - paddingRight"
          :y2="paddingTop + (chartHeight / 4) * i"
          stroke="#f0f0f0"
          stroke-width="1"
          stroke-dasharray="4 4"
        />
      </svg>
      <div class="x-labels">
        <span v-for="(item, index) in trend" :key="index" :class="{ today: index === trend.length - 1 }">
          {{ item.dateLabel }}
        </span>
      </div>
      <div class="tooltip" v-if="hoveredIndex !== null" :style="tooltipStyle">
        <div class="tooltip-date">{{ trend[hoveredIndex]?.dateLabel }}</div>
        <div class="tooltip-price">¥{{ trend[hoveredIndex]?.price }}</div>
      </div>
    </div>
    <div class="chart-footer">
      <div class="min-price">
        <span class="label">最低</span>
        <span class="value">¥{{ minPrice }}</span>
        <span class="date">({{ minPriceDate }})</span>
      </div>
      <div class="current-price">
        <span class="label">当前</span>
        <span class="value">¥{{ currentPrice }}</span>
      </div>
      <div class="max-price">
        <span class="label">最高</span>
        <span class="value">¥{{ maxPrice }}</span>
        <span class="date">({{ maxPriceDate }})</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  trend: {
    type: Array,
    required: true
  },
  currentPrice: {
    type: Number,
    required: true
  }
})

const hoveredIndex = ref(null)

const width = 300
const height = 120
const paddingLeft = 10
const paddingRight = 10
const paddingTop = 15
const paddingBottom = 5
const chartHeight = height - paddingTop - paddingBottom
const chartWidth = width - paddingLeft - paddingRight

const prices = computed(() => props.trend.map(t => t.price))
const minPrice = computed(() => Math.min(...prices.value))
const maxPrice = computed(() => Math.max(...prices.value))
const minPriceIndex = computed(() => prices.value.indexOf(minPrice.value))
const maxPriceIndex = computed(() => prices.value.indexOf(maxPrice.value))
const minPriceDate = computed(() => props.trend[minPriceIndex.value]?.dateLabel || '')
const maxPriceDate = computed(() => props.trend[maxPriceIndex.value]?.dateLabel || '')

const priceRange = computed(() => Math.max(maxPrice.value - minPrice.value, 1))

const points = computed(() => {
  return props.trend.map((item, index) => {
    const x = paddingLeft + (chartWidth / (props.trend.length - 1)) * index
    const normalizedPrice = (item.price - minPrice.value) / priceRange.value
    const y = paddingTop + chartHeight - normalizedPrice * chartHeight
    return { x, y, price: item.price }
  })
})

const linePath = computed(() => {
  if (points.value.length === 0) return ''
  return points.value.map((p, i) => `${i === 0 ? 'M' : 'L'} ${p.x} ${p.y}`).join(' ')
})

const areaPath = computed(() => {
  if (points.value.length === 0) return ''
  const first = points.value[0]
  const last = points.value[points.value.length - 1]
  const bottomY = paddingTop + chartHeight
  const line = points.value.map((p, i) => `${i === 0 ? 'M' : 'L'} ${p.x} ${p.y}`).join(' ')
  return `${line} L ${last.x} ${bottomY} L ${first.x} ${bottomY} Z`
})

const statusClass = computed(() => {
  const current = props.currentPrice
  const avg = (minPrice.value + maxPrice.value) / 2
  const lowerThreshold = minPrice.value + priceRange.value * 0.3
  const upperThreshold = minPrice.value + priceRange.value * 0.7
  if (current <= lowerThreshold) return 'low'
  if (current >= upperThreshold) return 'high'
  return 'medium'
})

const statusText = computed(() => {
  const diff = props.currentPrice - minPrice.value
  const percent = Math.round((diff / minPrice.value) * 100)
  if (statusClass.value === 'low') {
    return percent <= 5 ? '价格处于低位' : `比最低高${percent}%`
  }
  if (statusClass.value === 'high') {
    return `比最低高${percent}%`
  }
  return `比最低高${percent}%`
})

const tooltipStyle = computed(() => {
  if (hoveredIndex.value === null) return {}
  const point = points.value[hoveredIndex.value]
  const left = (point.x / width) * 100
  const top = (point.y / height) * 100
  return {
    left: `${left}%`,
    top: `${top}%`
  }
})
</script>

<style scoped lang="scss">
.price-trend-chart {
  background: #fafbfc;
  border-radius: 8px;
  padding: 12px;
  border: 1px solid #f0f0f0;
  .chart-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 8px;
    .title {
      display: flex;
      align-items: center;
      gap: 4px;
      font-size: 12px;
      color: #606266;
      font-weight: 500;
      .el-icon { color: #409EFF; }
    }
    .price-status {
      display: flex;
      align-items: center;
      gap: 3px;
      font-size: 11px;
      padding: 2px 8px;
      border-radius: 10px;
      font-weight: 500;
      &.low {
        background: #f0f9eb;
        color: #67c23a;
      }
      &.high {
        background: #fef0f0;
        color: #f56c6c;
      }
      &.medium {
        background: #fdf6ec;
        color: #e6a23c;
      }
    }
  }
  .chart-body {
    position: relative;
    .x-labels {
      display: flex;
      justify-content: space-between;
      padding: 0 4px;
      margin-top: -2px;
      span {
        font-size: 10px;
        color: #909399;
        &.today {
          color: #409EFF;
          font-weight: 600;
        }
      }
    }
    .tooltip {
      position: absolute;
      transform: translate(-50%, -120%);
      background: #303133;
      color: #fff;
      padding: 4px 8px;
      border-radius: 4px;
      font-size: 11px;
      pointer-events: none;
      z-index: 10;
      .tooltip-date {
        font-size: 10px;
        opacity: 0.8;
      }
      .tooltip-price {
        font-weight: 600;
      }
    }
  }
  .chart-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 8px;
    padding-top: 8px;
    border-top: 1px solid #f0f0f0;
    font-size: 11px;
    .label {
      color: #909399;
      margin-right: 3px;
    }
    .value {
      font-weight: 600;
      color: #303133;
    }
    .date {
      color: #909399;
      font-size: 10px;
      margin-left: 2px;
    }
    .current-price .value {
      color: #409EFF;
      font-size: 13px;
    }
    .min-price .value {
      color: #67c23a;
    }
    .max-price .value {
      color: #f56c6c;
    }
  }
}
</style>
