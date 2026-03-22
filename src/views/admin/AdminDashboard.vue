<template>
  <div class="space-y-8 animate-in fade-in duration-500">
    <section class="bg-white p-6 rounded-2xl border border-[#e4e0eb66] shadow-sm flex flex-wrap items-end gap-4">
      <div class="flex-1 min-w-[200px]">
        <label class="block text-[10px] font-black text-[#5f527a] uppercase tracking-widest mb-2">Promotion</label>
        <select class="w-full p-2.5 bg-[#f8f7fa] border border-[#e4e0eb] rounded-xl text-sm text-[#1c0845] focus:ring-2 focus:ring-purple-500/20 outline-none transition-all">
          <option>Sélectionnez une Promo</option>
          <option v-for="p in ['FIE 1', 'FIE 2', 'FIE 3', 'FIE 4', 'FIE 5', 'FiA']" :key="p">{{ p }}</option>
        </select>
      </div>
      <div class="flex-1 min-w-[200px]">
        <label class="block text-[10px] font-black text-[#5f527a] uppercase tracking-widest mb-2">Unité d'Enseignement (UE)</label>
        <select class="w-full p-2.5 bg-[#f8f7fa] border border-[#e4e0eb] rounded-xl text-sm text-[#1c0845] focus:ring-2 focus:ring-purple-500/20 outline-none transition-all">
          <option>Sélectionnez une Unité</option>
        </select>
      </div>
      <div class="flex-1 min-w-[200px]">
        <label class="block text-[10px] font-black text-[#5f527a] uppercase tracking-widest mb-2">Matière</label>
        <select class="w-full p-2.5 bg-[#f8f7fa] border border-[#e4e0eb] rounded-xl text-sm text-[#1c0845] focus:ring-2 focus:ring-purple-500/20 outline-none transition-all">
          <option>Sélectionnez une Matière</option>
        </select>
      </div>
      <button class="px-6 py-2.5 border border-[#e4e0eb] rounded-xl text-sm font-bold text-[#5f527a] hover:bg-gray-50 flex items-center gap-2 transition-all active:scale-95">
        <RotateCcw class="h-4 w-4" />
        Réinitialiser
      </button>
    </section>

    <section class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
      <StatCard 
        title="Étudiants actifs"
        value="324"
        subtext="Toutes promotions confondues"
        :icon="Users"
        variant="primary"
        trend-value="+ 12%"
        trend-label="vs période précédente"
      />

      <StatCard 
        title="Enseignements"
        value="48"
        subtext="6 UE configurées"
        :icon="BookOpen"
      />

      <StatCard 
        title="Évaluations"
        value="892"
        subtext="Ce semestre"
        :icon="ClipboardList"
        trend-value="+ 8%"
        trend-label="vs période précédente"
      />

      <StatCard 
        title="Taux participation"
        value="87%"
        subtext="Moyenne globale"
        :icon="TrendingUp"
        variant="danger"
      />
    </section>

    <section class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      <div class="bg-white p-8 rounded-[32px] border border-[#e4e0eb66] shadow-sm">
        <h3 class="text-lg font-bold text-[#1c0845] mb-6">Taux de participation par promotion</h3>
        <div class="h-64">
          <Bar :data="participationData" :options="barOptions" />
        </div>
      </div>

      <div class="bg-white p-8 rounded-[32px] border border-[#e4e0eb66] shadow-sm">
        <h3 class="text-lg font-bold text-[#1c0845] mb-6">Évolution du score moyen</h3>
        <div class="h-64">
          <Line :data="evolutionData" :options="lineOptions" />
        </div>
      </div>
    </section>

    <section class="grid grid-cols-1 lg:grid-cols-3 gap-8">
      <div class="bg-white p-8 rounded-[32px] border border-[#e4e0eb66] shadow-sm flex flex-col">
        <h3 class="text-lg font-bold text-[#1c0845] mb-6">Répartition par UE</h3>
        <div class="flex-1 flex items-center justify-center min-h-[250px]">
          <Doughnut :data="ueData" :options="donutOptions" />
        </div>
      </div>

      <div class="lg:col-span-2 bg-white p-8 rounded-[32px] border border-[#e4e0eb66] shadow-sm">
        <div class="flex justify-between items-center mb-8">
          <h3 class="text-lg font-bold text-[#1c0845]">Dernières évaluations</h3>
          <button class="text-[#2f0d73] text-sm font-bold hover:translate-x-1 transition-transform flex items-center gap-1">
            Voir tout <ChevronRight class="h-4 w-4" />
          </button>
        </div>
        
        <div class="space-y-4">
          <div v-for="item in recentEvaluations" :key="item.id" 
               class="flex items-center justify-between p-4 rounded-2xl border border-transparent hover:border-[#e4e0eb] hover:bg-[#f8f7fa] transition-all group">
            <div class="flex items-center gap-4">
              <div class="w-12 h-12 bg-white border border-[#e4e0eb] rounded-xl flex items-center justify-center text-[#2f0d73] group-hover:bg-[#2f0d73] group-hover:text-white transition-colors">
                <BookOpen class="h-6 w-6" />
              </div>
              <div>
                <h4 class="text-sm font-bold text-[#1c0845]">{{ item.title }}</h4>
                <p class="text-xs text-[#5f527a]">{{ item.ue }}</p>
              </div>
            </div>
            
            <div class="flex items-center gap-12">
              <div class="hidden sm:block text-right">
                <p class="text-sm font-bold text-[#1c0845]">{{ item.responses }}/52</p>
                <p class="text-[10px] text-[#5f527a] font-medium uppercase tracking-tighter">réponses</p>
              </div>
              
              <div class="flex items-center gap-4">
                <div class="text-right">
                  <div class="text-sm font-black text-[#1c0845] flex items-baseline gap-0.5">
                    {{ item.score }} <span class="text-[10px] text-[#5f527a] font-normal">/5</span>
                  </div>
                </div>
                <div class="relative w-10 h-10 flex items-center justify-center">
                  <svg class="w-full h-full -rotate-90">
                    <circle cx="20" cy="20" r="18" fill="none" stroke="#e4e0eb" stroke-width="4" />
                    <circle cx="20" cy="20" r="18" fill="none" stroke="#2dd4bf" stroke-width="4" 
                            :stroke-dasharray="113" :stroke-dashoffset="113 - (113 * (item.responses / 52))" stroke-linecap="round" />
                  </svg>
                  <span class="absolute text-[8px] font-black">{{ Math.round((item.responses / 52) * 100) }}%</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { RotateCcw, Users, BookOpen, ClipboardList, TrendingUp, ChevronRight } from "lucide-vue-next";
