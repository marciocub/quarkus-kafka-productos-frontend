<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import { 
  Plus, 
  Trash2, 
  ChevronLeft, 
  ChevronRight, 
  RefreshCw,
  Package,
  DollarSign
} from 'lucide-vue-next'

const API_URL = 'http://localhost:8080/api/productos'

const productos = ref([])
const loading = ref(false)
const error = ref(null)

// Paginación
const page = ref(0)
const size = ref(8)
const totalPages = ref(0)
const totalElements = ref(0)

// Formulario
const showModal = ref(false)
const modalMode = ref('create') // 'create' | 'edit'
const formProducto = ref({
  nombre: '',
  precio: 0
})

const fetchProductos = async () => {
  loading.value = true
  error.value = null
  try {
    const response = await axios.get(`${API_URL}/paginado`, {
      params: {
        page: page.value,
        size: size.value
      }
    })
    // response.data now contains { content, totalPages, totalElements, etc }
    productos.value = response.data.content
    totalPages.value = response.data.totalPages
    totalElements.value = response.data.totalElements
  } catch (err) {
    error.value = "Error al cargar productos. ¿está el backend encendido?"
    console.error(err)
  } finally {
    loading.value = false
  }
}

const openCreateModal = () => {
  modalMode.value = 'create'
  formProducto.value = { nombre: '', precio: 0 }
  showModal.value = true
}

const openEditModal = (producto) => {
  modalMode.value = 'edit'
  formProducto.value = { ...producto }
  showModal.value = true
}

const handleSubmit = async () => {
  try {
    if (modalMode.value === 'create') {
      await axios.post(API_URL, formProducto.value)
    } else {
      const { idproducto, ...data } = formProducto.value
      await axios.put(`${API_URL}/${idproducto}`, data)
    }
    showModal.value = false
    fetchProductos()
  } catch (err) {
    alert("Error: " + (err.response?.data || err.message))
  }
}

const eliminarProducto = async (id) => {
  if (!confirm('¿Seguro que deseas eliminar este producto?')) return
  try {
    await axios.delete(`${API_URL}/${id}`)
    fetchProductos()
  } catch (err) {
    alert("Error al eliminar")
  }
}

const goToPage = (p) => {
  if (p >= 0 && p < totalPages.value) {
    page.value = p
    fetchProductos()
  }
}

onMounted(fetchProductos)
</script>

