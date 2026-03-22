<template>
  <div class="space-y-8 animate-in fade-in slide-in-from-bottom-4 duration-500">
    <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
      <div>
        <h2 class="text-xl font-bold text-[#1c0845]">Gestion des enseignements</h2>
        <p class="text-sm text-[#5f527a] font-medium">Configurez les matières, UE et associations enseignants.</p>
      </div>
      
      <button class="flex items-center gap-2 px-6 py-3 rounded-xl bg-[#2f0d73] text-white text-sm font-bold hover:bg-[#1c0845] shadow-lg shadow-purple-900/20 transition-all active:scale-95">
        <Plus class="h-5 w-5" />
        Nouvelle matière
      </button>
    </div>

    <div class="grid grid-cols-1 gap-6">
      <div v-for="ue in teachingUnits" :key="ue.code" 
           class="bg-white rounded-[32px] border border-[#e4e0eb66] shadow-sm overflow-hidden">
        
        <div class="p-6 border-b border-[#e4e0eb66] bg-[#fcfbfc] flex items-center justify-between">
          <div class="flex items-center gap-5">
            <div class="w-12 h-12 rounded-xl flex items-center justify-center text-white shadow-md bg-gradient-to-br from-[#4f46e5] via-[#7c3aed] to-[#d946ef]">
              <component :is="ue.icon" class="w-6 h-6" />
            </div>
            <div>
              <p class="text-[10px] font-black text-[#8b5cf6] uppercase tracking-[0.15em] mb-0.5">{{ ue.code }}</p>
              <h3 class="text-lg font-bold text-[#1c0845]">{{ ue.title }}</h3>
            </div>
          </div>
          <button class="p-2 hover:bg-gray-100 rounded-lg transition-colors text-[#5f527a]">
            <Settings2 class="h-5 w-5" />
          </button>
        </div>

        <div class="p-4 space-y-2">
          <div v-for="subject in ue.subjects" :key="subject.code" 
               class="flex items-center justify-between p-4 rounded-2xl hover:bg-[#f8f7fa] transition-all group border border-transparent hover:border-[#e4e0eb]">
            <div class="flex items-center gap-4">
              <div class="w-10 h-10 bg-white border border-[#e4e0eb] rounded-xl flex items-center justify-center text-[#2f0d73]">
                <BookOpen class="h-5 w-5" />
              </div>
              <div>
                <h4 class="text-sm font-bold text-[#1c0845]">{{ subject.name }}</h4>
                <div class="flex items-center gap-2 mt-0.5">
                  <span class="text-[10px] font-bold text-[#8b5cf6] uppercase tracking-wider">{{ subject.code }}</span>
                  <span class="text-gray-300">•</span>
                  <span class="text-xs text-[#5f527a] font-medium">{{ subject.teacher }}</span>
                </div>
              </div>
            </div>

            <div class="flex items-center gap-2 opacity-0 group-hover:opacity-100 transition-opacity">
              <button class="p-2 text-[#5f527a] hover:text-[#7c3aed] hover:bg-purple-50 rounded-lg transition-all">
                <Edit3 class="h-4 w-4" />
              </button>
              <button class="p-2 text-[#5f527a] hover:text-red-600 hover:bg-red-50 rounded-lg transition-all">
                <Trash2 class="h-4 w-4" />
              </button>
            </div>
          </div>
          
          <button class="w-full py-3 mt-2 border-2 border-dashed border-[#e4e0eb] rounded-2xl text-[#5f527a] text-xs font-bold hover:border-[#7c3aed66] hover:text-[#7c3aed] hover:bg-purple-50/30 transition-all flex items-center justify-center gap-2">
            <Plus class="h-4 w-4" /> Ajouter une matière à {{ ue.code }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { Plus, BookOpen, Settings2, Edit3, Trash2, Terminal, Brain, BarChart3, BookText } from 'lucide-vue-next';

// Données fictives basées sur ModulesPages.vue
const teachingUnits = [
  { 
    id: 1, 
    code: 'UE501', 
    title: 'Fondamentaux', 
    icon: BookText,
    subjects: [
      { code: 'MAT501', name: 'Mathématiques Appliquées', teacher: 'Dr. Martin' },
      { code: 'STA501', name: 'Statistiques Avancées', teacher: 'Mme. Dupont' }
    ]
  },
  { 
    id: 2, 
    code: 'UE502', 
    title: 'Informatique', 
    icon: Terminal,
    subjects: [
      { code: 'INF501', name: 'POO Java', teacher: 'Dr. Bernard' },
      { code: 'INF502', name: 'Base de Données', teacher: 'M. Leroy' }
    ]
  },
  {
    id: 3,
    code: 'UE503',
    title: 'Langues & Communication',
    icon: Brain,
    subjects: [
      { code: 'LAN501', name: 'Anglais Technique', teacher: 'Mrs. Smith' }
    ]
  }
];
</script>