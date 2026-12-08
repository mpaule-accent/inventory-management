<template>
  <div class="app-shell">
    <aside class="sidebar" :class="{ open: isMobileOpen, collapsed: isCollapsed }">
      <div class="sidebar-brand">
        <h1 class="sidebar-brand-name">{{ t('nav.companyName') }}</h1>
        <button
          class="sidebar-collapse-toggle"
          @click="toggleCollapsed"
          :aria-label="isCollapsed ? 'Expand sidebar' : 'Collapse sidebar'"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" :style="{ transform: isCollapsed ? 'rotate(180deg)' : 'none' }"><path d="M15 6l-6 6 6 6"/></svg>
        </button>
      </div>
      <nav class="sidebar-nav">
        <router-link
          v-for="item in navItems"
          :key="item.path"
          :to="item.path"
          class="sidebar-nav-item"
          :class="{ active: $route.path === item.path }"
          :title="t(item.labelKey)"
          @click="isMobileOpen = false"
        >
          <span class="sidebar-nav-icon" v-html="item.icon" />
          <span class="sidebar-nav-label">{{ t(item.labelKey) }}</span>
        </router-link>
      </nav>
      <div class="sidebar-footer">
        <LanguageSwitcher />
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>
    <div class="sidebar-backdrop" v-if="isMobileOpen" @click="isMobileOpen = false"></div>

    <div class="app-main">
      <header class="topbar">
        <button class="sidebar-mobile-toggle" @click="isMobileOpen = !isMobileOpen" aria-label="Toggle navigation">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round"><path d="M4 6h16M4 12h16M4 18h16"/></svg>
        </button>
      </header>
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, computed } from 'vue'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