<template>
  <div class="container fade-in">
    <header class="header">
      <div>
        <h1 class="title-vibrant">Inventario Pro</h1>
        <p class="subtitle text-muted">Gestión avanzada de productos con Quarkus & Kafka</p>
      </div>
      <button @click="openCreateModal" class="btn-primary">
        <Plus :size="20" />
        Nuevo Producto
      </button>
    </header>

    <main class="content-wrapper glass">
      <div v-if="error" class="alert-error">
        <span>{{ error }}</span>
        <button @click="fetchProductos" class="btn-icon"><RefreshCw :size="16" /></button>
      </div>

      <!-- Data Grid -->
      <div class="grid-container">
        <div class="grid-header">
          <div class="col">ID</div>
          <div class="col">Nombre</div>
          <div class="col">Precio</div>
          <div class="col actions">Acciones</div>
        </div>

        <div v-if="loading" class="grid-loader">
          <RefreshCw :size="32" class="spin" />
          <span>Sincronizando...</span>
        </div>

        <template v-else>
          <div v-for="p in productos" :key="p.idproducto" class="grid-row">
            <div class="col text-muted">#{{ p.idproducto }}</div>
            <div class="col font-bold">{{ p.nombre }}</div>
            <div class="col text-primary font-mono">${{ p.precio.toFixed(2) }}</div>
            <div class="col actions">
              <button @click="openEditModal(p)" class="btn-icon hover-edit" title="Editar">
                <RefreshCw :size="18" />
              </button>
              <button @click="eliminarProducto(p.idproducto)" class="btn-icon hover-delete" title="Eliminar">
                <Trash2 :size="18" />
              </button>
            </div>
          </div>
          <div v-if="productos.length === 0" class="empty-state">
            No hay productos disponibles.
          </div>
        </template>
      </div>

      <!-- Advanced Pagination -->
      <footer class="pagination-bar">
        <div class="pagination-info">
          Mostrando {{ productos.length }} de {{ totalElements }} registros
        </div>
        
        <div class="pagination-controls">
          <button @click="goToPage(0)" :disabled="page === 0" class="btn-page">
            <ChevronLeft :size="16" /><ChevronLeft :size="16" style="margin-left: -10px" />
          </button>
          
          <button @click="goToPage(page - 1)" :disabled="page === 0" class="btn-page">
            <ChevronLeft :size="16" />
          </button>

          <!-- Numeric Pages -->
          <div class="page-numbers">
            <button 
              v-for="p in totalPages" 
              :key="p" 
              @click="goToPage(p - 1)"
              :class="['btn-page', { active: page === p - 1 }]"
              v-show="Math.abs(p - 1 - page) < 3"
            >
              {{ p }}
            </button>
          </div>

          <button @click="goToPage(page + 1)" :disabled="page >= totalPages - 1" class="btn-page">
            <ChevronRight :size="16" />
          </button>

          <button @click="goToPage(totalPages - 1)" :disabled="page >= totalPages - 1" class="btn-page">
            <ChevronRight :size="16" /><ChevronRight :size="16" style="margin-left: -10px" />
          </button>
        </div>
      </footer>
    </main>

    <!-- Modal Form -->
    <div v-if="showModal" class="modal-overlay" @click.self="showModal = false">
      <div class="modal-card glass scale-in">
        <div class="modal-header">
          <h2>{{ modalMode === 'create' ? 'Crear Producto' : 'Editar Producto' }}</h2>
          <button @click="showModal = false" class="btn-close">&times;</button>
        </div>
        
        <form @submit.prevent="handleSubmit">
          <div class="form-body">
            <div class="form-group">
              <label>Nombre del Producto</label>
              <input 
                v-model="formProducto.nombre" 
                class="input-dark" 
                required 
                placeholder="Ej: Teclado Mecánico"
              />
            </div>
            <div class="form-group">
              <label>Precio (USD)</label>
              <div class="input-with-icon">
                <DollarSign :size="16" class="icon" />
                <input 
                  v-model.number="formProducto.precio" 
                  type="number" 
                  step="0.01" 
                  class="input-dark pl-icon" 
                  required
                />
              </div>
            </div>
          </div>
          
          <div class="modal-footer">
            <button type="button" @click="showModal = false" class="btn-outline">Cancelar</button>
            <button type="submit" class="btn-primary">
              {{ modalMode === 'create' ? 'Guardar' : 'Actualizar' }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 2rem;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.subtitle {
  margin-top: 0.2rem;
  font-size: 0.95rem;
}

.grid-container {
  overflow: hidden;
}

.grid-header {
  display: grid;
  grid-template-columns: 80px 1fr 120px 120px;
  padding: 1rem 1.5rem;
  background: rgba(255, 255, 255, 0.03);
  border-bottom: 1px solid var(--border-color);
  font-weight: 600;
  text-transform: uppercase;
  font-size: 0.8rem;
  letter-spacing: 0.05em;
  color: var(--text-muted);
}

.grid-row {
  display: grid;
  grid-template-columns: 80px 1fr 120px 120px;
  padding: 1.2rem 1.5rem;
  align-items: center;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  transition: background 0.2s ease;
}

.grid-row:hover {
  background: rgba(255, 255, 255, 0.02);
}

.col.actions {
  display: flex;
  gap: 0.5rem;
  justify-content: flex-end;
}

/* Icons & Buttons */
.btn-primary {
  background: var(--primary);
  color: white;
  padding: 0.7rem 1.2rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 600;
}

.btn-icon {
  background: transparent;
  color: var(--text-muted);
  padding: 0.5rem;
  border-radius: 0.5rem;
  transition: all 0.2s;
}

.hover-edit:hover {
  background: rgba(59, 130, 246, 0.1);
  color: #3b82f6;
}

.hover-delete:hover {
  background: rgba(239, 68, 68, 0.1);
  color: #ef4444;
}

/* Pagination */
.pagination-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  background: rgba(0, 0, 0, 0.2);
}

.pagination-controls {
  display: flex;
  gap: 0.25rem;
  align-items: center;
}

.btn-page {
  padding: 0.5rem 0.8rem;
  min-width: 40px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid var(--border-color);
  color: var(--text-muted);
}

.btn-page.active {
  background: var(--primary);
  color: white;
  border-color: var(--primary);
}

.btn-page:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

/* Modal */
.modal-card {
  background: #1a1a1a;
  border: 1px solid var(--border-color);
  width: 100%;
  max-width: 450px;
  border-radius: 1rem;
}

.modal-header {
  padding: 1.5rem;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.form-body {
  padding: 1.5rem;
}

.modal-footer {
  padding: 1.2rem 1.5rem;
  border-top: 1px solid var(--border-color);
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
}

.input-dark {
  width: 100%;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid var(--border-color);
  color: white;
  padding: 0.8rem;
  border-radius: 0.6rem;
}

.input-with-icon {
  position: relative;
}

.input-with-icon .icon {
  position: absolute;
  left: 1rem;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-muted);
}

.pl-icon {
  padding-left: 2.5rem;
}

/* Loading & States */
.grid-loader {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  padding: 4rem;
  color: var(--text-muted);
}

.spin {
  animation: spin 2s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.fade-in {
  animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.scale-in {
  animation: scaleIn 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}

@keyframes scaleIn {
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}
</style>
