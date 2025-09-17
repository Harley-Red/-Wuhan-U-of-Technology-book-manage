<template>
  <div class="hello">
    <h1>欢迎来到我的 Vue 应用!</h1>
    <p>这是一个使用 Vue 和 Element UI 构建的示例项目。</p>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue';

export default defineComponent({
  name: 'HelloWorld',
});
</script>

<style scoped>
.hello {
  text-align: center;
  margin-top: 20px;
}
</style>