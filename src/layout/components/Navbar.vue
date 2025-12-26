<template>
  <div class="navbar">
    <hamburger id="hamburger-container" :is-active="appStore.sidebar.opened" class="hamburger-container" @toggleClick="toggleSideBar" />
    <breadcrumb id="breadcrumb-container" class="breadcrumb-container" v-if="!settingsStore.topNav" />
    <top-nav id="topmenu-container" class="topmenu-container" v-if="settingsStore.topNav" />

    <div class="right-menu">
      <div class="avatar-container">
        <el-dropdown @command="handleCommand" class="right-menu-item hover-effect" trigger="click">
          <div class="avatar-wrapper">
            <img :src="userStore.avatar" class="user-avatar" />
            <el-icon><caret-bottom /></el-icon>
          </div>
          <template #dropdown>
            <el-dropdown-menu>
              <router-link to="/user/profile">
                <el-dropdown-item>个人中心</el-dropdown-item>
              </router-link>
              <el-dropdown-item divided command="logout">
                <span>退出登录</span>
              </el-dropdown-item>
            </el-dropdown-menu>
          </template>
        </el-dropdown>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ElMessageBox } from 'element-plus'
import Breadcrumb from '@/components/Breadcrumb'
import TopNav from '@/components/TopNav'
import Hamburger from '@/components/Hamburger'
import Screenfull from '@/components/Screenfull'
import SizeSelect from '@/components/SizeSelect'
import HeaderSearch from '@/components/HeaderSearch'
import RuoYiGit from '@/components/RuoYi/Git'
import RuoYiDoc from '@/components/RuoYi/Doc'
import useAppStore from '@/store/modules/app'
import useUserStore from '@/store/modules/user'
import useSettingsStore from '@/store/modules/settings'

const appStore = useAppStore()
const userStore = useUserStore()
const settingsStore = useSettingsStore()

function toggleSideBar() {
  appStore.toggleSideBar()
}

function handleCommand(command) {
  switch (command) {
    case "setLayout":
      setLayout();
      break;
    case "logout":
      logout();
      break;
    default:
      break;
  }
}

function logout() {
  ElMessageBox.confirm('确定注销并退出系统吗？', '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    userStore.logOut().then(() => {
      location.href = import.meta.env.VITE_APP_CONTEXT_PATH + 'index';
    })
  }).catch(() => { });
}

const emits = defineEmits(['setLayout'])
function setLayout() {
  emits('setLayout');
}
</script>

<style lang='scss' scoped>
@import "@/assets/styles/variables.module.scss";

.navbar {
  height: 64px;
  overflow: hidden;
  position: relative;
  background: #fff;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  border-bottom: 1px solid #f0f0f0;
  display: flex;
  align-items: center;
  padding: 0 24px;
  transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
  z-index: 10;

  .hamburger-container {
    line-height: 64px;
    height: 100%;
    float: left;
    cursor: pointer;
    transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
    -webkit-tap-highlight-color: transparent;
    padding: 0 12px;
    margin-right: 16px;
    border-radius: 4px;

    &:hover {
      background: rgba(24, 144, 255, 0.08);
      color: $primary-color;
    }
    
    &:active {
      background: rgba(24, 144, 255, 0.12);
    }
  }

  .breadcrumb-container {
    float: left;
    line-height: 64px;
  }

  .topmenu-container {
    position: absolute;
    left: 60px;
  }

  .errLog-container {
    display: inline-block;
    vertical-align: top;
  }

  .right-menu {
    margin-left: auto;
    height: 100%;
    line-height: 64px;
    display: flex;
    align-items: center;

    &:focus {
      outline: none;
    }

    .right-menu-item {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0 12px;
      height: 100%;
      font-size: 16px;
      color: rgba(0, 0, 0, 0.65);
      vertical-align: text-bottom;
      transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
      border-radius: 4px;

      &.hover-effect {
        cursor: pointer;
        
        &:hover {
          background: rgba(24, 144, 255, 0.08);
          color: $primary-color;
        }
        
        &:active {
          background: rgba(24, 144, 255, 0.12);
        }
      }
    }

    .avatar-container {
      margin-left: 8px;

      .avatar-wrapper {
        position: relative;
        display: flex;
        align-items: center;
        padding: 0 12px;
        height: 40px;
        border-radius: 20px;
        transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
        cursor: pointer;
        
        &:hover {
          background: rgba(24, 144, 255, 0.08);
        }
        
        &:active {
          background: rgba(24, 144, 255, 0.12);
        }

        .user-avatar {
          cursor: pointer;
          width: 32px;
          height: 32px;
          border-radius: 50%;
          border: 2px solid #fff;
          box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
          transition: transform 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
          
          &:hover {
            transform: scale(1.05);
          }
        }

        i {
          cursor: pointer;
          margin-left: 8px;
          font-size: 12px;
          color: rgba(0, 0, 0, 0.45);
          transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
        }
        
        &:hover i {
          color: $primary-color;
        }
      }
    }
  }
}
</style>

<style lang='scss'>
// Ant Design Pro 风格下拉菜单样式
.el-dropdown-menu {
  border-radius: 2px;
  box-shadow: 0 3px 6px -4px rgba(0, 0, 0, 0.12), 0 6px 16px 0 rgba(0, 0, 0, 0.08), 0 9px 28px 8px rgba(0, 0, 0, 0.05);
  border: 1px solid #f0f0f0;
  padding: 4px 0;
  
  .el-dropdown-menu__item {
    padding: 8px 16px;
    font-size: 14px;
    color: rgba(0, 0, 0, 0.85);
    line-height: 22px;
    transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
    
    &:hover {
      background: rgba(24, 144, 255, 0.08);
      color: #1890ff;
    }
    
    &.is-disabled {
      color: rgba(0, 0, 0, 0.25);
      cursor: not-allowed;
    }
    
    &.is-divided {
      margin-top: 4px;
      border-top: 1px solid #f0f0f0;
    }
  }
}
</style>