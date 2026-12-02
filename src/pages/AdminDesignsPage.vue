<template>
  <q-page class="q-pa-md q-pa-md-xl" style="max-width: 1280px; margin: 0 auto;">
    <div class="row items-center justify-between q-mb-lg q-gutter-y-sm">
      <div>
        <div class="text-overline" style="color: #c5a059;">ADMINISTRACIÓN</div>
        <h1 class="font-editorial text-h4 q-ma-none">Gestión de Diseños</h1>
        <div class="text-caption text-grey-7 q-mt-xs">
          Total en catálogo: {{ designs.length }} diseños · {{ categories.length }} categorías
        </div>
      </div>

      <div class="row q-gutter-sm">
        <q-btn flat no-caps color="dark" icon="arrow_back" label="Volver al catálogo" to="/" />
        <q-btn
          outline
          no-caps
          color="dark"
          icon="category"
          label="Categorías"
          @click="categoriesModalOpen = true"
        />
        <q-btn
          unelevated
          no-caps
          class="btn-gold q-px-md"
          icon="add"
          label="Nuevo diseño"
          @click="openCreateModal"
        />
      </div>
    </div>

    <div class="luxury-card q-pa-md q-mb-lg row q-col-gutter-md items-center">
      <div class="col-12 col-md-6">
        <q-input
          v-model="search"
          outlined
          dense
          clearable
          label="Buscar por título o categoría..."
        >
          <template #prepend>
            <q-icon name="search" />
          </template>
        </q-input>
      </div>
      <div class="col-12 col-md-6">
        <q-select
          v-model="filterCategory"
          :options="categoryFilterOptions"
          emit-value
          map-options
          outlined
          dense
          label="Filtrar por categoría"
        />
      </div>
    </div>

    <div class="luxury-card overflow-hidden bg-white">
      <q-table
        :rows="filteredDesigns"
        :columns="columns"
        row-key="id"
        :loading="loading"
        :pagination="{ rowsPerPage: 15 }"
        flat
      >
        <template #body-cell-image="props">
          <q-td :props="props">
            <q-img
              :src="props.row.image_url"
              ratio="1"
              style="width: 56px; border-radius: 8px;"
              :alt="props.row.title"
            />
          </q-td>
        </template>

        <template #body-cell-estimated_price="props">
          <q-td :props="props">
            {{ props.row.estimated_price != null ? `$${props.row.estimated_price}` : '—' }}
          </q-td>
        </template>

        <template #body-cell-duration_minutes="props">
          <q-td :props="props">
            {{ props.row.duration_minutes }} min
          </q-td>
        </template>

        <template #body-cell-actions="props">
          <q-td :props="props" class="q-gutter-xs">
            <q-btn
              flat
              round
              dense
              color="dark"
              icon="edit"
              @click="openEditModal(props.row)"
            >
              <q-tooltip>Editar categoría, precio o duración</q-tooltip>
            </q-btn>
            <q-btn
              flat
              round
              dense
              color="negative"
              icon="delete"
              @click="confirmDelete(props.row)"
            >
              <q-tooltip>Eliminar diseño</q-tooltip>
            </q-btn>
          </q-td>
        </template>
      </q-table>
    </div>

    <!-- Modal Crear / Editar Diseño -->
    <q-dialog v-model="formModalOpen" backdrop-filter="blur(4px)">
      <q-card style="width: 620px; max-width: 95vw; border-radius: 16px;">
        <q-card-section class="row items-center justify-between">
          <div class="font-editorial text-h5">
            {{ editingId ? 'Editar Diseño' : 'Nuevo Diseño' }}
          </div>
          <q-btn icon="close" flat round dense v-close-popup />
        </q-card-section>

        <q-card-section>
          <q-form @submit.prevent="saveDesign" class="row q-col-gutter-md">
            <!-- Vista previa amplia (mitad superior de la card) -->
            <div v-if="previewImageUrl" class="col-12 flex flex-center column q-pb-xs">
              <q-img
                :src="previewImageUrl"
                ratio="1"
                style="width: 320px; max-width: 100%; max-height: 50vh; border-radius: 14px; border: 1px solid #eae4dc;"
                :alt="form.title || 'Vista previa del diseño'"
              />
              <div class="text-caption text-grey-7 q-mt-xs" style="word-break: break-all;">
                {{ form.image_path }}
              </div>
            </div>

            <div class="col-12">
              <q-input
                v-model="form.title"
                outlined
                label="Título del diseño *"
                :rules="[(val) => !!val || 'Requerido']"
              />
            </div>

            <div class="col-12 col-sm-6">
              <q-select
                v-model="form.category"
                :options="selectableCategoryNames"
                outlined
                label="Categoría *"
                :rules="[(val) => !!val || 'Requerido']"
              />
            </div>

            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.estimated_price"
                type="number"
                step="0.01"
                min="0"
                outlined
                label="Precio estimado ($)"
              />
            </div>

            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.duration_minutes"
                type="number"
                min="15"
                max="600"
                step="15"
                outlined
                label="Duración aproximada (min) *"
                :rules="[(val) => val > 0 || 'Indica la duración en minutos']"
              />
            </div>

            <div class="col-12 col-sm-6">
              <q-input
                v-model="form.image_path"
                outlined
                label="Archivo / Ruta en ImageKit *"
                hint="Ej: designs/072.png"
                :rules="[(val) => !!val || 'Requerido']"
              />
            </div>

            <div class="col-12">
              <q-toggle v-model="form.is_featured" label="Destacar en inicio" />
            </div>

            <div class="col-12 row justify-end q-gutter-sm">
              <q-btn flat no-caps color="dark" label="Cancelar" v-close-popup />
              <q-btn
                type="submit"
                unelevated
                no-caps
                class="btn-gold q-px-lg"
                :label="editingId ? 'Guardar cambios' : 'Crear diseño'"
                :loading="saving"
              />
            </div>
          </q-form>
        </q-card-section>
      </q-card>
    </q-dialog>

    <!-- Modal Crear / Editar / Activar / Desactivar Categorías -->
    <q-dialog v-model="categoriesModalOpen" backdrop-filter="blur(4px)">
      <q-card style="width: 620px; max-width: 95vw; border-radius: 16px;">
        <q-card-section class="row items-center justify-between">
          <div>
            <div class="text-overline" style="color: #c5a059;">CATÁLOGO</div>
            <div class="font-editorial text-h5">Gestionar Categorías</div>
          </div>
          <q-btn icon="close" flat round dense v-close-popup />
        </q-card-section>

        <q-card-section>
          <q-form @submit.prevent="createCategory" class="row q-col-gutter-sm q-mb-md">
            <div class="col-12 col-sm-8">
              <q-input
                v-model="newCategoryName"
                outlined
                dense
                label="Nueva categoría (ej. Polygel, Soft Gel...)"
                :rules="[(val) => !!(val && val.trim()) || 'Escribe un nombre']"
              />
            </div>
            <div class="col-12 col-sm-4">
              <q-btn
                type="submit"
                unelevated
                no-caps
                class="btn-gold full-width"
                style="height: 40px;"
                label="Agregar"
                :loading="savingCategory"
              />
            </div>
          </q-form>

          <q-separator class="q-mb-md" />

          <q-list bordered separator class="rounded-borders">
            <q-item v-for="cat in categories" :key="cat.id">
              <q-item-section>
                <template v-if="editingCategoryId === cat.id">
                  <q-input
                    v-model="editingCategoryName"
                    dense
                    outlined
                    autofocus
                    @keyup.enter="saveCategoryEdit(cat)"
                  />
                </template>
                <template v-else>
                  <q-item-label class="text-weight-medium">{{ cat.name }}</q-item-label>
                  <q-item-label caption>
                    {{ cat.is_active ? 'Activa en filtros' : 'Inactiva (oculta en filtros)' }}
                  </q-item-label>
                </template>
              </q-item-section>

              <q-item-section side>
                <div class="row items-center q-gutter-xs">
                  <q-toggle
                    :model-value="cat.is_active"
                    color="dark"
                    @update:model-value="(val) => toggleCategoryActive(cat, val)"
                  >
                    <q-tooltip>{{ cat.is_active ? 'Desactivar' : 'Activar' }}</q-tooltip>
                  </q-toggle>

                  <template v-if="editingCategoryId === cat.id">
                    <q-btn
                      flat
                      round
                      dense
                      color="positive"
                      icon="check"
                      @click="saveCategoryEdit(cat)"
                    />
                    <q-btn
                      flat
                      round
                      dense
                      color="grey-7"
                      icon="close"
                      @click="cancelCategoryEdit"
                    />
                  </template>
                  <template v-else>
                    <q-btn
                      flat
                      round
                      dense
                      color="dark"
                      icon="edit"
                      @click="startCategoryEdit(cat)"
                    />
                  </template>
                </div>
              </q-item-section>
            </q-item>
          </q-list>
        </q-card-section>
      </q-card>
    </q-dialog>
  </q-page>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import { useQuasar } from 'quasar'
