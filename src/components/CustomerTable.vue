<template>
  <div>
    <div style="margin-bottom: 20px; display: flex; gap: 10px;">
      <el-input v-model="search" placeholder="请输入客户名称" clearable />
      <el-button type="primary">上传</el-button>
      <el-button type="success">新增</el-button>
    </div>

    <el-table :data="filteredData" style="width: 100%">
      <el-table-column prop="id" label="客户 ID" width="120" />
      <el-table-column prop="name" label="客户名称" />
      <el-table-column prop="type" label="客户类型" />
      <el-table-column prop="source" label="客户来源" />
      <el-table-column label="操作">
        <template #default="scope">
          <el-button type="text" size="small">编辑</el-button>
          <el-button type="text" size="small" danger>删除</el-button>
        </template>
      </el-table-column>
    </el-table>
  </div>
</template>

<script>
export default {
  name: 'CustomerTable',
  data() {
    return {
      search: '',
      customers: [
        { id: 1, name: '客户 A', type: '企业', source: '线下推荐' },
        { id: 2, name: '客户 B', type: '个人', source: '网站注册' },
        { id: 3, name: '客户 C', type: '企业', source: '广告推广' }
      ]
    }
  },
  computed: {
    filteredData() {
      return this.customers.filter(c => c.name.includes(this.search))
    }
  }
}
</script>