const navItems = [
  { path: '/', labelKey: 'nav.overview', icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><path d="M3 10.5 12 3l9 7.5"/><path d="M5 9.5V20a1 1 0 0 0 1 1h4v-6h4v6h4a1 1 0 0 0 1-1V9.5"/></svg>` },
  { path: '/inventory', labelKey: 'nav.inventory', icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><path d="M21 8 12 3 3 8v8l9 5 9-5V8Z"/><path d="m3 8 9 5 9-5M12 13v8"/></svg>` },
  { path: '/orders', labelKey: 'nav.orders', icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><rect x="5" y="4" width="14" height="17" rx="2"/><path d="M9 3h6v3H9z"/><path d="M9 10h6M9 14h6M9 18h3"/></svg>` },
  { path: '/backlog', labelKey: 'nav.backlog', icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16l-2 9H6L4 4Z"/><path d="M4 13h4.5a1.5 1.5 0 0 0 1.5 1.5h4a1.5 1.5 0 0 0 1.5-1.5H20"/><path d="M4 13v6a1 1 0 0 0 1 1h14a1 1 0 0 0 1-1v-6"/></svg>` },
  { path: '/demand', labelKey: 'nav.demandForecast', icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><path d="M3 17 9 11l4 4 8-8"/><path d="M15 7h6v6"/></svg>` },
  { path: '/spending', labelKey: 'nav.finance', icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="6" width="18" height="13" rx="2"/><path d="M3 10h18"/><circle cx="16.5" cy="14.5" r="1.25"/></svg>` },
  { path: '/reports', labelKey: 'nav.reports', icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><path d="M4 20V10M10 20V4M16 20v-7M4 20h16"/></svg>` }
]

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])
    const isMobileOpen = ref(false)
    const isCollapsed = ref(localStorage.getItem('sidebar-collapsed') === 'true')

    const toggleCollapsed = () => {
      isCollapsed.value = !isCollapsed.value
      localStorage.setItem('sidebar-collapsed', isCollapsed.value ? 'true' : 'false')
    }

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    onMounted(loadTasks)

    return {
      t,
      navItems,
      isMobileOpen,
      isCollapsed,
      toggleCollapsed,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>

<style>
:root {
  --color-ink: #0f172a;
  --color-body: #334155;
  --color-muted: #64748b;
  --color-subtle: #94a3b8;
  --color-border: #e2e8f0;
  --color-border-strong: #cbd5e1;
  --color-surface: #ffffff;
  --color-surface-muted: #f8fafc;
  --color-surface-sunken: #f1f5f9;

  --color-primary-50:  #eff6ff;
  --color-primary-500: #3b82f6;
  --color-primary-600: #2563eb;
  --color-primary-700: #1d4ed8;

  --color-success-bg: #d1fae5; --color-success-fg: #065f46; --color-success-solid: #059669;
  --color-warning-bg: #fed7aa; --color-warning-fg: #92400e; --color-warning-solid: #ea580c;
  --color-danger-bg:  #fecaca; --color-danger-fg:  #991b1b; --color-danger-solid: #dc2626;
  --color-info-bg:    #dbeafe; --color-info-fg:    #1e40af;

  --space-1: 0.25rem; --space-2: 0.5rem; --space-3: 0.75rem;
  --space-4: 1rem; --space-6: 1.5rem; --space-8: 2rem;

  --radius-sm: 6px; --radius-md: 8px; --radius-lg: 12px;

  --font-xs: 0.75rem; --font-sm: 0.8125rem; --font-base: 0.9375rem;
  --font-lg: 1.125rem; --font-xl: 1.5rem; --font-2xl: 1.875rem; --font-3xl: 2.25rem;

  --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.04);
  --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.06);
  --shadow-lg: 0 12px 24px rgba(15, 23, 42, 0.10);

  --sidebar-width: 248px;
  --sidebar-width-collapsed: 72px;
  --topbar-height: 60px;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: var(--color-surface-muted);
  color: var(--color-body);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.app-shell { display: flex; min-height: 100vh; background: var(--color-surface-muted); }

.sidebar {
  width: var(--sidebar-width);
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  position: sticky;
  top: 0;
  height: 100vh;
  transition: width 0.2s ease;
}

.sidebar.collapsed {
  width: var(--sidebar-width-collapsed);
}

.sidebar-brand {
  min-height: var(--topbar-height);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 var(--space-4);
  border-bottom: 1px solid var(--color-border);
}
.sidebar-brand-name { font-size: var(--font-lg); font-weight: 700; color: var(--color-ink); letter-spacing: -0.025em; overflow: hidden; white-space: nowrap; }
.sidebar.collapsed .sidebar-brand { justify-content: center; padding: 0 var(--space-2); }
.sidebar.collapsed .sidebar-brand-name { display: none; }

.sidebar-collapse-toggle {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  flex-shrink: 0;
  border: none;
  background: transparent;
  color: var(--color-muted);
  border-radius: var(--radius-sm);
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease;
}
.sidebar-collapse-toggle:hover { background: var(--color-surface-sunken); color: var(--color-ink); }
.sidebar-collapse-toggle svg { width: 18px; height: 18px; transition: transform 0.2s ease; }

.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  padding: var(--space-4) var(--space-3);
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.sidebar-nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-muted);
  font-weight: 500;
  font-size: var(--font-base);
  text-decoration: none;
  transition: background 0.15s ease, color 0.15s ease;
}
.sidebar-nav-item:hover { background: var(--color-surface-sunken); color: var(--color-ink); }
.sidebar-nav-item.active { background: var(--color-primary-50); color: var(--color-primary-600); }
.sidebar-nav-icon svg { width: 20px; height: 20px; display: block; }

.sidebar.collapsed .sidebar-nav-item { justify-content: center; }
.sidebar.collapsed .sidebar-nav-label { display: none; }

.sidebar-footer { border-top: 1px solid var(--color-border); padding: var(--space-3); display: flex; flex-direction: column; gap: var(--space-2); }

.sidebar-backdrop { display: none; }

.app-main { flex: 1; min-width: 0; display: flex; flex-direction: column; }

.topbar {
  display: none; /* only shown as a hamburger bar on narrow viewports */
  height: var(--topbar-height);
  align-items: center;
  padding: 0 var(--space-4);
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
  position: sticky;
  top: 0;
  z-index: 20;
}
.sidebar-mobile-toggle { display: inline-flex; align-items: center; justify-content: center; width: 36px; height: 36px; border-radius: var(--radius-md); border: 1px solid var(--color-border); background: var(--color-surface); color: var(--color-ink); cursor: pointer; }
.sidebar-mobile-toggle svg { width: 20px; height: 20px; }

.main-content { flex: 1; width: 100%; max-width: 1600px; margin: 0 auto; padding: var(--space-6) var(--space-8); }

@media (max-width: 1024px) {
  .sidebar {
    position: fixed; inset: 0 auto 0 0; z-index: 110; width: var(--sidebar-width);
    transform: translateX(-100%); transition: transform 0.2s ease;
  }
  /* The off-canvas drawer always stays full-width when open, regardless of the
     desktop icon-only collapsed preference. */
  .sidebar.collapsed { width: var(--sidebar-width); }
  .sidebar.collapsed .sidebar-brand-name,
  .sidebar.collapsed .sidebar-nav-label { display: block; }
  .sidebar.collapsed .sidebar-brand { justify-content: space-between; padding: 0 var(--space-4); }
  .sidebar.collapsed .sidebar-nav-item { justify-content: flex-start; }
  .sidebar.open { transform: translateX(0); box-shadow: var(--shadow-lg); }
  .sidebar-backdrop { display: block; position: fixed; inset: 0; background: rgba(15,23,42,0.4); z-index: 100; }
  .topbar { display: flex; }
  .main-content { padding: var(--space-4); }
}

.page-header {
  margin-bottom: var(--space-6);
}

.page-header h2 {
  font-size: var(--font-2xl);
  font-weight: 700;
  color: var(--color-ink);
  margin-bottom: 0.375rem;
  letter-spacing: -0.025em;
}

.page-header p {
  color: var(--color-muted);
  font-size: var(--font-sm);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
  margin-bottom: var(--space-6);
}

.stat-card {
  background: var(--color-surface);
  padding: var(--space-6);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  transition: all 0.2s ease;
}

.stat-card:hover {
  border-color: var(--color-border-strong);
  box-shadow: var(--shadow-md);
}

.stat-label {
  color: var(--color-muted);
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 0.625rem;
}

.stat-value {
  font-size: var(--font-3xl);
  font-weight: 700;
  color: var(--color-ink);
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: var(--color-warning-solid);
}

.stat-card.success .stat-value {
  color: var(--color-success-solid);
}

.stat-card.danger .stat-value {
  color: var(--color-danger-solid);
}

.stat-card.info .stat-value {
  color: var(--color-primary-600);
}

.card {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  margin-bottom: var(--space-6);
  transition: box-shadow 0.2s ease;
}

.card:hover {
  box-shadow: var(--shadow-md);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--space-4);
  padding-bottom: 0.875rem;
  border-bottom: 1px solid var(--color-border);
}

.card-title {
  font-size: var(--font-lg);
  font-weight: 700;
  color: var(--color-ink);
  letter-spacing: -0.025em;
}

.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: var(--color-surface-muted);
  border-top: 1px solid var(--color-border);
  border-bottom: 1px solid var(--color-border);
}

th {
  text-align: left;
  padding: 0.5rem var(--space-3);
  font-weight: 600;
  color: var(--color-muted);
  font-size: var(--font-xs);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: 0.5rem var(--space-3);
  border-top: 1px solid var(--color-surface-sunken);
  color: var(--color-body);
  font-size: 0.875rem;
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: var(--color-surface-muted);
}

.badge {
  display: inline-block;
  padding: 0.313rem var(--space-3);
  border-radius: var(--radius-sm);
  font-size: var(--font-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success {
  background: var(--color-success-bg);
  color: var(--color-success-fg);
}

.badge.warning {
  background: var(--color-warning-bg);
  color: var(--color-warning-fg);
}

.badge.danger {
  background: var(--color-danger-bg);
  color: var(--color-danger-fg);
}

.badge.info {
  background: var(--color-info-bg);
  color: var(--color-info-fg);
}

.badge.increasing {
  background: var(--color-success-bg);
  color: var(--color-success-fg);
}

.badge.decreasing {
  background: var(--color-danger-bg);
  color: var(--color-danger-fg);
}

.badge.stable {
  background: #e0e7ff;
  color: #3730a3;
}

.badge.high {
  background: var(--color-danger-bg);
  color: var(--color-danger-fg);
}

.badge.medium {
  background: var(--color-warning-bg);
  color: var(--color-warning-fg);
}

.badge.low {
  background: var(--color-info-bg);
  color: var(--color-info-fg);
}

.loading {
  text-align: center;
  padding: 3rem;
  color: var(--color-muted);
  font-size: var(--font-sm);
}

.error {
  background: #fef2f2;
  border: 1px solid var(--color-danger-bg);
  color: var(--color-danger-fg);
  padding: var(--space-4);
  border-radius: var(--radius-md);
  margin: var(--space-4) 0;
  font-size: var(--font-sm);
}
</style>
