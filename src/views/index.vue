<template>
  <div class="app-container home-container">
    <!-- 欢迎区域 -->
    <div class="welcome-section">
      <h1 class="welcome-title">餐饮食材库存预警系统</h1>
      <p class="welcome-subtitle">食材库存管理 · 新鲜度预警 · 库存优化</p>
    </div>

    <!-- 数据概览卡片 -->
    <el-row :gutter="16" class="stats-section">
      <el-col :xs="12" :sm="12" :md="6" :lg="6" :xl="6">
        <el-card class="stats-card" shadow="hover">
          <div class="stats-content">
            <div class="stats-icon inventory">
              <el-icon><Box /></el-icon>
            </div>
            <div class="stats-info">
              <div class="stats-number">{{ inventoryCount }}</div>
              <div class="stats-label">库存总量</div>
            </div>
          </div>
        </el-card>
      </el-col>
      <el-col :xs="12" :sm="12" :md="6" :lg="6" :xl="6">
        <el-card class="stats-card" shadow="hover">
          <div class="stats-content">
            <div class="stats-icon device">
              <el-icon><House /></el-icon>
            </div>
            <div class="stats-info">
              <div class="stats-number">{{ deviceCount }}</div>
              <div class="stats-label">仓库数量</div>
            </div>
          </div>
        </el-card>
      </el-col>
      <el-col :xs="12" :sm="12" :md="6" :lg="6" :xl="6">
        <el-card class="stats-card" shadow="hover">
          <div class="stats-content">
            <div class="stats-icon user">
              <el-icon><Avatar /></el-icon>
            </div>
            <div class="stats-info">
              <div class="stats-number">{{ userCount }}</div>
              <div class="stats-label">用户数量</div>
            </div>
          </div>
        </el-card>
      </el-col>
      <el-col :xs="12" :sm="12" :md="6" :lg="6" :xl="6">
        <el-card class="stats-card" shadow="hover" @click="navigateTo('/wms/inventory/history?warning=1')" style="cursor: pointer">
          <div class="stats-content">
            <div class="stats-icon alarm">
              <el-icon><Bell /></el-icon>
            </div>
            <div class="stats-info">
              <div class="stats-number">{{ alarmCount }}</div>
              <div class="stats-label">今日报警</div>
            </div>
          </div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 快速入口 -->
    <div class="quick-section">
      <h3 class="section-title">快速入口</h3>
      <el-row :gutter="16" class="quick-links">
        <el-col :xs="12" :sm="12" :md="6" :lg="4" :xl="4">
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/item')">
            <div class="quick-content">
              <el-icon class="quick-icon"><KnifeFork /></el-icon>
              <div class="quick-label">食材管理</div>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="12" :sm="12" :md="6" :lg="4" :xl="4">
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/warehouse')">
            <div class="quick-content">
              <el-icon class="quick-icon"><OfficeBuilding /></el-icon>
              <div class="quick-label">仓库管理</div>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="12" :sm="12" :md="6" :lg="4" :xl="4">
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/receiptOrder')">
            <div class="quick-content">
              <el-icon class="quick-icon"><ShoppingCart /></el-icon>
              <div class="quick-label">入库管理</div>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="12" :sm="12" :md="6" :lg="4" :xl="4">
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/shipmentOrder')">
            <div class="quick-content">
              <el-icon class="quick-icon"><Sell /></el-icon>
              <div class="quick-label">出库管理</div>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="12" :sm="12" :md="6" :lg="4" :xl="4">
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/movementOrder')">
            <div class="quick-content">
              <el-icon class="quick-icon"><Switch /></el-icon>
              <div class="quick-label">移库管理</div>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="12" :sm="12" :md="6" :lg="4" :xl="4">
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/checkOrder')">
            <div class="quick-content">
              <el-icon class="quick-icon"><DocumentChecked /></el-icon>
              <div class="quick-label">盘点管理</div>
            </div>
          </el-card>
        </el-col>
      </el-row>
    </div>

    <!-- 系统状态 -->
    <div class="status-section">
      <h3 class="section-title">系统状态</h3>
      <el-row :gutter="16">
        <el-col :xs="24" :sm="24" :md="12" :lg="12" :xl="12">
          <el-card class="status-card" shadow="hover">
            <div class="status-content">
              <div class="status-item">
                <el-icon class="status-icon success"><CircleCheckFilled /></el-icon>
                <span class="status-text">系统运行正常</span>
              </div>
              <div class="status-item">
                <el-icon class="status-icon info"><Clock /></el-icon>
                <span class="status-text">当前时间：{{ currentTime }}</span>
              </div>
              <div class="status-item">
                <el-icon class="status-icon info"><Calendar /></el-icon>
                <span class="status-text">当前日期：{{ currentDate }}</span>
              </div>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="24" :sm="24" :md="12" :lg="12" :xl="12">
          <el-card class="status-card" shadow="hover">
            <div class="status-content">
              <div class="status-item">
                <el-icon class="status-icon warning"><Warning /></el-icon>
                <span class="status-text">待处理订单：{{ pendingTasks }}</span>
              </div>
              <div class="status-item">
                <el-icon class="status-icon info"><Cpu /></el-icon>
                <span class="status-text">活跃仓库：{{ onlineDevices }}</span>
              </div>
              <div class="status-item">
                <el-icon class="status-icon success"><CircleCheck /></el-icon>
                <span class="status-text">库存状态：正常</span>
              </div>
            </div>
          </el-card>
        </el-col>
      </el-row>
    </div>

    <!-- 预警信息 -->
    <div class="alarm-section">
      <h3 class="section-title">预警信息</h3>
      <el-card class="alarm-card" shadow="hover">
        <div class="alarm-container">
          <Vue3SeamlessScroll :list="alarmList" :hover="true" :step="0.4" :wheel="true" :isWatch="true" :limitScrollNum="4" style="height: 100%;overflow:hidden;">
            <div class="alarm-item" v-for="(item, index) in alarmList" :key="index">
              <div class="flex-between mb5">
                <span class="alarm-name">{{item.area}}</span>
                <span>{{item.alarmTime}}</span>
              </div>
              <div class="flex-between">
                <span>{{item.alarmInfo}}</span>
                <div class="item-level" :class="changeAlarmBg(item.alarmLevel)">{{getLevel(item.alarmLevel)}}</div>
              </div>
            </div>
          </Vue3SeamlessScroll>
        </div>
      </el-card>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { Vue3SeamlessScroll } from 'vue3-seamless-scroll'
