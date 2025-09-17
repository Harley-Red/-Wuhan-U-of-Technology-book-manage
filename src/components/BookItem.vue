<template>
  <el-card shadow="hover" class="book-item-card">
    <div class="book-item">
      <img
        v-if="book.cover"
        :src="book.cover"
        alt="封面"
        class="book-cover"
      />
      <div class="book-info">
        <div class="book-title">{{ book.name }}</div>
        <div class="book-meta">作者：{{ book.author || '未知' }}</div>
        <div class="book-meta">ISBN：{{ book.isbn || '无' }}</div>
        <div class="book-meta">出版社：{{ book.publisher || '无' }}</div>
        <el-button type="danger" size="small" @click="$emit('remove')">删除</el-button>
      </div>
    </div>
  </el-card>
</template>

<script lang="ts">
import { defineComponent, PropType } from 'vue';

export default defineComponent({
  name: 'BookItem',
  props: {
    book: {
      type: Object as PropType<{
        name: string;
        author?: string;
        isbn?: string;
        publisher?: string;
        cover?: string;
      }>,
      required: true
    }
  }
});
</script>

<style scoped>
.book-item {
  display: flex;
  align-items: flex-start;
}
.book-cover {
  width: 80px;
  height: 110px;
  object-fit: cover;
  border-radius: 4px;
  margin-right: 18px;
  background: #f2f2f2;
}
.book-info {
  flex: 1;
}
.book-title {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 6px;
}
.book-meta {
  color: #666;
  font-size: 14px;
  margin-bottom: 2px;
}
.book-item-card {
  margin-bottom: 18px;
}
</style>