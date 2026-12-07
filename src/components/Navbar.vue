<template>
  <div class="navbar">
    <!-- Branding -->
    <div class="navbar-brand">
      <div class="brand-icon">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
          <line x1="16" y1="2" x2="16" y2="6"></line>
          <line x1="8" y1="2" x2="8" y2="6"></line>
          <line x1="3" y1="10" x2="21" y2="10"></line>
        </svg>
      </div>
      <div class="brand-text-wrap">
        <span class="brand-text">Sistema SA</span>
        <span class="brand-subtext">Gestão de Espaços</span>
      </div>
    </div>

    <div class="nav-section-label">Menu Principal</div>

    <button 
      v-if="isAdmin"
      class="nav-btn" 
      :class="{ active: abaAtiva === 'cadastro' }" 
      @click="mudarAba('cadastro')"
      title="Novo Agendamento"
    >
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"></path><path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"></path></svg>
      <span class="nav-label">Novo Agendamento</span>
    </button>
    <button 
      class="nav-btn" 
      :class="{ active: abaAtiva === 'visualizacao' }" 
      @click="mudarAba('visualizacao')"
      title="Consultar Cronograma"
    >
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect><line x1="16" y1="2" x2="16" y2="6"></line><line x1="8" y1="2" x2="8" y2="6"></line><line x1="3" y1="10" x2="21" y2="10"></line></svg>
      <span class="nav-label">Consultar Cronograma</span>
    </button>
    <button 
      class="nav-btn" 
      :class="{ active: abaAtiva === 'minhas_reservas' }" 
      @click="mudarAba('minhas_reservas')"
      title="Minhas Reservas"
    >
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>
      <span class="nav-label">Minhas Reservas</span>
    </button>
    <button 
      class="nav-btn" 
      :class="{ active: abaAtiva === 'calendario' }" 
      @click="mudarAba('calendario')"
      title="Calendário de Ocupação"
    >
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect><line x1="16" y1="2" x2="16" y2="6"></line><line x1="8" y1="2" x2="8" y2="6"></line><line x1="3" y1="10" x2="21" y2="10"></line><path d="M8 14h.01"></path><path d="M12 14h.01"></path><path d="M16 14h.01"></path><path d="M8 18h.01"></path><path d="M12 18h.01"></path><path d="M16 18h.01"></path></svg>
      <span class="nav-label">Calendário Mensal</span>
    </button>

    <div v-if="isAdmin" class="nav-section-label" style="margin-top: 12px;">Administração</div>

    <button 
      v-if="isAdmin"
      class="nav-btn" 
      :class="{ active: abaAtiva === 'relatorio' }" 
      @click="mudarAba('relatorio')"
      title="Relatório de Disponibilidade"
    >
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="20" x2="18" y2="10"></line><line x1="12" y1="20" x2="12" y2="4"></line><line x1="6" y1="20" x2="6" y2="14"></line></svg>
      <span class="nav-label">Relatórios de Salas</span>
    </button>
    <button 
      v-if="isAdmin"
      class="nav-btn" 
      :class="{ active: abaAtiva === 'filaDelphi' }" 
      @click="mudarAba('filaDelphi')"
      title="Fila de Sincronização Delphi"
    >
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"></path><polyline points="9 11 12 14 22 4"></polyline></svg>
      <span class="nav-label">Fila Delphi</span>
    </button>
    
    <div style="flex-grow: 1;"></div>

    <!-- Alternador de Tema Claro/Escuro -->
    <button 
      type="button"
      class="nav-btn theme-nav-btn" 
      @click="alternarTema"
      :title="isDark ? 'Mudar para Tema Claro' : 'Mudar para Tema Escuro'"
    >
      <svg v-if="isDark" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="5"></circle><line x1="12" y1="1" x2="12" y2="3"></line><line x1="12" y1="21" x2="12" y2="23"></line><line x1="4.22" y1="4.22" x2="5.64" y2="5.64"></line><line x1="18.36" y1="18.36" x2="19.78" y2="19.78"></line><line x1="1" y1="12" x2="3" y2="12"></line><line x1="21" y1="12" x2="23" y2="12"></line><line x1="4.22" y1="19.78" x2="5.64" y2="18.36"></line><line x1="18.36" y1="5.64" x2="19.78" y2="4.22"></line></svg>
      <svg v-else width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path></svg>
      <span class="nav-label">{{ isDark ? 'Modo Claro' : 'Modo Escuro' }}</span>
    </button>
    
    <div class="user-profile-section" v-if="user">
      <div class="user-avatar">
        {{ user.email ? user.email.charAt(0).toUpperCase() : 'U' }}
      </div>
      <div class="user-info">
        <span class="user-email">{{ user.email }}</span>
        <span class="user-role">{{ isAdmin ? 'Administrador' : 'Usuário Padrão' }}</span>
      </div>
    </div>
    
    <button 
      class="nav-btn logout-btn" 
      @click="deslogar"
      title="Sair"
    >
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"></path><polyline points="16 17 21 12 16 7"></polyline><line x1="21" y1="12" x2="9" y2="12"></line></svg>
      <span class="nav-label">Sair</span>
    </button>
  </div>