import { listInventoryWarning } from '@/api/wms/inventoryHistory'
import { useWmsStore } from '@/store/modules/wms'
import {
  Box,
  House,
  Avatar,
  Bell,
  KnifeFork,
  OfficeBuilding,
  ShoppingCart,
  Sell,
  Switch,
  DocumentChecked,
  CircleCheckFilled,
  Clock,
  Calendar,
  Warning,
  Cpu,
  CircleCheck
} from '@element-plus/icons-vue'

const router = useRouter()
const wmsStore = useWmsStore()

// 统计数据
const inventoryCount = ref('0')
const deviceCount = ref('0')
const userCount = ref('0')
const alarmCount = ref('0')
const pendingTasks = ref('12')
const onlineDevices = ref('76')

// 预警信息列表
const alarmList = ref([])

// 当前时间和日期
const currentTime = ref('')
const currentDate = ref('')

// 格式化时间和日期
const formatDateTime = () => {
  const now = new Date()
  // 格式化时间
  const hours = now.getHours().toString().padStart(2, '0')
  const minutes = now.getMinutes().toString().padStart(2, '0')
  const seconds = now.getSeconds().toString().padStart(2, '0')
  currentTime.value = `${hours}:${minutes}:${seconds}`
  
  // 格式化日期
  const year = now.getFullYear()
  const month = (now.getMonth() + 1).toString().padStart(2, '0')
  const day = now.getDate().toString().padStart(2, '0')
  const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六']
  const weekday = weekdays[now.getDay()]
  currentDate.value = `${year}-${month}-${day} ${weekday}`
}

// 导航到指定页面
const navigateTo = (path) => {
  router.push(path)
}

// 获取预警列表
async function getAlarmList(){
  const res = await listInventoryWarning({ pageNum: 1, pageSize: 20 })
  const rows = res.rows || []
  alarmList.value = rows.map(row => {
    const warehouseName = wmsStore.warehouseMap.get(row.warehouseId)?.warehouseName || ''
    const alarmLevel = !row.daysToExpire || row.daysToExpire <= 0 ? '2' : (row.daysToExpire <= 2 ? '1' : '0')
    return {
      alarmTime: row.expiryDate || row.createTime,
      alarmInfo: `${row.item?.itemName || ''} ${row.itemSku?.skuName || ''} 到期预警`,
      alarmLevel,
      area: warehouseName
    }
  })
}

function changeAlarmBg(level) {
  switch (level) {
    case '0':
      return 'alarm-normal'
    case '1':
      return 'alarm-warning'
    case '2':
      return 'alarm-danger'
    default:
      break;
  }
}

function getLevel(level) {
  switch (level) {
    case '0':
      return '一般'
    case '1':
      return '紧急'
    case '2':
      return '严重'
    default:
      break;
  }
}

// 组件挂载时初始化
onMounted(() => {
  formatDateTime()
  // 每秒更新时间
  setInterval(formatDateTime, 1000)
  refreshStats()
  getAlarmList()
})

import { listInventoryNoPage } from '@/api/wms/inventory'
import { listWarehouseNoPage } from '@/api/wms/warehouse'
import { listUser } from '@/api/system/user'

const formatNumber = (num) => {
  try {
    const n = Number(num)
    return n.toLocaleString('zh-CN')
  } catch {
    return String(num)
  }
}

const refreshStats = async () => {
  try {
    const [invRes, whRes, userRes, warnRes] = await Promise.all([
      listInventoryNoPage({}),
      listWarehouseNoPage({}),
      listUser({ pageNum: 1, pageSize: 1 }),
      listInventoryWarning({ pageNum: 1, pageSize: 1 })
    ])
    const totalQty = (invRes.rows || []).reduce((sum, it) => sum + Number(it.quantity || 0), 0)
    inventoryCount.value = formatNumber(totalQty)
    deviceCount.value = formatNumber((whRes.rows || []).length)
    userCount.value = formatNumber(userRes.total || 0)
    alarmCount.value = formatNumber(warnRes.total || 0)
  } catch (e) {
    // ignore
  }
}
</script>