import StatCard from '../../components/admin/StatCard.vue';
import { Bar, Line, Doughnut } from 'vue-chartjs';
import { 
  Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, 
  LinearScale, PointElement, LineElement, ArcElement 
} from 'chart.js';

ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale, PointElement, LineElement, ArcElement);

// --- Données des Graphiques (Simulées d'après la maquette) ---

const participationData = {
  labels: ['FIE 1', 'FIE 2', 'FIE 3', 'FIE 4', 'FIE 5', 'FiA'],
  datasets: [{
    data: [78, 85, 92, 88, 98, 82],
    backgroundColor: '#7c3aed',
    borderRadius: 6,
    barThickness: 30,
  }]
};

const barOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: { legend: { display: false } },
  scales: { 
    y: { beginAtZero: true, max: 100, ticks: { font: { size: 10 } } },
    x: { ticks: { font: { size: 10, weight: 'bold' } } }
  }
};

const evolutionData = {
  labels: ['Sept', 'Oct', 'Nov', 'Déc', 'Jan'],
  datasets: [{
    data: [3.8, 4.0, 4.2, 4.0, 4.3],
    borderColor: '#ef4444',
    backgroundColor: 'rgba(239, 68, 68, 0.1)',
    tension: 0.4,
    fill: true,
    pointRadius: 4,
    pointBackgroundColor: '#fff',
    pointBorderWidth: 2
  }]
};

const lineOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: { legend: { display: false } },
  scales: { y: { min: 3, max: 5 } }
};

const ueData = {
  labels: ['Informatique', 'Mathématiques', 'Langues', 'Management', 'Sciences'],
  datasets: [{
    data: [35, 20, 15, 20, 10],
    backgroundColor: ['#7c3aed', '#c084fc', '#fb7185', '#fbbf24', '#2dd4bf'],
    borderWidth: 0,
    cutout: '75%'
  }]
};

const donutOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { position: 'bottom', labels: { usePointStyle: true, font: { size: 10, weight: '600' } } }
  }
};

const recentEvaluations = [
  { id: 1, title: 'POO Java', ue: 'UE Info', responses: 45, score: 4.2 },
  { id: 2, title: 'Analyse', ue: 'UE Maths', responses: 38, score: 3.9 },
  { id: 3, title: 'Anglais', ue: 'UE Langues', responses: 50, score: 4.5 },
  { id: 4, title: 'Gestion Projet', ue: 'UE Management', responses: 42, score: 4.0 },
];
</script>