</template>

<script setup>
import { useAuth } from '../composables/useAuth'
import { ref, onMounted } from 'vue'

defineProps({
  abaAtiva: String
})

const emit = defineEmits(['update:abaAtiva'])
const { user, logout, isAdmin } = useAuth()
const isDark = ref(false)

onMounted(() => {
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme === 'dark') {
    isDark.value = true
    document.documentElement.setAttribute('data-theme', 'dark')
  }
})

const alternarTema = () => {
  isDark.value = !isDark.value
  if (isDark.value) {
    document.documentElement.setAttribute('data-theme', 'dark')
    localStorage.setItem('theme', 'dark')
  } else {
    document.documentElement.removeAttribute('data-theme')
    localStorage.setItem('theme', 'light')
  }
}

const mudarAba = (aba) => {
  emit('update:abaAtiva', aba)
}

const deslogar = async () => {
  await logout()
  mudarAba('visualizacao')
}
</script>

<style scoped>
.brand-icon {
  width: 38px;
  height: 38px;
  border-radius: 10px;
  background: linear-gradient(135deg, var(--primary-color), #a855f7);
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  flex-shrink: 0;
  box-shadow: 0 4px 12px rgba(124, 58, 237, 0.35);
}

.brand-text-wrap {
  display: flex;
  flex-direction: column;
  line-height: 1.15;
}

.brand-text {
  font-size: 17px;
  font-weight: 800;
  color: #f8fafc;
}

.brand-subtext {
  font-size: 11px;
  font-weight: 500;
  color: #64748b;
  letter-spacing: 0.02em;
}

.nav-section-label {
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #475569;
  padding: 0 12px;
  margin-bottom: 4px;
}

.theme-nav-btn {
  margin-bottom: 8px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.06);
}

.user-profile-section {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 14px;
  margin: 0 0 8px 0;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.06);
  overflow: hidden;
  transition: all 0.3s ease;
}

.user-avatar {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-hover));
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  font-size: 14px;
  flex-shrink: 0;
}

.user-info {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  white-space: nowrap;
}

.user-email {
  font-size: 12px;
  font-weight: 500;
  color: var(--sidebar-text-hover);
  text-overflow: ellipsis;
  overflow: hidden;
}

.user-role {
  font-size: 10px;
  color: var(--sidebar-text);
  margin-top: 2px;
  background: rgba(255, 255, 255, 0.08);
  padding: 2px 6px;
  border-radius: 4px;
  display: inline-block;
  width: fit-content;
}

.logout-btn {
  color: #f87171;
  margin: 0;
  width: 100%;
}

.logout-btn:hover {
  background: rgba(239, 68, 68, 0.12);
  color: #fca5a5;
}

@media (max-width: 900px) {
  .brand-text-wrap,
  .nav-section-label,
  .user-info {
    display: none;
  }
  .user-profile-section {
    padding: 8px;
    justify-content: center;
  }
}
</style>
