<template>
  <el-dialog
    :title="isLogin ? '用户登录' : '用户注册'"
    v-model="visible"
    width="350px"
    :close-on-click-modal="false"
    :show-close="false"
    align-center
  >
    <el-form :model="form" :rules="rules" ref="formRef" label-width="70px">
      <el-form-item label="用户名" prop="username">
        <el-input v-model="form.username" autocomplete="off" />
      </el-form-item>
      <el-form-item label="密码" prop="password">
        <el-input v-model="form.password" type="password" autocomplete="off" />
      </el-form-item>
      <el-form-item v-if="!isLogin" label="确认密码" prop="confirm">
        <el-input v-model="form.confirm" type="password" autocomplete="off" />
      </el-form-item>
    </el-form>
    <template #footer>
      <el-button type="primary" @click="handleSubmit">{{ isLogin ? '登录' : '注册' }}</el-button>
      <el-button type="text" @click="toggleMode">
        {{ isLogin ? '没有账号？注册' : '已有账号？登录' }}
      </el-button>
    </template>
  </el-dialog>
</template>

<script lang="ts">
import { defineComponent, ref, reactive, watch, toRefs } from 'vue';
import type { FormInstance, FormRules } from 'element-plus';

export default defineComponent({
  name: 'AuthDialog',
  props: {
    modelValue: Boolean
  },
  emits: ['update:modelValue', 'login'],
  setup(props, { emit }) {
    const visible = ref(props.modelValue);
    watch(() => props.modelValue, v => visible.value = v);
    watch(visible, v => emit('update:modelValue', v));

    const isLogin = ref(true);
    const form = reactive({
      username: '',
      password: '',
      confirm: ''
    });
    const formRef = ref<FormInstance>();
    const rules: FormRules = {
      username: [{ required: true, message: '请输入用户名', trigger: 'blur' }],
      password: [{ required: true, message: '请输入密码', trigger: 'blur' }],
      confirm: [
        { required: false, validator: (rule, value, callback) => {
          if (!isLogin.value && value !== form.password) {
            callback(new Error('两次输入密码不一致'));
          } else {
            callback();
          }
        }, trigger: 'blur' }
      ]
    };

    function handleSubmit() {
      formRef.value?.validate((valid) => {
        if (valid) {
          if (isLogin.value) {
            // 登录逻辑（此处仅演示，实际应调用后端接口）
            emit('login', { username: form.username });
            visible.value = false;
          } else {
            // 注册逻辑（此处仅演示，实际应调用后端接口）
            emit('login', { username: form.username });
            visible.value = false;
          }
        }
      });
    }
    function toggleMode() {
      isLogin.value = !isLogin.value;
      form.password = '';
      form.confirm = '';
    }

    return { visible, isLogin, form, formRef, rules, handleSubmit, toggleMode };
  }
});
</script>