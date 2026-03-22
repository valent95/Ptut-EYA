<template>
  <div class="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
    <div class="flex justify-between items-center mb-2">
      <h2 class="text-xl font-bold text-[#1c0845]">Périodes d'évaluation</h2>
      <span class="text-sm text-[#5f527a] font-medium">0 session(s) active(s)</span>
    </div>

    <div class="space-y-4">
      <div v-for="course in courses" :key="course.code" 
           class="bg-white p-5 rounded-2xl border border-[#e4e0eb66] shadow-sm flex items-center justify-between hover:shadow-md transition-all group">
        
        <div class="flex items-center gap-5">
          <div class="w-12 h-12 bg-[#2f0d73] rounded-xl flex items-center justify-center text-white shadow-lg shadow-purple-900/10">
            <BookOpen class="h-6 w-6" />
          </div>
          
          <div>
            <div class="flex items-center gap-2">
              <h3 class="text-base font-bold text-[#1c0845]">{{ course.code }} — {{ course.name }}</h3>
            </div>
            <div class="flex items-center gap-3 mt-1">
              <span class="text-xs text-[#5f527a] flex items-center gap-1">
                <User class="h-3 w-3" /> {{ course.teacher }}
              </span>
              <span v-if="course.dateRange" class="text-xs text-[#5f527a] flex items-center gap-1">
                <Calendar class="h-3 w-3" /> {{ course.dateRange }}
              </span>
            </div>
          </div>
        </div>

        <div class="flex items-center gap-6">
          <div :class="[
            'flex items-center gap-1.5 px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-wider border',
            statusStyles[course.status].bg
          ]">
            <component :is="statusStyles[course.status].icon" class="h-3 w-3" />
            {{ course.status }}
          </div>

          <button 
            @click="openPlanningModal(course)"
            class="flex items-center gap-2 px-5 py-2 rounded-xl border-2 border-[#2f0d73] text-[#2f0d73] text-sm font-bold hover:bg-[#2f0d73] hover:text-white transition-all active:scale-95"
          >
            <CalendarPlus class="h-4 w-4" />
            Planifier
          </button>
        </div>
      </div>
    </div>

    <Transition name="fade">
      <div v-if="isModalOpen" class="fixed inset-0 z-[100] flex items-center justify-center p-4 bg-[#1c084566] backdrop-blur-sm">
        <div class="bg-white w-full max-w-lg rounded-[32px] shadow-2xl p-8 relative animate-in zoom-in-95 duration-200">
          <button @click="isModalOpen = false" class="absolute top-6 right-6 text-[#5f527a] hover:bg-gray-100 p-2 rounded-full transition-colors">
            <X class="h-5 w-5" />
          </button>

          <div class="flex items-center gap-3 mb-2">
            <div class="p-2 bg-purple-50 rounded-lg text-[#2f0d73]">
              <CalendarDays class="h-5 w-5" />
            </div>
            <h3 class="text-xl font-bold text-[#1c0845]">Planifier la session</h3>
          </div>
          
          <p class="text-sm font-bold text-[#5f527a] mb-6">
            {{ selectedCourse?.code }} — {{ selectedCourse?.name }}
          </p>

          <div class="space-y-6">
            <div>
              <label class="block text-[10px] font-black text-[#5f527a] uppercase tracking-widest mb-2">Statut actuel</label>
              <div class="inline-flex items-center gap-1.5 px-3 py-1 bg-gray-100 text-[#5f527a] rounded-full text-[10px] font-bold border border-gray-200">
                <Clock class="h-3 w-3" /> Non planifié
              </div>
            </div>

            <div class="grid grid-cols-2 gap-4">
              <div>
                <label class="block text-[10px] font-black text-[#5f527a] uppercase tracking-widest mb-2">Date d'ouverture</label>
                <div class="relative">
                  <Calendar class="absolute left-3 top-1/2 -translate-y-1/2 h-4 w-4 text-[#5f527a]" />
                  <input type="date" class="w-full pl-10 pr-4 py-3 bg-[#f8f7fa] border border-[#e4e0eb] rounded-xl text-sm outline-none focus:ring-2 focus:ring-purple-500/20" />
                </div>
              </div>
              <div>
                <label class="block text-[10px] font-black text-[#5f527a] uppercase tracking-widest mb-2">Date de clôture</label>
                <div class="relative">
                  <Calendar class="absolute left-3 top-1/2 -translate-y-1/2 h-4 w-4 text-[#5f527a]" />
                  <input type="date" class="w-full pl-10 pr-4 py-3 bg-[#f8f7fa] border border-[#e4e0eb] rounded-xl text-sm outline-none focus:ring-2 focus:ring-purple-500/20" />
                </div>
              </div>
            </div>

            <div class="flex justify-end gap-3 pt-4">
              <button @click="isModalOpen = false" class="px-6 py-2.5 text-sm font-bold text-[#5f527a] hover:bg-gray-50 rounded-xl transition-colors">
                Annuler
              </button>
              <button class="px-8 py-2.5 bg-[#2f0d73] text-white text-sm font-bold rounded-xl shadow-lg shadow-purple-900/20 hover:bg-[#1c0845] transition-all flex items-center gap-2">
                <Save class="h-4 w-4" />
                Enregistrer
              </button>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { 
  BookOpen, User, Calendar, CalendarPlus, CheckCircle2, 
  Clock, XCircle, X, CalendarDays, Save 
} from 'lucide-vue-next';

// Statuts et styles correspondants
const statusStyles = {
  'Planifié': { bg: 'bg-emerald-50 text-emerald-600 border-emerald-100', icon: CheckCircle2 },
  'Non planifié': { bg: 'bg-gray-50 text-gray-500 border-gray-100', icon: Clock },
  'Terminé': { bg: 'bg-red-50 text-red-600 border-red-100', icon: XCircle }
};

// Données fictives basées sur la maquette
const courses = ref([
  { code: 'MAT501', name: 'Mathématiques Appliquées', teacher: 'Dr. Martin', status: 'Planifié', dateRange: '10 févr. → 28 févr. 2026' },
  { code: 'INF502', name: 'Base de Données', teacher: 'Prof. Leroy', status: 'Planifié', dateRange: '01 mars → 20 mars 2026' },
  { code: 'MAN501', name: 'Gestion de Projet', teacher: 'Prof. Moreau', status: 'Planifié', dateRange: '15 févr. → 15 mars 2026' },
  { code: 'STA501', name: 'Statistiques Avancées', teacher: 'Prof. Dupont', status: 'Non planifié', dateRange: null },
  { code: 'LAN501', name: 'Anglais Technique', teacher: 'Mrs. Smith', status: 'Non planifié', dateRange: null },
  { code: 'INF501', name: 'Programmation Orientée Objet', teacher: 'Dr. Bernard', status: 'Terminé', dateRange: '15 janv. → 01 févr. 2026' }
]);

const isModalOpen = ref(false);
const selectedCourse = ref(null);

const openPlanningModal = (course) => {
  selectedCourse.value = course;
  isModalOpen.ref = true;
};
</script>

<style scoped>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>