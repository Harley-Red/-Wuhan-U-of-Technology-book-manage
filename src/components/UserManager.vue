<template>
  <div>
    <h2>用户管理</h2>
    <el-button type="primary" @click="showRegister = true" style="margin-bottom: 20px;">
      注册新用户
    </el-button>
    <!-- 这里可以展示用户列表等内容 -->

    <AuthDialog
      v-model="showRegister"
      :model-value="showRegister"
      @login="handleRegister"
    />
  </div>
</template>

<script lang="ts">
import { defineComponent, ref } from 'vue';
import AuthDialog from './AuthDialog.vue';

export default defineComponent({
  name: 'UserManager',
  components: { AuthDialog },
  setup() {
    const showRegister = ref(false);

    function handleRegister(user: { username: string }) {
      // 这里可以添加用户注册后的逻辑，比如添加到用户列表
      showRegister.value = false;
      // 提示注册成功
      // ElMessage.success('注册成功');
    }

    return { showRegister, handleRegister };
  }
});
</script>