import api from '../services/api'

const $q = useQuasar()
const designs = ref([])
const categories = ref([])
const loading = ref(false)
const saving = ref(false)
const savingCategory = ref(false)
const search = ref('')
const filterCategory = ref('all')

const formModalOpen = ref(false)
const editingId = ref(null)
const editingOriginalCategory = ref('')
const editingOriginalImagePath = ref('')
const editingImageUrl = ref('')

const categoriesModalOpen = ref(false)
const newCategoryName = ref('')
const editingCategoryId = ref(null)
const editingCategoryName = ref('')

const categoryFilterOptions = computed(() => [
  { label: 'Todas las categorías', value: 'all' },
  ...categories.value.map((c) => ({ label: c.name, value: c.name })),
])

const selectableCategoryNames = computed(() => {
  const activeNames = categories.value.filter((c) => c.is_active).map((c) => c.name)
  const current = editingOriginalCategory.value
  return Array.from(new Set([...(current ? [current] : []), ...activeNames]))
})

const previewImageUrl = computed(() => {
  const path = (form.value.image_path || '').trim()
  if (/^https?:\/\//i.test(path)) {
    return path
  }
  if (editingImageUrl.value) {
    if (path === editingOriginalImagePath.value) {
      return editingImageUrl.value
    }
    const baseUrl = editingImageUrl.value.split('?')[0]
    const oldPath = (editingOriginalImagePath.value || '').replace(/^\/+/, '')
    if (oldPath && baseUrl.endsWith(`/${oldPath}`)) {
      const rootPrefix = baseUrl.slice(0, baseUrl.length - oldPath.length)
      return `${rootPrefix}${path.replace(/^\/+/, '')}`
    }
    const lastSlash = baseUrl.lastIndexOf('/')
    if (lastSlash !== -1 && path) {
      return `${baseUrl.slice(0, lastSlash + 1)}${path.replace(/^\/+/, '')}`
    }
    return editingImageUrl.value
  }
  return ''
})

