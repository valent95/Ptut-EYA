<template>
  <div class="relative min-h-screen bg-[#fcfcfc]">
    <AdminSidebar />

    <main class="ml-64 p-8">
      <header class="flex justify-between items-center mb-8">
        <div>
          <h1 class="text-2xl font-bold text-[#1c0845]">Administration ISIS</h1>
          <p class="text-sm text-[#5f527a]">Gestion des évaluations et statistiques</p>
        </div>
        
        <div class="flex items-center gap-4">
          <div class="relative">
            <Search class="absolute left-3 top-1/2 -translate-y-1/2 h-4 w-4 text-gray-400" />
            <input type="text" placeholder="Rechercher..." class="pl-10 pr-4 py-2 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-purple-500/20" />
          </div>
          <button class="bg-[#2f0d73] text-white px-4 py-2 rounded-lg text-sm font-semibold flex items-center gap-2">
            <Download class="h-4 w-4" />
            Exporter Excel
          </button>
        </div>
      </header>

      <router-view />
    </main>
  </div>
</template>

<script setup>
import AdminSidebar from '../../components/admin/AdminSidebar.vue';
import { Search, Download } from 'lucide-vue-next';
</script>