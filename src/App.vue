<template>
  <el-container style="height: 100vh;">
    <el-header height="64px" style="background: #409EFF; color: #fff; padding: 0 40px;">
      <el-row align="middle" style="height: 100%;">
        <el-col :span="18">
          <div style="font-size: 26px; font-weight: bold; letter-spacing: 2px; display: flex; align-items: center;">
            <el-icon style="font-size: 30px; margin-right: 10px;"><Collection /></el-icon>
            武汉理工大学图书管理系统
          </div>
        </el-col>
        <el-col :span="6" style="text-align: right;">
          <el-dropdown>
            <span class="el-dropdown-link" style="cursor: pointer; color: #fff;">
              <el-avatar
                size="medium"
                src="https://api.dicebear.com/7.x/identicon/svg?seed=wtulib"
                style="vertical-align: middle; margin-right: 8px;"
              />
              <span>欢迎您，管理员</span>
              <el-icon style="vertical-align: middle; margin-left: 4px;"><ArrowDown /></el-icon>
            </span>
            <template #dropdown>
              <el-dropdown-menu>
                <el-dropdown-item>个人中心</el-dropdown-item>
                <el-dropdown-item divided>退出登录</el-dropdown-item>
              </el-dropdown-menu>
            </template>
          </el-dropdown>
        </el-col>
      </el-row>
    </el-header>
    <el-container>
      <el-aside width="200px" style="background: #f0f2f5;">
        <el-menu
          :default-active="activeMenu"
          class="el-menu-vertical-demo"
          background-color="#f0f2f5"
          text-color="#333"
          active-text-color="#409EFF"
          @select="handleMenuSelect"
        >
          <el-menu-item index="book">
            <el-icon><Collection /></el-icon>
            <span>图书管理</span>
          </el-menu-item>
          <el-menu-item index="borrow">
            <el-icon><Notebook /></el-icon>
            <span>借阅管理</span>
          </el-menu-item>
          <el-menu-item index="user">
            <el-icon><User /></el-icon>
            <span>用户管理</span>
          </el-menu-item>
          <el-menu-item index="setting">
            <el-icon><Setting /></el-icon>
            <span>系统设置</span>
          </el-menu-item>
        </el-menu>
      </el-aside>
      <el-main>
        <div style="height: calc(100% - 80px)" >
          <component :is="currentComponent" />
        </div>
        <el-footer style="text-align: center; color: #888;">
          © 2025 武汉理工大学
        </el-footer>
      </el-main>
    </el-container>
  </el-container>
</template>

<script lang="ts">
import { defineComponent, ref, computed } from 'vue';
import BookManager from './components/BookManager.vue';
import UserManager from './components/UserManager.vue';
import BorrowManager from './components/BorrowManager.vue';

export default defineComponent({
  name: 'App',
  components: {
    BookManager,
    UserManager,
    BorrowManager
  },
  setup() {
    const activeMenu = ref('book');
    const currentComponent = computed(() => {
      switch (activeMenu.value) {
        case 'book':
          return 'BookManager';
        case 'borrow':
          return 'BorrowManager';
        case 'user':
          return 'UserManager';
        case 'setting':
          return {
            template: '<div>系统设置功能开发中...</div>'
          };
        default:
          return 'BookManager';
      }
    });
    const handleMenuSelect = (index: string) => {
      activeMenu.value = index;
    };
    return { activeMenu, currentComponent, handleMenuSelect };
  }
});
</script>

<style>
body {
  margin: 0;
  background: #f5f7fa;
}
</style>