const columns = [
  { name: 'image', label: 'Foto', field: 'image_url', align: 'left' },
  { name: 'title', label: 'Título', field: 'title', align: 'left', sortable: true },
  { name: 'category', label: 'Categoría', field: 'category', align: 'left', sortable: true },
  {
    name: 'estimated_price',
    label: 'Precio',
    field: 'estimated_price',
    align: 'left',
    sortable: true,
  },
  {
    name: 'duration_minutes',
    label: 'Duración',
    field: 'duration_minutes',
    align: 'left',
    sortable: true,
  },
  { name: 'actions', label: 'Acciones', field: 'actions', align: 'right' },
]

const defaultForm = (initialCategory = '') => ({
  title: '',
  category: initialCategory || selectableCategoryNames.value[0] || '',
  estimated_price: null,
  duration_minutes: 120,
  image_path: '',
  is_featured: false,
})

const form = ref(defaultForm())

const filteredDesigns = computed(() => {
  return designs.value.filter((item) => {
    const matchesCategory =
      filterCategory.value === 'all' || item.category === filterCategory.value
    const matchesQuery =
      !search.value ||
      item.title.toLowerCase().includes(search.value.toLowerCase()) ||
      item.category.toLowerCase().includes(search.value.toLowerCase())
    return matchesCategory && matchesQuery
  })
})

