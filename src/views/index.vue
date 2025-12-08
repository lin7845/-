<template>
  <div class="app-container home-container">
    <!-- 欢迎区域 -->
    <div class="welcome-section">
      <h1 class="welcome-title">餐饮食材库存预警系统</h1>
      <p class="welcome-subtitle">智能食材管理 · 新鲜度预警 · 库存优化</p>
    </div>

    <!-- 数据概览卡片 -->
    <el-row :gutter="16" class="stats-section">
      <el-col :xs="12" :sm="12" :md="6" :lg="6" :xl="6">
        <el-card class="stats-card" shadow="hover">
          <div class="stats-content">
            <div class="stats-icon inventory">
              <el-icon><GoodsFilled /></el-icon>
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
              <el-icon><Monitor /></el-icon>
            </div>
            <div class="stats-info">
              <div class="stats-number">{{ deviceCount }}</div>
              <div class="stats-label">设备数量</div>
            </div>
          </div>
        </el-card>
      </el-col>
      <el-col :xs="12" :sm="12" :md="6" :lg="6" :xl="6">
        <el-card class="stats-card" shadow="hover">
          <div class="stats-content">
            <div class="stats-icon user">
              <el-icon><UserFilled /></el-icon>
            </div>
            <div class="stats-info">
              <div class="stats-number">{{ userCount }}</div>
              <div class="stats-label">用户数量</div>
            </div>
          </div>
        </el-card>
      </el-col>
      <el-col :xs="12" :sm="12" :md="6" :lg="6" :xl="6">
        <el-card class="stats-card" shadow="hover">
          <div class="stats-content">
            <div class="stats-icon alarm">
              <el-icon><WarningFilled /></el-icon>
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
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/wms/basic/item')">
            <div class="quick-content">
              <el-icon class="quick-icon"><Goods /></el-icon>
              <div class="quick-label">商品管理</div>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="12" :sm="12" :md="6" :lg="4" :xl="4">
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/wms/basic/warehouse')">
            <div class="quick-content">
              <el-icon class="quick-icon"><OfficeBuilding /></el-icon>
              <div class="quick-label">仓库管理</div>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="12" :sm="12" :md="6" :lg="4" :xl="4">
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/wms/order/receipt')">
            <div class="quick-content">
              <el-icon class="quick-icon"><Download /></el-icon>
              <div class="quick-label">入库管理</div>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="12" :sm="12" :md="6" :lg="4" :xl="4">
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/wms/order/shipment')">
            <div class="quick-content">
              <el-icon class="quick-icon"><Upload /></el-icon>
              <div class="quick-label">出库管理</div>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="12" :sm="12" :md="6" :lg="4" :xl="4">
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/wms/order/movement')">
            <div class="quick-content">
              <el-icon class="quick-icon"><RefreshRight /></el-icon>
              <div class="quick-label">移库管理</div>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="12" :sm="12" :md="6" :lg="4" :xl="4">
          <el-card class="quick-card" shadow="hover" @click="navigateTo('/wms/dashboard')">
            <div class="quick-content">
              <el-icon class="quick-icon"><DataAnalysis /></el-icon>
              <div class="quick-label">数据大屏</div>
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
                <span class="status-text">待处理任务：{{ pendingTasks }}</span>
              </div>
              <div class="status-item">
                <el-icon class="status-icon info"><Cpu /></el-icon>
                <span class="status-text">在线设备：{{ onlineDevices }}</span>
              </div>
              <div class="status-item">
                <el-icon class="status-icon success"><CircleCheck /></el-icon>
                <span class="status-text">安全状态：已保护</span>
              </div>
            </div>
          </el-card>
        </el-col>
      </el-row>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import {
  GoodsFilled,
  Monitor,
  UserFilled,
  WarningFilled,
  Goods,
  OfficeBuilding,
  Download,
  Upload,
  RefreshRight,
  DataAnalysis,
  CircleCheckFilled,
  Clock,
  Calendar,
  Warning,
  Cpu,
  CircleCheck
} from '@element-plus/icons-vue'

const router = useRouter()

// 统计数据
const inventoryCount = ref('12,548')
const deviceCount = ref('89')
const userCount = ref('25')
const alarmCount = ref('3')
const pendingTasks = ref('12')
const onlineDevices = ref('76')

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

// 组件挂载时初始化
onMounted(() => {
  formatDateTime()
  // 每秒更新时间
  setInterval(formatDateTime, 1000)
})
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

/* 响应式设计 */
@media (max-width: 768px) {
  .welcome-title {
    font-size: 1.8rem;
  }
  
  .welcome-subtitle {
    font-size: 1rem;
  }
  
  .stats-number {
    font-size: 20px;
  }
  
  .stats-icon {
    width: 50px;
    height: 50px;
    font-size: 20px;
  }
}
</style>
