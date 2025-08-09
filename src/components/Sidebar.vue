<template>
  <el-menu default-active="1" class="el-menu-vertical-demo" style="width: 200px; height: 100vh;">
    <el-menu-item index="1">
      <span>📊 Dashboard</span>
    </el-menu-item>
    <el-menu-item index="2">
      <span>👥 Customer</span>
    </el-menu-item>
  </el-menu>
</template>

<script>
export default {
  name: 'AppSidebar'  // ❗原来是 'Sidebar'
}
</script>

<style scoped>
.el-menu-vertical-demo {
  border-right: none;
}
</style>