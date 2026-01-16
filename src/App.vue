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
const size = ref(5)
const hasNextPage = ref(true)

// Formulario
const showModal = ref(false)
const nuevoProducto = ref({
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
    productos.value = response.data
    // Simple check for next page: if we got exactly 'size' items, there might be more
    hasNextPage.value = response.data.length === size.value
  } catch (err) {
    error.value = "Error al cargar productos. ¿Está el backend encendido?"
    console.error(err)
  } finally {
    loading.value = false
  }
}

const crearProducto = async () => {
  try {
    await axios.post(API_URL, nuevoProducto.value)
    nuevoProducto.value = { nombre: '', precio: 0 }
    showModal.value = false
    page.value = 0 // Reset to first page
    fetchProductos()
  } catch (err) {
    alert("Error al crear producto: " + (err.response?.data || err.message))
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

const changePage = (delta) => {
  const newPage = page.value + delta
  if (newPage >= 0) {
    page.value = newPage
    fetchProductos()
  }
}

onMounted(fetchProductos)
</script>

<template>
  <div class="container">
    <header class="header">
      <div>
        <h1 class="title-vibrant">Gestión de Productos</h1>
        <p class="subtitle text-muted">Explora y gestiona tu inventario con Quarkus + Vue</p>
      </div>
      <button @click="showModal = true" class="btn-add">
        <Plus :size="20" />
        Nuevo Producto
      </button>
    </header>

    <main>
      <div v-if="error" class="error-msg glass">
        {{ error }}
        <button @click="fetchProductos" class="btn-refresh">
          <RefreshCw :size="16" /> Reintentar
        </button>
      </div>

      <div v-if="loading" class="loader">
        <RefreshCw :size="48" class="spin" />
        <p>Cargando productos...</p>
      </div>

      <div v-else class="products-grid">
        <div v-for="p in productos" :key="p.idproducto" class="product-card glass">
          <div class="card-header">
            <Package class="icon-primary" :size="24" />
            <button @click="eliminarProducto(p.idproducto)" class="btn-delete">
              <Trash2 :size="18" />
            </button>
          </div>
          <h3 class="product-name">{{ p.nombre }}</h3>
          <div class="product-price">
            <DollarSign :size="16" />
            <span>{{ p.precio.toFixed(2) }}</span>
          </div>
        </div>
      </div>

      <!-- Pagination Controls -->
      <div class="pagination-footer" v-if="!loading && productos.length > 0">
        <button 
          @click="changePage(-1)" 
          :disabled="page === 0"
          class="btn-pagination"
        >
          <ChevronLeft :size="20" />
        </button>
        <span class="page-indicator">Página {{ page + 1 }}</span>
        <button 
          @click="changePage(1)" 
          :disabled="!hasNextPage"
          class="btn-pagination"
        >
          <ChevronRight :size="20" />
        </button>
      </div>
    </main>

    <!-- Modal Form -->
    <div v-if="showModal" class="modal-overlay" @click.self="showModal = false">
      <div class="modal-content glass">
        <h2>Crear Nuevo Producto</h2>
        <form @submit.prevent="crearProducto">
          <div class="form-group">
            <label>Nombre</label>
            <input 
              v-model="nuevoProducto.nombre" 
              class="input-field" 
              required 
              placeholder="Ej: Monitor Gamer"
            />
          </div>
          <div class="form-group">
            <label>Precio</label>
            <input 
              v-model.number="nuevoProducto.precio" 
              type="number" 
              step="0.01" 
              class="input-field" 
              required
            />
          </div>
          <div class="modal-actions">
            <button type="button" @click="showModal = false" class="btn-cancel">Cancelar</button>
            <button type="submit" class="btn-submit">Guardar Producto</button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<style scoped>
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 3rem;
}

.subtitle {
  margin-top: -0.5rem;
}

.btn-add {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.8rem 1.5rem;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
}

.product-card {
  padding: 1.5rem;
  transition: transform 0.3s ease, border-color 0.3s ease;
}

.product-card:hover {
  transform: translateY(-5px);
  border-color: var(--primary);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.icon-primary {
  color: var(--primary);
}

.product-name {
  margin: 0 0 1rem 0;
  font-size: 1.25rem;
}

.product-price {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--primary);
}

.btn-delete {
  background: transparent;
  color: var(--text-muted);
  padding: 0.4rem;
  border-radius: 0.4rem;
}

.btn-delete:hover {
  background: rgba(239, 68, 68, 0.1);
  color: #ef4444;
}

.pagination-footer {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 2rem;
  margin-top: 3rem;
}

.page-indicator {
  font-weight: 600;
}

.btn-pagination {
  background: var(--card-bg);
  border: 1px solid var(--border-color);
  padding: 0.5rem;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  width: 100%;
  max-width: 450px;
  padding: 2.5rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: var(--text-muted);
}

.modal-actions {
  display: flex;
  gap: 1rem;
  margin-top: 2rem;
}

.btn-cancel {
  flex: 1;
  background: rgba(255,255,255,0.05);
}

.btn-submit {
  flex: 2;
}

.loader {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 5rem;
  color: var(--text-muted);
}

.spin {
  animation: rotate 2s linear infinite;
  margin-bottom: 1rem;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.error-msg {
  padding: 2rem;
  text-align: center;
  color: #ef4444;
  margin-bottom: 2rem;
}

.btn-refresh {
  margin-top: 1rem;
  background: transparent;
  border: 1px solid #ef4444;
  color: #ef4444;
}
</style>
