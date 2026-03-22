<template>
  <div class="space-y-8 animate-in fade-in slide-in-from-bottom-4 duration-500">
    <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
      <h2 class="text-xl font-bold text-[#1c0845]">Gestion des étudiants</h2>
      
      <div class="flex items-center gap-3">
        <button class="flex items-center gap-2 px-5 py-2.5 rounded-xl border border-[#2f0d73] text-[#2f0d73] text-sm font-bold hover:bg-gray-50 transition-all active:scale-95">
          <Upload class="h-4 w-4" />
          Importer CSV/Excel
        </button>
        <button class="flex items-center gap-2 px-5 py-2.5 rounded-xl bg-[#2f0d73] text-white text-sm font-bold hover:bg-[#1c0845] shadow-lg shadow-purple-900/20 transition-all active:scale-95">
          <Plus class="h-5 w-5" />
          Ajouter un étudiant
        </button>
      </div>
    </div>

    <div 
      @dragover.prevent="isDragging = true" 
      @dragleave.prevent="isDragging = false"
      @drop.prevent="handleDrop"
      :class="[
        'relative group border-2 border-dashed rounded-[32px] p-16 flex flex-col items-center justify-center transition-all duration-300',
        isDragging ? 'border-[#7c3aed] bg-purple-50' : 'border-[#e4e0eb] bg-white hover:border-[#7c3aed66]'
      ]"
    >
      <div :class="[
        'w-20 h-20 rounded-2xl flex items-center justify-center mb-6 transition-colors',
        isDragging ? 'bg-[#7c3aed] text-white' : 'bg-[#f8f7fa] text-[#5f527a] group-hover:bg-purple-50 group-hover:text-[#7c3aed]'
      ]">
        <FileSpreadsheet class="h-10 w-10" />
      </div>

      <h3 class="text-xl font-bold text-[#1c0845] mb-2 text-center">
        Glissez-déposez votre fichier ici
      </h3>
      <p class="text-sm text-[#5f527a] mb-8 text-center font-medium">
        Formats acceptés : CSV, Excel (.xlsx, .xls)
      </p>

      <button 
        @click="$refs.fileInput.click()"
        class="px-8 py-3 rounded-xl border-2 border-[#2f0d73] text-[#2f0d73] text-sm font-black hover:bg-[#2f0d73] hover:text-white transition-all shadow-sm"
      >
        Parcourir les fichiers
      </button>

      <input 
        type="file" 
        ref="fileInput" 
        class="hidden" 
        accept=".csv, .xlsx, .xls"
        @change="handleFileSelect"
      />
    </div>

    <div class="bg-[#f8f7fa] border border-[#e4e0eb66] rounded-2xl p-5 flex items-center gap-4">
      <div class="p-2 bg-white rounded-lg border border-[#e4e0eb66]">
        <Info class="h-5 w-5 text-[#2f0d73]" />
      </div>
      <p class="text-sm text-[#5f527a] font-medium leading-relaxed">
        <span class="font-bold text-[#1c0845]">Format attendu :</span> 
        Nom, Prénom, Email, Promotion (FIE1-5 ou FIA), Parcours (optionnel)
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { Upload, Plus, FileSpreadsheet, Info } from 'lucide-vue-next';

const isDragging = ref(false);
const fileInput = ref(null);

const handleDrop = (e) => {
  isDragging.value = false;
  const files = e.dataTransfer.files;
  if (files.length > 0) {
    console.log("Fichier déposé :", files[0].name);
    // Logique de traitement ici
  }
};

const handleFileSelect = (e) => {
  const file = e.target.files[0];
  if (file) {
    console.log("Fichier sélectionné :", file.name);
    // Logique de traitement ici
  }
};
</script>

<style scoped>
/* Petit effet d'oscillation pour l'icône lors du drag over */
@keyframes bounce-subtle {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-5px); }
}

.border-dashed.bg-purple-50 svg {
  animation: bounce-subtle 1s infinite ease-in-out;
}
</style>