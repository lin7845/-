<template>
  <div class="login">
    <el-form ref="loginRef" :model="loginForm" :rules="loginRules" class="login-form">
      <h3 class="title">餐饮食材库存预警系统</h3>
      <el-form-item prop="username">
        <el-input
          v-model="loginForm.username"
          type="text"
          size="large"
          auto-complete="off"
          placeholder="账号"
        >
          <template #prefix><svg-icon icon-class="user" class="el-input__icon input-icon" /></template>
        </el-input>
      </el-form-item>
      <el-form-item prop="password">
        <el-input
          v-model="loginForm.password"
          type="password"
          size="large"
          auto-complete="off"
          placeholder="密码"
          @keyup.enter="handleLogin"
        >
          <template #prefix><svg-icon icon-class="password" class="el-input__icon input-icon" /></template>
        </el-input>
      </el-form-item>
      <el-form-item prop="code" v-if="captchaEnabled">
        <el-input
          v-model="loginForm.code"
          size="large"
          auto-complete="off"
          placeholder="验证码"
          style="width: 63%"
          @keyup.enter="handleLogin"
        >
          <template #prefix><svg-icon icon-class="validCode" class="el-input__icon input-icon" /></template>
        </el-input>
        <div class="login-code">
          <img :src="codeUrl" @click="getCode" class="login-code-img"/>
        </div>
      </el-form-item>
      <el-checkbox v-model="loginForm.rememberMe" style="margin:0px 0px 25px 0px;">记住密码</el-checkbox>
      <el-form-item style="width:100%;">
        <el-button
          :loading="loading"
          size="large"
          type="primary"
          style="width:45%;"
          @click.prevent="handleLogin"
        >
          <span v-if="!loading">登 录</span>
          <span v-else>登 录 中...</span>
        </el-button>
        <el-button
          size="large"
          type="success"
          plain
          style="width:45%;margin-left:10px;"
          @click.prevent="goRegister"
        >
          <span>注 册</span>
        </el-button>
      </el-form-item>
    </el-form>
  </div>
</template>

<script setup>
import { getCodeImg } from "@/api/login";
import Cookies from "js-cookie";
import { encrypt, decrypt } from "@/utils/jsencrypt";
import useUserStore from '@/store/modules/user'

const userStore = useUserStore()
const router = useRouter();
const { proxy } = getCurrentInstance();

const loginForm = ref({
  username: "",
  password: "",
  rememberMe: false,
  code: "",
  uuid: ""
});

const loginRules = {
  username: [{ required: true, trigger: "blur", message: "请输入您的账号" }],
  password: [{ required: true, trigger: "blur", message: "请输入您的密码" }],
  code: [{ required: true, trigger: "change", message: "请输入验证码" }]
};

const codeUrl = ref("");
const loading = ref(false);
// 验证码开关
const captchaEnabled = ref(true);
// 注册开关
const register = ref(false);
const redirect = ref(undefined);


function handleLogin() {
  proxy.$refs.loginRef.validate(valid => {
    if (valid) {
      loading.value = true;
      // 勾选了需要记住密码设置在 cookie 中设置记住用户名和密码
      if (loginForm.value.rememberMe) {
        Cookies.set("username", loginForm.value.username, { expires: 30 });
        Cookies.set("password", encrypt(loginForm.value.password), { expires: 30 });
        Cookies.set("rememberMe", loginForm.value.rememberMe, { expires: 30 });
      } else {
        // 否则移除
        Cookies.remove("username");
        Cookies.remove("password");
        Cookies.remove("rememberMe");
      }
      // 调用action的登录方法
      userStore.login(loginForm.value).then(() => {
        router.push({ path: redirect.value || "/" });
      }).catch(() => {
        loading.value = false;
        // 重新获取验证码
        if (captchaEnabled.value) {
          getCode();
        }
      });
    }
  });
}

function getCode() {
  getCodeImg().then(res => {
    captchaEnabled.value = res.data.captchaEnabled === undefined ? true : res.data.captchaEnabled;
    if (captchaEnabled.value) {
      codeUrl.value = "data:image/gif;base64," + res.data.img;
      loginForm.value.uuid = res.data.uuid;
    }
  });
}

function getCookie() {
  const username = Cookies.get("username");
  const password = Cookies.get("password");
  const rememberMe = Cookies.get("rememberMe");
  loginForm.value = {
    username: username === undefined ? loginForm.value.username : username,
    password: password === undefined ? loginForm.value.password : decrypt(password),
    rememberMe: rememberMe === undefined ? false : Boolean(rememberMe)
  };
}

