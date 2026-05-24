<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const activeTab = ref('divisi')

const divisions = ref([
  { id: 1, name: 'IT Development', count: 12 },
  { id: 2, name: 'Human Resources', count: 5 },
  { id: 3, name: 'Marketing', count: 8 },
])

const employees = ref([
  { id: 1, name: 'Budi Santoso', role: 'Frontend Developer', div: 'IT Development' },
  { id: 2, name: 'Siti Aminah', role: 'HR Manager', div: 'Human Resources' },
  { id: 3, name: 'Andi Wijaya', role: 'Digital Marketer', div: 'Marketing' },
])

const handleLogout = () => {
  router.push('/login')
}
</script>

<template>
  <div class="dashboard-wrapper">
    <nav class="sidebar">
      <div class="sidebar-header">
        <div class="logo-small"></div>
        <h2>PortalApp</h2>
      </div>
      <div class="nav-links">
        <button 
          :class="['nav-item', { active: activeTab === 'divisi' }]"
          @click="activeTab = 'divisi'"
        >
          <span class="icon">🏢</span> Divisi
        </button>
        <button 
          :class="['nav-item', { active: activeTab === 'karyawan' }]"
          @click="activeTab = 'karyawan'"
        >
          <span class="icon">👥</span> Karyawan
        </button>
      </div>
      <div class="sidebar-footer">
        <button class="btn-logout" @click="handleLogout">
          <span class="icon">🚪</span> Keluar
        </button>
      </div>
    </nav>

    <main class="main-content">
      <header class="topbar">
        <h1>{{ activeTab === 'divisi' ? 'Daftar Divisi' : 'Daftar Karyawan' }}</h1>
        <div class="user-profile">
          <div class="avatar">A</div>
          <span>Admin</span>
        </div>
      </header>

      <div class="content-area">
        <!-- Divisi View -->
        <div v-if="activeTab === 'divisi'" class="grid-cards">
          <div v-for="div in divisions" :key="div.id" class="card fade-in">
            <div class="card-icon">🏢</div>
            <div class="card-info">
              <h3>{{ div.name }}</h3>
              <p>{{ div.count }} Karyawan</p>
            </div>
          </div>
        </div>

        <!-- Karyawan View -->
        <div v-if="activeTab === 'karyawan'" class="list-container fade-in">
          <div v-for="emp in employees" :key="emp.id" class="list-item">
            <div class="emp-avatar">{{ emp.name.charAt(0) }}</div>
            <div class="emp-details">
              <h4>{{ emp.name }}</h4>
              <p>{{ emp.role }}</p>
            </div>
            <div class="emp-badge">{{ emp.div }}</div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
.dashboard-wrapper {
  display: flex;
  min-height: 100vh;
  background: #0f1016;
  color: #fff;
}

.sidebar {
  width: 260px;
  background: #1a1c2c;
  border-right: 1px solid rgba(255, 255, 255, 0.05);
  display: flex;
  flex-direction: column;
}

.sidebar-header {
  padding: 2rem;
  display: flex;
  align-items: center;
  gap: 1rem;
}

.logo-small {
  width: 32px;
  height: 32px;
  background: linear-gradient(135deg, #ff4d6d, #c9184a);
  border-radius: 8px;
}

.nav-links {
  flex: 1;
  padding: 0 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.nav-item {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: transparent;
  border: none;
  color: #a0aec0;
  font-size: 1rem;
  font-weight: 500;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: left;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.05);
  color: #fff;
}

.nav-item.active {
  background: linear-gradient(135deg, rgba(255, 77, 109, 0.2), rgba(201, 24, 74, 0.2));
  color: #ff4d6d;
  border: 1px solid rgba(255, 77, 109, 0.2);
}

.sidebar-footer {
  padding: 2rem;
}

.btn-logout {
  width: 100%;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: #e2e8f0;
  border-radius: 12px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  transition: all 0.3s ease;
}

.btn-logout:hover {
  background: rgba(255, 77, 109, 0.1);
  color: #ff4d6d;
  border-color: rgba(255, 77, 109, 0.3);
}

.main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.topbar {
  height: 80px;
  padding: 0 3rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.topbar h1 {
  font-size: 1.5rem;
  font-weight: 600;
}

.user-profile {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: linear-gradient(135deg, #4ade80, #16a34a);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

.content-area {
  padding: 3rem;
  flex: 1;
  overflow-y: auto;
}

.grid-cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 2rem;
}

.card {
  background: #1a1c2c;
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 16px;
  padding: 2rem;
  display: flex;
  align-items: center;
  gap: 1.5rem;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  cursor: pointer;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0,0,0,0.3);
  border-color: rgba(255, 77, 109, 0.3);
}

.card-icon {
  width: 60px;
  height: 60px;
  background: rgba(255, 77, 109, 0.1);
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
}

.card-info h3 {
  margin: 0 0 0.5rem 0;
  font-size: 1.25rem;
}

.card-info p {
  margin: 0;
  color: #a0aec0;
  font-size: 0.875rem;
}

.list-container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.list-item {
  background: #1a1c2c;
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 16px;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1.5rem;
  transition: all 0.3s ease;
}

.list-item:hover {
  background: rgba(255, 255, 255, 0.02);
  border-color: rgba(255, 255, 255, 0.1);
}

.emp-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: linear-gradient(135deg, #60a5fa, #2563eb);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 1.25rem;
}

.emp-details {
  flex: 1;
}

.emp-details h4 {
  margin: 0 0 0.25rem 0;
  font-size: 1.125rem;
}

.emp-details p {
  margin: 0;
  color: #a0aec0;
  font-size: 0.875rem;
}

.emp-badge {
  padding: 0.5rem 1rem;
  background: rgba(255, 77, 109, 0.1);
  color: #ff4d6d;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 500;
}

.fade-in {
  animation: fadeIn 0.4s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
