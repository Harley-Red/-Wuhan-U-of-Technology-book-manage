<template>
  <div style="width: 100%;">
    <h2>图书管理</h2>
    <div style="display: flex; align-items: center; margin-bottom: 20px;">
      <el-button type="primary" @click="dialogVisible = true" style="margin-right: 16px;">
        添加图书
      </el-button>
      <el-input
        v-model="search"
        placeholder="搜索书名、作者、ISBN、出版社"
        clearable
        style="max-width: 300px;"
        @input="handleSearch"
      >
        <template #prefix>
          <el-icon><Search /></el-icon>
        </template>
      </el-input>
    </div>

    <div class="book-list">
      <BookItem
        v-for="(book, idx) in filteredBooks"
        :key="idx"
        :book="book"
        @remove="removeBook(idx)"
      />
    </div>

    <el-dialog title="添加图书" v-model="dialogVisible" width="400px">
      <el-form :model="newBook" :rules="rules" ref="bookFormRef" label-width="80px">
        <el-form-item label="书名" prop="name" required>
          <el-input v-model="newBook.name" placeholder="请输入书名" />
        </el-form-item>
        <el-form-item label="作者" prop="author">
          <el-input v-model="newBook.author" placeholder="请输入作者" />
        </el-form-item>
        <el-form-item label="ISBN" prop="isbn">
          <el-input v-model="newBook.isbn" placeholder="请输入ISBN" />
        </el-form-item>
        <el-form-item label="出版社" prop="publisher">
          <el-input v-model="newBook.publisher" placeholder="请输入出版社" />
        </el-form-item>
        <el-form-item label="封面" prop="cover">
          <el-upload
            class="cover-uploader"
            :show-file-list="false"
            :before-upload="handleCoverUpload"
            accept="image/*"
          >
            <img v-if="newBook.cover" :src="newBook.cover" class="cover-preview" />
            <el-button v-else size="small" type="primary">上传封面</el-button>
          </el-upload>
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="submitForm">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script lang="ts">
import { defineComponent, reactive, ref, computed } from 'vue';
import type { FormInstance, FormRules } from 'element-plus';
import BookItem from './BookItem.vue';

interface Book {
  name: string;
  author?: string;
  isbn?: string;
  publisher?: string;
  cover?: string;
}

export default defineComponent({
  name: 'BookManager',
  components: { BookItem },
  setup() {
    const books = reactive<Book[]>([
      {
        name: 'Vue.js 入门',
        author: '尤雨溪',
        isbn: '9787115428028',
        publisher: '人民邮电出版社',
        cover: ''
      },
      {
        name: '深入浅出 Node.js',
        author: '朴灵',
        isbn: '9787115335500',
        publisher: '人民邮电出版社',
        cover: ''
      }
    ]);
    const dialogVisible = ref(false);
    const newBook = reactive<Book>({
      name: '',
      author: '',
      isbn: '',
      publisher: '',
      cover: ''
    });

    const bookFormRef = ref<FormInstance>();
    const rules: FormRules = {
      name: [
        { required: true, message: '请输入书名', trigger: 'blur' }
      ]
    };

    // 搜索相关
    const search = ref('');
    const filteredBooks = computed(() => {
      if (!search.value) return books;
      const keyword = search.value.trim().toLowerCase();
      return books.filter(book =>
        (book.name && book.name.toLowerCase().includes(keyword)) ||
        (book.author && book.author.toLowerCase().includes(keyword)) ||
        (book.isbn && book.isbn.toLowerCase().includes(keyword)) ||
        (book.publisher && book.publisher.toLowerCase().includes(keyword))
      );
    });
    function handleSearch() {
      // 这里可做防抖等优化
    }

    function submitForm() {
      bookFormRef.value?.validate((valid) => {
        if (valid) {
          books.push({ ...newBook });
          Object.assign(newBook, { name: '', author: '', isbn: '', publisher: '', cover: '' });
          dialogVisible.value = false;
        }
      });
    }

    function removeBook(index: number) {
      books.splice(index, 1);
    }

    // 处理封面上传（转为 base64）
    function handleCoverUpload(file: File) {
      const reader = new FileReader();
      reader.onload = (e) => {
        newBook.cover = e.target?.result as string;
      };
      reader.readAsDataURL(file);
      return false; // 阻止自动上传
    }

    return {
      books,
      newBook,
      dialogVisible,
      bookFormRef,
      rules,
      submitForm,
      removeBook,
      handleCoverUpload,
      search,
      filteredBooks,
      handleSearch
    };
  }
});
</script>

<style scoped>
.book-list {
  display: flex;
  flex-wrap: wrap;
  gap: 18px;
}
.cover-uploader {
  display: flex;
  align-items: center;
}
.cover-preview {
  width: 80px;
  height: 110px;
  object-fit: cover;
  border-radius: 4px;
  border: 1px solid #eee;
}
</style>