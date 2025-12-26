<template>
  <div :class="{ 'has-logo': showLogo }" class="sidebar-container" :style="{ backgroundColor: sideTheme === 'theme-dark' ? variables.menuBackground : variables.menuLightBackground }">
    <logo v-if="showLogo" :collapse="isCollapse" />
    <el-scrollbar :class="sideTheme" wrap-class="scrollbar-wrapper">
      <el-menu
        :default-active="activeMenu"
        :collapse="isCollapse"
        :background-color="sideTheme === 'theme-dark' ? variables.menuBackground : variables.menuLightBackground"
        :text-color="sideTheme === 'theme-dark' ? variables.menuColor : variables.menuLightColor"
        :unique-opened="true"
        :active-text-color="theme"
        :collapse-transition="false"
        mode="vertical"
      >
        <sidebar-item
          v-for="(route, index) in sidebarRouters"
          :key="route.path + index"
          :item="route"
          :base-path="route.path"
        />
      </el-menu>
    </el-scrollbar>
  </div>
</template>

<script setup>
import Logo from './Logo'
import SidebarItem from './SidebarItem'
import variables from '@/assets/styles/variables.module.scss'
import useAppStore from '@/store/modules/app'
import useSettingsStore from '@/store/modules/settings'
import usePermissionStore from '@/store/modules/permission'

const route = useRoute();
const appStore = useAppStore()
const settingsStore = useSettingsStore()
const permissionStore = usePermissionStore()

const sidebarRouters =  computed(() => permissionStore.sidebarRouters);
const showLogo = computed(() => settingsStore.sidebarLogo);
const sideTheme = computed(() => settingsStore.sideTheme);
const theme = computed(() => settingsStore.theme);
const isCollapse = computed(() => !appStore.sidebar.opened);

const activeMenu = computed(() => {
  const { meta, path } = route;
  // if set path, the sidebar will highlight the path you set
  if (meta.activeMenu) {
    return meta.activeMenu;
  }
  return path;
})

</script>

<style lang="scss" scoped>
@import "@/assets/styles/variables.module.scss";

.sidebar-container {
  box-shadow: 2px 0 8px rgba(0, 0, 0, 0.15);
  transition: width 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
  background: $sider-bg;
  
  .scrollbar-wrapper {
    overflow-x: hidden !important;
    
    &::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    
    &::-webkit-scrollbar-thumb {
      background: rgba(0, 0, 0, 0.2);
      border-radius: 3px;
      
      &:hover {
        background: rgba(0, 0, 0, 0.3);
      }
    }
    
    &::-webkit-scrollbar-track {
      background: transparent;
    }
  }
}

.el-scrollbar {
  height: calc(100% - 50px);
}

.el-menu {
  border-right: none !important;
  background: transparent !important;
  
  // 菜单项样式
  .el-menu-item,
  .el-sub-menu__title {
    height: 48px;
    line-height: 48px;
    padding: 0 20px !important;
    margin: 4px 12px;
    border-radius: 4px;
    transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
    
    &:hover {
      background: rgba(255, 255, 255, 0.08) !important;
      color: #fff !important;
    }
    
    &.is-active {
      background: $sider-menu-dark-selected-bg !important;
      color: $sider-menu-dark-selected-text !important;
      font-weight: 500;
      
      &::before {
        content: '';
        position: absolute;
        left: 0;
        top: 50%;
        transform: translateY(-50%);
        width: 3px;
        height: 20px;
        background: #fff;
        border-radius: 0 2px 2px 0;
      }
    }
  }
  
  // 子菜单样式
  .el-sub-menu {
    .el-menu-item {
      padding-left: 48px !important;
      margin: 2px 12px;
      height: 40px;
      line-height: 40px;
      
      &.is-active {
        background: rgba(24, 144, 255, 0.15) !important;
      }
    }
  }
  
  // 图标样式
  .el-icon {
    margin-right: 8px;
    font-size: 16px;
  }
}

.has-logo {
  .el-scrollbar {
    height: calc(100% - 60px);
  }
}

// 主题变体
.theme-dark {
  .el-menu {
    background: transparent !important;
  }
}

.theme-light {
  .el-menu {
    background: transparent !important;
    
    .el-menu-item,
    .el-sub-menu__title {
      color: rgba(0, 0, 0, 0.65);
      
      &:hover {
        background: rgba(24, 144, 255, 0.06) !important;
        color: $primary-color !important;
      }
      
      &.is-active {
        background: rgba(24, 144, 255, 0.1) !important;
        color: $primary-color !important;
      }
    }
  }
}
</style>