async function fetchCategories() {
  const { data } = await api.get('/categories')
  categories.value = data.data || []
}

async function fetchDesigns() {
  loading.value = true
  try {
    const { data } = await api.get('/designs')
    designs.value = data.data || []
  } finally {
    loading.value = false
  }
}

function openCreateModal() {
  editingId.value = null
  editingOriginalCategory.value = ''
  editingOriginalImagePath.value = ''
  editingImageUrl.value = ''
  form.value = defaultForm()
  formModalOpen.value = true
}

function openEditModal(design) {
  editingId.value = design.id
  editingOriginalCategory.value = design.category || ''
  editingOriginalImagePath.value = design.image_path || ''
  editingImageUrl.value = design.image_url || ''
  form.value = {
    title: design.title,
    category: design.category,
    estimated_price: design.estimated_price !== null ? Number(design.estimated_price) : null,
    duration_minutes: Number(design.duration_minutes) || 120,
    image_path: design.image_path,
    is_featured: Boolean(design.is_featured),
  }
  formModalOpen.value = true
}

async function saveDesign() {
  saving.value = true
  try {
    if (editingId.value) {
      await api.put(`/designs/${editingId.value}`, form.value)
      $q.notify({ type: 'positive', message: 'Diseño actualizado.' })
    } else {
      await api.post('/designs', form.value)
      $q.notify({ type: 'positive', message: 'Diseño creado.' })
    }
    formModalOpen.value = false
    await fetchDesigns()
  } catch (error) {
    const msg = error.response?.data?.message || 'No se pudo guardar el diseño.'
    $q.notify({ type: 'negative', message: msg })
  } finally {
    saving.value = false
  }
}

function confirmDelete(design) {
  $q.dialog({
    title: 'Eliminar diseño',
    message: `¿Seguro que deseas eliminar "${design.title}"?`,
    cancel: true,
    persistent: true,
  }).onOk(async () => {
    try {
      await api.delete(`/designs/${design.id}`)
      $q.notify({ type: 'positive', message: 'Diseño eliminado.' })
      await fetchDesigns()
    } catch (error) {
      const msg = error.response?.data?.message || 'No se pudo eliminar el diseño.'
      $q.notify({ type: 'negative', message: msg })
    }
  })
}

async function createCategory() {
  if (!newCategoryName.value || !newCategoryName.value.trim()) return
  savingCategory.value = true
  try {
    await api.post('/categories', {
      name: newCategoryName.value.trim(),
      is_active: true,
    })
    newCategoryName.value = ''
    $q.notify({ type: 'positive', message: 'Categoría creada.' })
    await fetchCategories()
  } catch (error) {
    const msg = error.response?.data?.message || 'No se pudo crear la categoría.'
    $q.notify({ type: 'negative', message: msg })
  } finally {
    savingCategory.value = false
  }
}

function startCategoryEdit(cat) {
  editingCategoryId.value = cat.id
  editingCategoryName.value = cat.name
}

function cancelCategoryEdit() {
  editingCategoryId.value = null
  editingCategoryName.value = ''
}

async function saveCategoryEdit(cat) {
  if (!editingCategoryName.value || !editingCategoryName.value.trim()) return
  try {
    await api.put(`/categories/${cat.id}`, {
      name: editingCategoryName.value.trim(),
    })
    cancelCategoryEdit()
    $q.notify({ type: 'positive', message: 'Categoría actualizada.' })
    await fetchCategories()
  } catch (error) {
    const msg = error.response?.data?.message || 'No se pudo actualizar la categoría.'
    $q.notify({ type: 'negative', message: msg })
  }
}

async function toggleCategoryActive(cat, isActive) {
  try {
    await api.put(`/categories/${cat.id}`, { is_active: isActive })
    $q.notify({
      type: 'positive',
      message: isActive ? 'Categoría activada.' : 'Categoría desactivada.',
    })
    await fetchCategories()
  } catch (error) {
    const msg = error.response?.data?.message || 'No se pudo cambiar el estado.'
    $q.notify({ type: 'negative', message: msg })
  }
}

onMounted(async () => {
  await Promise.all([fetchCategories(), fetchDesigns()])
})
</script>
