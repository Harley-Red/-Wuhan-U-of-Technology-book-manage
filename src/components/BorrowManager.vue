<template>
  <div>
    <h2>借阅管理</h2>
    <el-button type="primary" @click="dialogVisible = true" style="margin-bottom: 20px;">
      新增借阅
    </el-button>
    <el-table :data="records" style="width: 100%;">
      <el-table-column prop="bookName" label="书名" />
      <el-table-column prop="borrower" label="借阅人" />
      <el-table-column prop="borrowDate" label="借阅日期" />
      <el-table-column prop="returnDate" label="归还日期" />
      <el-table-column label="操作" width="120">
        <template #default="scope">
          <el-button
            v-if="!scope.row.returnDate"
            type="success"
            size="small"
            @click="returnBook(scope.$index)"
          >归还</el-button>
        </template>
      </el-table-column>
    </el-table>

    <el-dialog title="新增借阅" v-model="dialogVisible" width="400px">
      <el-form :model="form" :rules="rules" ref="formRef" label-width="80px">
        <el-form-item label="书名" prop="bookName">
          <el-input v-model="form.bookName" placeholder="请输入书名" />
        </el-form-item>
        <el-form-item label="借阅人" prop="borrower">
          <el-input v-model="form.borrower" placeholder="请输入借阅人" />
        </el-form-item>
        <el-form-item label="借阅日期" prop="borrowDate">
          <el-date-picker
            v-model="form.borrowDate"
            type="date"
            placeholder="选择日期"
            style="width: 100%;"
          />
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
import { defineComponent, reactive, ref } from 'vue';
import type { FormInstance, FormRules } from 'element-plus';

interface BorrowRecord {
  bookName: string;
  borrower: string;
  borrowDate: string;
  returnDate?: string;
}

export default defineComponent({
  name: 'BorrowManager',
  setup() {
    const records = reactive<BorrowRecord[]>([
      {
        bookName: 'Vue.js 入门',
        borrower: '张三',
        borrowDate: '2025-09-01',
        returnDate: ''
      }
    ]);
    const dialogVisible = ref(false);
    const form = reactive<BorrowRecord>({
      bookName: '',
      borrower: '',
      borrowDate: '',
      returnDate: ''
    });
    const formRef = ref<FormInstance>();
    const rules: FormRules = {
      bookName: [{ required: true, message: '请输入书名', trigger: 'blur' }],
      borrower: [{ required: true, message: '请输入借阅人', trigger: 'blur' }],
      borrowDate: [{ required: true, message: '请选择借阅日期', trigger: 'change' }]
    };

    function submitForm() {
      formRef.value?.validate((valid) => {
        if (valid) {
          records.push({ ...form });
          Object.assign(form, { bookName: '', borrower: '', borrowDate: '', returnDate: '' });
          dialogVisible.value = false;
        }
      });
    }

    function returnBook(index: number) {
      records[index].returnDate = new Date().toISOString().slice(0, 10);
    }

    return {
      records,
      dialogVisible,
      form,
      formRef,
      rules,
      submitForm,
      returnBook
    };
  }
});
</script>