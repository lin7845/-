<template>
  <div class="app-container">
    <el-card class="search-card">
      <el-form :model="queryParams" ref="queryRef" :inline="true" label-width="68px">
        <el-form-item label="订单类型" prop="orderType">
          <el-radio-group v-model="queryParams.orderType" @change="handleQuery">
            <el-radio-button
              :key="-1"
              :label="-1"
            >
              全部
            </el-radio-button>
            <el-radio-button
              v-for="item in wms_inventory_history_type"
              :key="item.value"
              :label="item.value"
            >
              {{ item.label }}
            </el-radio-button>
          </el-radio-group>
        </el-form-item>
        <el-form-item label="仓库" prop="warehouseId">
          <el-select style="width: 100%" v-model="queryParams.warehouseId" placeholder="请选择仓库"
                     filterable clearable>
            <el-option v-for="item in useWmsStore().warehouseList" :key="item.id" :label="item.warehouseName"
                       :value="item.id"/>
          </el-select>
        </el-form-item>
        <el-form-item label="操作单号" prop="orderNo">
          <el-input v-model="queryParams.orderNo" clearable placeholder="请输入操作单号"></el-input>
        </el-form-item>

        <el-form-item label="食材名称" prop="itemName">
          <el-input v-model="queryParams.itemName" clearable placeholder="请输入食材名称"></el-input>
        </el-form-item>
        <el-form-item label="食材编号" prop="itemCode">
          <el-input v-model="queryParams.itemCode" clearable placeholder="请输入食材编号"></el-input>
        </el-form-item>
        <el-form-item label="规格名称" prop="skuName">
          <el-input v-model="queryParams.skuName" clearable placeholder="请输入规格名称"></el-input>
        </el-form-item>
        <el-form-item label="规格编号" prop="skuCode">
          <el-input v-model="queryParams.skuCode" clearable placeholder="请输入规格编号"></el-input>
        </el-form-item>
        <el-form-item label="操作时间" prop="createTimeRange">
          <el-date-picker
            v-model="queryParams.createTimeRange"
            type="datetimerange"
            range-separator="至"
            value-format="YYYY-MM-DD HH:mm:ss"
            format="YYYY-MM-DD HH:mm:ss"
            :default-time="defaultTime"
            start-placeholder="开始时间"
            end-placeholder="结束时间"
          />
        </el-form-item>
        <el-form-item>
          <el-button type="primary" icon="Search" @click="handleQuery">搜索</el-button>
          <el-button icon="Refresh" @click="resetQuery">重置</el-button>
        </el-form-item>
      </el-form>
    </el-card>

    <el-card class="table-card mt20">
      <el-row :gutter="10" class="mb8" type="flex" justify="space-between">
        <el-col :span="6"><span class="table-title">库存记录</span></el-col>
        <el-col :span="6" style="text-align: right">
          <el-checkbox v-model="showWarningOnly" @change="handleQuery">仅显示入库超期预警</el-checkbox>
        </el-col>
      </el-row>
      <el-table v-loading="loading" :data="inventoryHistoryList" border class="mt20 modern-table" empty-text="暂无库存记录" cell-class-name="vertical-top-cell">
        <el-table-column label="操作单号" prop="orderNo"/>
        <el-table-column label="食材信息">
          <template #default="{ row }">
            <div>{{ row.item.itemName }}</div>
            <div v-if="row.item.itemCode">食材编号：{{ row.item.itemCode }}</div>
          </template>
        </el-table-column>
        <el-table-column label="规格信息">
          <template #default="{ row }">
            <div>{{ row.itemSku.skuName }}</div>
            <div v-if="row.itemSku.skuCode">规格编号：{{ row.itemSku.skuCode }}</div>
          </template>
        </el-table-column>
        <el-table-column label="剩余到期天数" align="center" width="140">
          <template #default="{ row }">
            <span v-if="row.daysToExpire !== undefined && row.daysToExpire !== null">{{ row.daysToExpire }}</span>
            <span v-else>-</span>
          </template>
        </el-table-column>
        <el-table-column label="订单类型" align="center" width="100">
          <template #default="{ row }">
            <dict-tag :options="wms_inventory_history_type" :value="row.orderType"/>
          </template>
        </el-table-column>
        <el-table-column label="仓库">
          <template #default="{ row }">
            <div>{{ useWmsStore().warehouseMap.get(row.warehouseId)?.warehouseName }}</div>
          </template>
        </el-table-column>
        <el-table-column label="操作前" align="right">
          <template #default="{ row }">
            <div >
              <el-statistic :value="Number(row.beforeQuantity)" :precision="0" v-if="row.beforeQuantity"/>
              <span v-else>-</span>
            </div>
          </template>
        </el-table-column>
        <el-table-column label="操作后" align="right">
          <template #default="{ row }">
            <div>
              <el-statistic :value="Number(row.afterQuantity)" :precision="0" v-if="row.afterQuantity"/>
              <span v-else>-</span>
            </div>
          </template>
        </el-table-column>
        <el-table-column label="数量/金额(元)">
          <template #default="{ row }">
            <div class="flex-space-between">
              <div>数量：</div>
              <el-statistic :value="Number(row.quantity)" :precision="0"/>
            </div>
            <div class="flex-space-between" v-if="row.amount || row.amount === 0">
              <div>金额：</div>
              <el-statistic :value="Number(row.amount)" :precision="2"/>
            </div>
          </template>
        </el-table-column>
        <el-table-column label="操作时间" prop="createTime"/>
      </el-table>

      <el-row>
        <pagination
          v-show="total>0"
          :total="total"
          v-model:page="queryParams.pageNum"
          v-model:limit="queryParams.pageSize"
          @pagination="getList"
        />
      </el-row>

    </el-card>
  </div>