function goRegister() {
  router.push('/register')
}

getCode();
getCookie();
</script>

<style lang='scss' scoped>
@import "@/assets/styles/variables.module.scss";

// ==================== 登录页面容器 ====================
.login {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100%;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  position: relative;
  
  // 背景装饰
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-image: 
      radial-gradient(circle at 20% 50%, rgba(24, 144, 255, 0.1) 0%, transparent 50%),
      radial-gradient(circle at 80% 80%, rgba(82, 196, 26, 0.1) 0%, transparent 50%);
    pointer-events: none;
  }
}

// ==================== 登录表单容器 ====================
.login-form {
  position: relative;
  border-radius: 8px;
  background: #ffffff;
  width: 420px;
  padding: 48px 40px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  z-index: 1;
  
  // 表单项间距
  .el-form-item {
    margin-bottom: 24px;
    
    &:last-child {
      margin-bottom: 0;
    }
  }
  
  // 输入框样式
  .el-input {
    height: 40px;
    
    input {
      height: 40px;
      border: 1px solid #d9d9d9;
      border-radius: 2px;
      padding-left: 38px;
      transition: all 0.3s;
      
      &:focus {
        border-color: $primary-color;
        box-shadow: 0 0 0 2px rgba(24, 144, 255, 0.1);
      }
      
      &:hover {
        border-color: $primary-hover;
      }
      
      &::placeholder {
        color: rgba(0, 0, 0, 0.25);
      }
    }
  }
  
  // 输入框图标
  .input-icon {
    height: 39px;
    width: 14px;
    margin-left: 0px;
    color: rgba(0, 0, 0, 0.25);
    transition: color 0.3s;
  }
  
  .el-input:focus-within .input-icon {
    color: $primary-color;
  }
  
  // 按钮样式
  .el-button {
    border-radius: 2px;
    font-weight: 400;
    font-size: 14px;
    height: 40px;
    transition: all 0.3s;
    
    &--primary {
      background: $primary-color;
      border-color: $primary-color;
      
      &:hover {
        background: $primary-hover;
        border-color: $primary-hover;
      }
      
      &:active {
        background: $primary-active;
        border-color: $primary-active;
      }
    }
    
    &--success {
      background: #52c41a;
      border-color: #52c41a;
      
      &:hover {
        background: #73d13d;
        border-color: #73d13d;
      }
    }
  }
  
  // 复选框样式
  .el-checkbox {
    .el-checkbox__label {
      color: rgba(0, 0, 0, 0.65);
      font-size: 14px;
    }
    
    .el-checkbox__input.is-checked .el-checkbox__inner {
      background-color: $primary-color;
      border-color: $primary-color;
    }
    
    .el-checkbox__inner:hover {
      border-color: $primary-color;
    }
  }
}

// ==================== 标题样式 ====================
.title {
  margin: 0px auto 32px auto;
  text-align: center;
  color: rgba(0, 0, 0, 0.85);
  font-size: 26px;
  font-weight: 600;
  letter-spacing: 0.5px;
}

// ==================== 验证码样式 ====================
.login-code {
  width: 33%;
  height: 40px;
  float: right;
  
  img {
    cursor: pointer;
    vertical-align: middle;
    border: 1px solid #d9d9d9;
    border-radius: 2px;
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: border-color 0.3s;
    
    &:hover {
      border-color: $primary-color;
    }
  }
}

.login-code-img {
  height: 40px;
  padding-left: 12px;
}

// ==================== 提示信息样式 ====================
.login-tip {
  font-size: 13px;
  text-align: center;
  color: rgba(0, 0, 0, 0.45);
  margin-top: 16px;
}

// ==================== 页脚样式 ====================
.el-login-footer {
  height: 40px;
  line-height: 40px;
  position: fixed;
  bottom: 0;
  width: 100%;
  text-align: center;
  color: rgba(0, 0, 0, 0.45);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  font-size: 12px;
  background: #ffffff;
  z-index: 10;
}

// ==================== 响应式设计 ====================
@media (max-width: 768px) {
  .login-form {
    width: 90%;
    padding: 32px 24px;
  }
  
  .title {
    font-size: 22px;
    margin-bottom: 24px;
  }
}

@media (max-width: 576px) {
  .login-form {
    width: 95%;
    padding: 24px 16px;
  }
  
  .title {
    font-size: 20px;
    margin-bottom: 20px;
  }
  
  .el-button {
    width: 100% !important;
    margin-left: 0 !important;
    margin-bottom: 12px;
  }
}
</style>