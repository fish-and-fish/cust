<script>
import AppSidebar from './components/Sidebar.vue'
import AppHeader from './components/Header.vue'
import CustomerTable from './components/CustomerTable.vue'

export default {
  components: {
    AppSidebar,
    AppHeader,
    CustomerTable
  }
}
</script>

<template>
  <div id="app" style="display: flex; height: 100vh;">
    <AppSidebar />
    <div style="flex: 1; display: flex; flex-direction: column;">
      <AppHeader />
      <div style="padding: 20px; flex: 1;">
        <CustomerTable />
      </div>
    </div>
  </div>
</template>