</template>

<script setup name="InventoryHistory">
import {listInventoryHistory} from "@/api/wms/inventoryHistory";
import {listInventoryWarning} from "@/api/wms/inventoryHistory";
import {useRoute} from "vue-router";
import {getCurrentInstance, reactive, ref} from "vue";
import {useWmsStore} from '@/store/modules/wms'
const defaultTime = reactive([new Date(0,0,0,0,0,0), new Date(0,0,0,23,59,59)])
const {proxy} = getCurrentInstance();
const {wms_inventory_history_type} = proxy.useDict('wms_inventory_history_type');

const inventoryHistoryList = ref([]);
const loading = ref(true);
const total = ref(0);
const queryRef = ref(null)
const queryParams = ref({
  pageNum: 1,
  pageSize: 10,
  orderType: -1,
  orderNo: undefined,
  itemName: undefined,
  itemCode: undefined,
  skuName: undefined,
  skuCode: undefined,
  warehouseId: undefined,
})
const showWarningOnly = ref(false)
const route = useRoute()

/** 查询往来单位列表 */
function getList() {
  loading.value = true;
  if (showWarningOnly.value) {
    const query = { pageNum: queryParams.value.pageNum, pageSize: queryParams.value.pageSize }
    listInventoryWarning(query).then(response => {
      inventoryHistoryList.value = response.rows;
      total.value = response.total;
      loading.value = false;
    });
  } else {
    const query = {...queryParams.value}
    if (query.orderType === -1) {
      query.orderType = null
    }
    if (query.createTimeRange) {
      query.startTime = query.createTimeRange[0]
      query.endTime = query.createTimeRange[1]
    }
    listInventoryHistory(query).then(response => {
      inventoryHistoryList.value = response.rows;
      total.value = response.total;
      loading.value = false;
    });
  }
}

/** 搜索按钮操作 */
function handleQuery() {
  queryParams.value.pageNum = 1;
  getList();
}

/** 重置按钮操作 */
function resetQuery() {
  proxy.resetForm("queryRef");
  handleQuery();
}

getList();
// 如果从仪表盘带了预警参数则自动切换
if (route.query && (route.query.warning === '1' || route.query.warning === 1)) {
  showWarningOnly.value = true
  handleQuery()
}
</script>
<style lang="scss">
.el-statistic__content {
  font-size: 14px;
}
.el-table .vertical-top-cell {
  vertical-align: top
}

/* 搜索卡片样式 */
.search-card {
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  border: 1px solid rgba(102, 126, 234, 0.1);
  transition: all 0.3s ease;
  
  &:hover {
    box-shadow: 0 8px 30px rgba(102, 126, 234, 0.15);
    border-color: rgba(102, 126, 234, 0.2);
  }
  
  :deep(.el-card__body) {
    padding: 24px;
  }
}

/* 表格卡片样式 */
.table-card {
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  border: 1px solid rgba(102, 126, 234, 0.1);
  transition: all 0.3s ease;
  
  &:hover {
    box-shadow: 0 8px 30px rgba(102, 126, 234, 0.15);
    border-color: rgba(102, 126, 234, 0.2);
  }
  
  :deep(.el-card__body) {
    padding: 24px;
  }
}

/* 表格标题样式 */
.table-title {
  font-size: 18px;
  font-weight: 600;
  color: #303133;
  background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* 现代化表格样式 */
.modern-table {
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  
  &:hover {
    box-shadow: 0 8px 30px rgba(102, 126, 234, 0.15);
  }
  
  :deep(.el-table__header-wrapper) {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  }
  
  :deep(.el-table th.el-table__cell) {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%) !important;
    color: #ffffff !important;
    font-weight: 600;
    font-size: 14px;
    padding: 16px 12px;
    border-bottom: none;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }
  
  :deep(.el-table tr) {
    transition: all 0.3s ease;
    
    &:hover > td {
      background-color: rgba(102, 126, 234, 0.08) !important;
    }
  }
  
  :deep(.el-table td.el-table__cell) {
    padding: 14px 12px;
    border-bottom: 1px solid rgba(102, 126, 234, 0.1);
    font-size: 14px;
  }
  
  :deep(.el-table--striped .el-table__body tr.el-table__row--striped td) {
    background-color: rgba(102, 126, 234, 0.03);
  }
  
  :deep(.el-table__body tr.current-row > td) {
    background-color: rgba(102, 126, 234, 0.12) !important;
  }
  
  :deep(.el-table--enable-row-hover .el-table__body tr:hover > td.el-table__cell) {
    background-color: rgba(102, 126, 234, 0.08) !important;
  }
}
</style>