<style scoped>
.home-container {
  background-color: #f5f7fa;
  min-height: 100vh;
  padding: 20px;
}

/* 欢迎区域 */
.welcome-section {
  text-align: center;
  margin-bottom: 30px;
  padding: 40px 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 8px;
  color: white;
}

.welcome-title {
  font-size: 2.5rem;
  font-weight: 600;
  margin-bottom: 10px;
}

.welcome-subtitle {
  font-size: 1.1rem;
  opacity: 0.9;
}

/* 数据概览 */
.stats-section {
  margin-bottom: 30px;
}

.stats-card {
  border-radius: 8px;
  transition: all 0.3s ease;
  border: 1px solid #ebeef5;
}

.stats-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 20px rgba(0, 0, 0, 0.1);
}

.stats-content {
  display: flex;
  align-items: center;
}

.stats-icon {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  margin-right: 15px;
}

.stats-icon.inventory {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  color: white;
}

.stats-icon.device {
  background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
  color: white;
}

.stats-icon.user {
  background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
  color: white;
}

.stats-icon.alarm {
  background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%);
  color: white;
}

.stats-number {
  font-size: 24px;
  font-weight: 600;
  color: #303133;
}

.stats-label {
  font-size: 14px;
  color: #606266;
  margin-top: 5px;
}

/* 快速入口 */
.quick-section {
  margin-bottom: 30px;
}

.section-title {
  font-size: 18px;
  font-weight: 600;
  color: #303133;
  margin-bottom: 15px;
  padding-left: 5px;
  border-left: 4px solid #667eea;
}

.quick-card {
  border-radius: 8px;
  transition: all 0.3s ease;
  border: 1px solid #ebeef5;
  cursor: pointer;
}

.quick-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 20px rgba(0, 0, 0, 0.1);
}

.quick-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px 0;
}

.quick-icon {
  font-size: 32px;
  color: #667eea;
  margin-bottom: 10px;
}

.quick-label {
  font-size: 14px;
  color: #303133;
  font-weight: 500;
}

/* 系统状态 */
.status-section {
  margin-bottom: 30px;
}

.status-card {
  border-radius: 8px;
  transition: all 0.3s ease;
  border: 1px solid #ebeef5;
}

.status-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 20px rgba(0, 0, 0, 0.1);
}

.status-content {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.status-item {
  display: flex;
  align-items: center;
}

.status-icon {
  font-size: 18px;
  margin-right: 10px;
}

.status-icon.success {
  color: #67c23a;
}

.status-icon.warning {
  color: #e6a23c;
}

.status-icon.info {
  color: #909399;
}

.status-text {
  font-size: 14px;
  color: #303133;
}

/* 预警信息 */
.alarm-section {
  margin-bottom: 30px;
}

.alarm-card {
  border-radius: 8px;
  transition: all 0.3s ease;
  border: 1px solid #ebeef5;
}

.alarm-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 20px rgba(0, 0, 0, 0.1);
}

.alarm-container {
  width: 100%;
  height: 300px;
  padding: 12px 12px 0;
  font-size: 14px;
}

.alarm-item {
  padding: 12px;
  margin-bottom: 8px;
  border-radius: 8px;
  background: #f5f7fa;
  border: 1px solid #ebeef5;
  transition: all 0.3s ease;
  animation: slideInRight 0.5s ease-out;
}

.alarm-item:hover {
  background: #e8f4ff;
  border-color: #1890ff;
  transform: translateX(4px);
  box-shadow: 0 4px 20px rgba(24, 144, 255, 0.15);
}

.alarm-name {
  font-weight: 600;
  color: #1890ff;
  font-size: 14px;
}

.item-level {
  padding: 4px 12px;
  font-size: 12px;
  font-weight: 600;
  color: #fff;
  border-radius: 12px;
  letter-spacing: 0.5px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
  transition: all 0.3s ease;
}

.alarm-normal {
  background: linear-gradient(135deg, #67c23a 0%, #85ce61 100%);
  box-shadow: 0 2px 8px rgba(103, 194, 58, 0.3);
}

.alarm-warning {
  background: linear-gradient(135deg, #e6a23c 0%, #ebb563 100%);
  box-shadow: 0 2px 8px rgba(230, 162, 60, 0.3);
}

.alarm-danger {
  background: linear-gradient(135deg, #f56c6c 0%, #f78989 100%);
  box-shadow: 0 2px 8px rgba(245, 108, 108, 0.3);
  animation: pulse 2s ease-in-out infinite;
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(20px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes pulse {
  0%, 100% {
    box-shadow: 0 2px 8px rgba(245, 108, 108, 0.3);
  }
  50% {
    box-shadow: 0 2px 16px rgba(245, 108, 108, 0.6);
  }
}

.mb5 {
  margin-bottom: 5px;
}

.flex-between {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>