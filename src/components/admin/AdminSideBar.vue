<script setup>
import { LayoutDashboard, Users, BookOpen, ClipboardList, Calendar, LogOut } from "lucide-vue-next";
import { useRouter, useRoute } from 'vue-router';

const router = useRouter();
const route = useRoute();

const menuItems = [
  { icon: LayoutDashboard, label: "Tableau de bord", route: "/admin" },
  { icon: Users, label: "Étudiants", route: "/admin/students" },
  { icon: BookOpen, label: "Enseignements", route: "/admin/courses" },
  { icon: ClipboardList, label: "Questionnaires", route: "/admin/forms" },
  { icon: Calendar, label: "Périodes", route: "/admin/periodes" },
];
</script>

<template>
  <aside class="fixed top-0 left-0 w-64 h-screen bg-white border-r border-[#e4e0eb66] flex flex-col z-50">
    <div class="p-8">
      <img src="/isis-2.png" alt="Logo" class="h-10 w-auto" />
    </div>

    <nav class="flex-1 px-4 space-y-1">
      <button
        v-for="item in menuItems"
        :key="item.label"
        @click="router.push(item.route)"
        :class="[
          'flex items-center gap-3 w-full h-11 px-4 rounded-xl font-medium text-sm transition-all',
          route.path === item.route ? 'bg-[#2f0d73] text-white' : 'text-[#5f527a] hover:bg-gray-50'
        ]"
      >
        <component :is="item.icon" class="h-5 w-5" />
        {{ item.label }}
      </button>
    </nav>
  </aside>
</template>