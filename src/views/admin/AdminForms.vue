<template>
  <div class="space-y-8 animate-in fade-in slide-in-from-bottom-4 duration-500">
    <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
      <div>
        <h2 class="text-xl font-bold text-[#1c0845]">Gestion des questionnaires</h2>
        <p class="text-sm text-[#5f527a] font-medium">Créez et personnalisez les questionnaires d'évaluation.</p>
      </div>
      
      <button class="flex items-center gap-2 px-6 py-3 rounded-xl bg-[#2f0d73] text-white text-sm font-bold hover:bg-[#1c0845] shadow-lg shadow-purple-900/20 transition-all active:scale-95">
        <Plus class="h-5 w-5" />
        Nouveau questionnaire
      </button>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <div v-for="form in forms" :key="form.id" 
           class="bg-white p-6 rounded-[32px] border border-[#e4e0eb66] shadow-sm hover:shadow-md transition-all group flex flex-col justify-between">
        
        <div>
          <div class="flex justify-between items-start mb-6">
            <div class="w-12 h-12 bg-purple-50 rounded-2xl flex items-center justify-center text-[#7c3aed]">
              <ClipboardList class="h-6 w-6" />
            </div>
            <div class="px-3 py-1 bg-emerald-50 text-emerald-600 rounded-full text-[10px] font-black uppercase tracking-widest border border-emerald-100">
              Actif
            </div>
          </div>
          
          <h3 class="text-lg font-bold text-[#1c0845] mb-2">{{ form.title }}</h3>
          <p class="text-sm text-[#5f527a] mb-6 line-clamp-2 leading-relaxed">
            {{ form.description }}
          </p>

          <div class="flex items-center gap-4 mb-8">
            <div class="flex items-center gap-1.5 text-xs text-[#5f527a] font-bold">
              <ListChecks class="h-4 w-4 text-[#7c3aed]" />
              {{ form.questionsCount }} questions
            </div>
            <div class="flex items-center gap-1.5 text-xs text-[#5f527a] font-bold">
              <Calendar class="h-4 w-4 text-[#7c3aed]" />
              Modifié le {{ form.updatedAt }}
            </div>
          </div>
        </div>

        <div class="flex gap-3">
          <button class="flex-1 py-2.5 rounded-xl border border-[#e4e0eb] text-[#1c0845] text-xs font-bold hover:bg-gray-50 transition-all">
            Modifier
          </button>
          <button class="px-4 py-2.5 rounded-xl border border-[#e4e0eb] text-[#5f527a] hover:text-red-600 hover:bg-red-50 transition-all">
            <Trash2 class="h-4 w-4" />
          </button>
        </div>
      </div>
    </div>

    <div class="bg-indigo-50/50 border border-indigo-100 p-6 rounded-[24px] flex items-start gap-4 mt-8">
      <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center border border-indigo-100 shrink-0">
        <Sparkles class="h-5 w-5 text-[#7c3aed]" />
      </div>
      <div>
        <h5 class="text-sm font-bold text-[#1c0845] mb-1">Types de questions supportés</h5>
        <p class="text-xs text-[#5f527a] leading-relaxed">
          Vous pouvez ajouter des échelles de Likert (Tout à fait d'accord...), des choix multiples, ou des zones de texte libre pour les retours qualitatifs.
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { Plus, ClipboardList, Trash2, ListChecks, Calendar, Sparkles } from 'lucide-vue-next';

const forms = [
  { 
    id: 1, 
    title: 'Évaluation Standard ISIS', 
    description: 'Questionnaire générique utilisé pour la majorité des modules de cours (Clarté, supports, charge de travail).', 
    questionsCount: 5, 
    updatedAt: '12/02/2026' 
  },
  { 
    id: 2, 
    title: 'Évaluation Stage', 
    description: 'Formulaire spécifique pour les retours sur les périodes d\'immersion professionnelle.', 
    questionsCount: 12, 
    updatedAt: '05/01/2026' 
  }
];
</script>