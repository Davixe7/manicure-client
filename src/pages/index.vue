<template>
  <q-page class="q-pb-xl">
    <!-- Banner principal + Destacados rotativos a la derecha -->
    <section class="q-pa-md q-pa-md-xl" style="max-width: 1280px; margin: 0 auto;">
      <div class="luxury-card overflow-hidden row items-start q-pa-lg q-pa-md-xl">
        <div class="col-12 col-md-7 q-pr-md-xl">
          <div class="text-overline" style="color: #c5a059; letter-spacing: 2px;">
            ALTA ESTÉTICA EN UÑAS
          </div>
          <h1 class="font-editorial text-h3 text-md-h2 q-mt-xs q-mb-md">
            Precisión, elegancia y cuidado en cada detalle.
          </h1>
          <p class="text-body1 text-grey-8 q-mb-lg">
            Explora nuestros diseños exclusivos, reserva tu bloque horario en segundos o solicita una
            cotización personalizada con tu foto de referencia.
          </p>
          <div class="row q-gutter-sm">
            <q-btn
              unelevated
              no-caps
              size="lg"
              class="btn-gold q-px-lg"
              label="Agendar cita"
              @click="openBookingModal()"
            />
            <q-btn
              outline
              no-caps
              size="lg"
              color="dark"
              label="Ver diseños"
              @click="scrollTo('designs')"
            />
          </div>
        </div>

        <div class="col-12 col-md-5 q-mt-lg q-mt-md-none">
          <template v-if="featuredDesigns.length > 0 && activeFeaturedDesign">
            <div
              class="featured-showcase-box q-pa-md"
              style="border-radius: 14px; border: 1px solid #eae4dc; background: #faf8f5;"
            >
              <div class="row items-center justify-between q-mb-xs">
                <div class="row items-center q-gutter-xs">
                  <span class="text-caption text-weight-medium" style="color: #c5a059;">
                    DISEÑO DESTACADO
                  </span>
                  <q-badge
                    color="amber-2"
                    text-color="dark"
                    :label="`${activeFeaturedIndex + 1} / ${featuredDesigns.length}`"
                  />
                </div>

                <div class="row q-gutter-xs">
                  <q-btn
                    flat
                    round
                    dense
                    size="sm"
                    color="dark"
                    icon="chevron_left"
                    @click="prevFeatured"
                  />
                  <q-btn
                    flat
                    round
                    dense
                    size="sm"
                    color="dark"
                    icon="chevron_right"
                    @click="nextFeatured"
                  />
                </div>
              </div>

              <transition name="featured-fade" mode="out-in">
                <div :key="activeFeaturedDesign.id">
                  <q-img
                    :src="activeFeaturedDesign.image_url"
                    fit="cover"
                    style="height: 220px; width: 100%; border-radius: 12px;"
                    :alt="activeFeaturedDesign.title"
                    class="cursor-pointer"
                    @click="openImageModal(activeFeaturedDesign)"
                  />

                  <div class="row items-end justify-between q-mt-sm q-gutter-sm">
                    <div>
                      <div class="text-caption text-grey-7">{{ activeFeaturedDesign.category }}</div>
                      <div class="font-editorial text-h6 text-dark q-mt-none">
                        {{ activeFeaturedDesign.title }}
                      </div>
                      <div
                        v-if="activeFeaturedDesign.estimated_price"
                        class="text-caption text-weight-medium"
                        style="color: #c5a059;"
                      >
                        Estimado: ${{ activeFeaturedDesign.estimated_price }}
                      </div>
                    </div>

                    <q-btn
                      unelevated
                      no-caps
                      dense
                      class="btn-gold q-px-md"
                      label="Elegir diseño"
                      @click="selectDesignForBooking(activeFeaturedDesign)"
                    />
                  </div>
                </div>
              </transition>

              <div v-if="featuredDesigns.length > 1" class="row justify-center q-gutter-xs q-mt-sm">
                <button
                  v-for="(item, idx) in featuredDesigns"
                  :key="item.id"
                  type="button"
                  class="featured-dot"
                  :class="{ 'is-active': idx === activeFeaturedIndex }"
                  :aria-label="`Ver diseño destacado ${idx + 1}`"
                  @click="activeFeaturedIndex = idx"
                />
              </div>
            </div>
          </template>

          <q-img
            v-else
            :src="heroBannerUrl"
            fit="cover"
            style="height: 240px; width: 100%; border-radius: 12px;"
            alt="Banner Manicure Editorial"
          />
        </div>
      </div>
    </section>

    <!-- Sección de Diseños -->
    <section id="designs" class="q-px-md q-px-md-xl q-py-lg" style="max-width: 1280px; margin: 0 auto;">
      <div class="row items-end justify-between q-mb-md q-gutter-y-sm">
        <div>
          <div class="text-overline" style="color: #c5a059;">GALERÍA</div>
          <h2 class="font-editorial text-h4 q-ma-none">Catálogo de Diseños</h2>
        </div>

        <q-btn-toggle
          v-model="selectedCategory"
          no-caps
          unelevated
          toggle-color="dark"
          color="white"
          text-color="dark"
          :options="categoryOptions"
          @update:model-value="onCategoryChange"
        />
      </div>

      <div v-if="loadingDesigns" class="row q-col-gutter-md">
        <div v-for="n in 3" :key="n" class="col-12 col-sm-6 col-md-4">
          <q-skeleton height="280px" class="rounded-borders" />
        </div>
      </div>

      <div v-else-if="designs.length === 0" class="luxury-card q-pa-lg text-center text-grey-7">
        No hay diseños registrados en esta categoría todavía.
      </div>

      <template v-else>
        <div class="row q-col-gutter-lg">
          <div v-for="design in paginatedDesigns" :key="design.id" class="col-12 col-sm-6 col-md-4">
            <q-card flat class="luxury-card full-height column justify-between overflow-hidden bg-white">
              <div>
                <q-img
                  :src="design.image_url"
                  ratio="1"
                  :alt="design.title"
                  class="cursor-pointer"
                  @click="openImageModal(design)"
                />
                <q-card-section class="bg-white">
                  <div class="text-caption text-grey-7">{{ design.category }}</div>
                  <div class="font-editorial text-h5 text-dark q-mt-xs">{{ design.title }}</div>
                  <div
                    v-if="design.estimated_price"
                    class="text-subtitle2 q-mt-xs"
                    style="color: #c5a059;"
                  >
                    Estimado: ${{ design.estimated_price }}
                  </div>
                </q-card-section>
              </div>
              <q-card-actions class="q-px-md q-pb-md bg-white">
                <q-btn
                  unelevated
                  no-caps
                  class="full-width bg-white text-dark text-weight-medium"
                  style="border: 1px solid #222222;"
                  label="Elegir este diseño"
                  @click="selectDesignForBooking(design)"
                />
              </q-card-actions>
            </q-card>
          </div>
        </div>

        <div v-if="totalPages > 1" class="row justify-center q-mt-xl">
          <q-pagination
            v-model="currentPage"
            :max="totalPages"
            :max-pages="6"
            boundary-numbers
            direction-links
            color="dark"
            active-color="dark"
            active-text-color="white"
          />
        </div>
      </template>
    </section>

    <!-- Sección de Contacto / Cotización -->
    <section id="quote" class="q-px-md q-px-md-xl q-py-lg" style="max-width: 1280px; margin: 0 auto;">
      <div class="luxury-card q-pa-lg q-pa-md-xl">
        <div class="text-overline" style="color: #c5a059;">COTIZACIÓN A MEDIDA</div>
        <h2 class="font-editorial text-h4 q-mt-none q-mb-md">¿Tienes un diseño en mente?</h2>
        <p class="text-body2 text-grey-8 q-mb-lg">
          Envíanos los detalles o sube una imagen de inspiración y te responderemos con una cotización.
        </p>

        <q-form ref="quoteFormRef" @submit.prevent="submitQuote" class="row q-col-gutter-md">
          <div class="col-12 col-md-6">
            <q-input
              v-model="quote.client_name"
              outlined
              label="Nombre *"
              :rules="[(val) => !!(val && val.trim()) || 'Requerido']"
            />
          </div>

          <div class="col-12 col-md-6">
            <q-input
              v-model="quote.client_phone"
              outlined
              label="Teléfono / WhatsApp *"
              :rules="[(val) => !!(val && val.trim()) || 'Requerido']"
            />
          </div>

          <div class="col-12">
            <q-file
              v-model="quote.reference_image"
              outlined
              accept=".jpg,.jpeg,.png,.webp"
              label="Imagen de referencia (opcional, máx. 5MB)"
            >
              <template #prepend>
                <q-icon name="photo_camera" />
              </template>
            </q-file>
          </div>

          <div class="col-12">
            <q-input
              v-model="quote.description"
              type="textarea"
              rows="3"
              outlined
              label="Describe largo, técnica, color o detalles *"
              :rules="[(val) => !!(val && val.trim()) || 'Requerido']"
            />
          </div>

          <div class="col-12">
            <q-btn
              type="submit"
              unelevated
              no-caps
              size="lg"
              class="btn-gold q-px-xl"
              label="Solicitar cotización"
              :loading="submittingQuote"
            />
          </div>
        </q-form>
      </div>
    </section>

    <!-- Modal de Galería Ampliada -->
    <q-dialog v-model="imageModalOpen" backdrop-filter="blur(4px)">
      <q-card v-if="previewDesign" style="width: 640px; max-width: 95vw; border-radius: 16px;">
        <q-card-section class="row items-center justify-between q-pb-sm">
          <div>
            <div class="text-caption text-grey-7">{{ previewDesign.category }}</div>
            <div class="font-editorial text-h5">{{ previewDesign.title }}</div>
          </div>
          <q-btn icon="close" flat round dense v-close-popup />
        </q-card-section>

        <q-card-section class="q-pt-none">
          <q-img
            :src="previewDesign.image_url"
            ratio="1"
            :alt="previewDesign.title"
            style="border-radius: 12px;"
          />
          <div
            v-if="previewDesign.estimated_price"
            class="text-subtitle1 q-mt-md"
            style="color: #c5a059;"
          >
            Estimado: ${{ previewDesign.estimated_price }}
          </div>
        </q-card-section>

        <q-card-actions align="right" class="q-px-md q-pb-md">
          <q-btn flat no-caps color="dark" label="Cerrar" v-close-popup />
          <q-btn
            unelevated
            no-caps
            class="btn-gold q-px-lg"
            label="Elegir este diseño"
            @click="chooseFromPreview"
          />
        </q-card-actions>
      </q-card>
    </q-dialog>

    <!-- Modal de Agendamiento de Citas -->
    <q-dialog v-model="bookingModalOpen" backdrop-filter="blur(4px)">
      <q-card style="width: 720px; max-width: 95vw; border-radius: 16px;">
        <q-card-section class="row items-center justify-between q-pb-sm">
          <div>
            <div class="text-overline" style="color: #c5a059;">RESERVAS</div>
            <h2 class="font-editorial text-h4 q-ma-none">Agendar una Cita</h2>
          </div>
          <q-btn icon="close" flat round dense v-close-popup />
        </q-card-section>

        <q-card-section>
          <q-form @submit.prevent="submitAppointment" class="row q-col-gutter-md">
            <div class="col-12 col-md-6">
              <q-select
                v-model="booking.service_id"
                :options="serviceOptions"
                option-value="id"
                option-label="label"
                emit-value
                map-options
                outlined
                label="Servicio *"
                :rules="[(val) => !!val || 'Selecciona un servicio']"
                @update:model-value="fetchAvailability"
              />
            </div>

            <div class="col-12 col-md-6">
              <q-input
                v-model="booking.appointment_date"
                type="date"
                outlined
                label="Fecha *"
                :min="todayDate"
                :rules="[(val) => !!val || 'Selecciona una fecha']"
                @update:model-value="fetchAvailability"
              />
            </div>

            <div class="col-12">
              <div class="text-subtitle2 q-mb-xs">Horarios disponibles</div>
              <div v-if="loadingSlots" class="text-grey-7">Consultando disponibilidad...</div>
              <div v-else-if="availableSlots.length === 0" class="text-grey-7">
                No hay horarios disponibles para esta combinación.
              </div>
              <div v-else class="row q-gutter-sm">
                <q-btn
                  v-for="slot in availableSlots"
                  :key="slot"
                  no-caps
                  :unelevated="booking.start_time === slot"
                  :outline="booking.start_time !== slot"
                  color="dark"
                  :label="slot"
                  @click="booking.start_time = slot"
                />
              </div>
            </div>

            <div class="col-12 col-md-4">
              <q-input
                v-model="booking.client_name"
                outlined
                label="Tu nombre *"
                :rules="[(val) => !!val || 'Requerido']"
              />
            </div>

            <div class="col-12 col-md-4">
              <q-input
                v-model="booking.client_phone"
                outlined
                label="Teléfono / WhatsApp *"
                :rules="[(val) => !!val || 'Requerido']"
              />
            </div>

            <div class="col-12 col-md-4">
              <q-input
                v-model="booking.client_email"
                type="email"
                outlined
                label="Correo (opcional)"
              />
            </div>

            <div v-if="selectedDesign" class="col-12">
              <q-chip removable color="grey-3" text-color="dark" @remove="clearSelectedDesign">
                Diseño seleccionado: {{ selectedDesign.title }}
              </q-chip>
            </div>

            <div class="col-12">
              <q-input
                v-model="booking.notes"
                type="textarea"
                rows="2"
                outlined
                label="Notas adicionales"
              />
            </div>

            <div class="col-12 row justify-end q-gutter-sm">
              <q-btn flat no-caps color="dark" label="Cancelar" v-close-popup />
              <q-btn
                type="submit"
                unelevated
                no-caps
                size="lg"
                class="btn-gold q-px-xl"
                label="Confirmar cita"
                :loading="submittingBooking"
                :disable="!booking.start_time"
              />
            </div>
          </q-form>
        </q-card-section>
      </q-card>
    </q-dialog>
  </q-page>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useQuasar } from 'quasar'
import api from '../services/api'

const $q = useQuasar()

const heroBannerUrl =
  'https://images.unsplash.com/photo-1604654894610-df63bc536371?auto=format&fit=crop&w=1200&q=80'
const todayDate = new Date().toISOString().split('T')[0]

const pageSize = 6
const currentPage = ref(1)

const quoteFormRef = ref(null)
const services = ref([])
const designs = ref([])
const featuredDesigns = ref([])
const activeFeaturedIndex = ref(0)
let featuredTimer = null

const categories = ref([])
const availableSlots = ref([])
const selectedDesign = ref(null)
const previewDesign = ref(null)

const imageModalOpen = ref(false)
const bookingModalOpen = ref(false)

const selectedCategory = ref('all')

const categoryOptions = computed(() => [
  { label: 'Todos', value: 'all' },
  ...categories.value.map((cat) => ({
    label: cat.name,
    value: cat.name,
  })),
])

const activeFeaturedDesign = computed(() => {
  if (!featuredDesigns.value.length) return null
  return featuredDesigns.value[activeFeaturedIndex.value % featuredDesigns.value.length]
})

const loadingDesigns = ref(false)
const loadingSlots = ref(false)
const submittingBooking = ref(false)
const submittingQuote = ref(false)

const booking = ref({
  service_id: null,
  design_id: null,
  client_name: '',
  client_phone: '',
  client_email: '',
  appointment_date: todayDate,
  start_time: '',
  notes: '',
})

const quote = ref({
  client_name: '',
  client_phone: '',
  description: '',
  reference_image: null,
})

const serviceOptions = computed(() =>
  services.value.map((srv) => ({
    id: srv.id,
    label: `${srv.name} (${srv.duration_minutes} min · $${srv.base_price})`,
  })),
)

const totalPages = computed(() => Math.max(1, Math.ceil(designs.value.length / pageSize)))

const paginatedDesigns = computed(() => {
  const start = (currentPage.value - 1) * pageSize
  return designs.value.slice(start, start + pageSize)
})

function nextFeatured() {
  if (!featuredDesigns.value.length) return
  activeFeaturedIndex.value = (activeFeaturedIndex.value + 1) % featuredDesigns.value.length
}

function prevFeatured() {
  if (!featuredDesigns.value.length) return
  activeFeaturedIndex.value =
    (activeFeaturedIndex.value - 1 + featuredDesigns.value.length) % featuredDesigns.value.length
}

function startFeaturedRotation() {
  stopFeaturedRotation()
  if (featuredDesigns.value.length > 1) {
    featuredTimer = window.setInterval(nextFeatured, 4500)
  }
}

function stopFeaturedRotation() {
  if (featuredTimer) {
    clearInterval(featuredTimer)
    featuredTimer = null
  }
}

watch(
  () => featuredDesigns.value.length,
  (len) => {
    if (activeFeaturedIndex.value >= len) {
      activeFeaturedIndex.value = 0
    }
    startFeaturedRotation()
  },
)

function scrollTo(sectionId) {
  const el = document.getElementById(sectionId)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

function openBookingModal() {
  bookingModalOpen.value = true
}

function openImageModal(design) {
  previewDesign.value = design
  imageModalOpen.value = true
}

function chooseFromPreview() {
  if (!previewDesign.value) return
  const design = previewDesign.value
  imageModalOpen.value = false
  selectDesignForBooking(design)
}

function onCategoryChange() {
  currentPage.value = 1
  fetchDesigns()
}

async function fetchCategories() {
  const { data } = await api.get('/categories', {
    params: { only_active: true },
  })
  categories.value = data.data || []
  if (
    selectedCategory.value !== 'all' &&
    !categories.value.some((c) => c.name === selectedCategory.value)
  ) {
    selectedCategory.value = 'all'
    await fetchDesigns()
  }
}

async function fetchServices() {
  const { data } = await api.get('/services')
  services.value = data.data || []
  if (services.value.length > 0 && !booking.value.service_id) {
    booking.value.service_id = services.value[0].id
    await fetchAvailability()
  }
}

async function fetchFeaturedDesigns() {
  const { data } = await api.get('/designs', {
    params: { featured: true },
  })
  featuredDesigns.value = data.data || []
}

async function fetchDesigns() {
  loadingDesigns.value = true
  try {
    const params = {}
    if (selectedCategory.value !== 'all') {
      params.category = selectedCategory.value
    }
    const { data } = await api.get('/designs', { params })
    designs.value = data.data || []
    if (currentPage.value > totalPages.value) {
      currentPage.value = 1
    }
  } finally {
    loadingDesigns.value = false
  }
}

async function fetchAvailability() {
  booking.value.start_time = ''
  if (!booking.value.service_id || !booking.value.appointment_date) {
    availableSlots.value = []
    return
  }

  loadingSlots.value = true
  try {
    const params = {
      service_id: booking.value.service_id,
      date: booking.value.appointment_date,
    }
    if (booking.value.design_id) {
      params.design_id = booking.value.design_id
    }
    const { data } = await api.get('/appointments/availability', { params })
    availableSlots.value = data.slots || []
  } finally {
    loadingSlots.value = false
  }
}

function selectDesignForBooking(design) {
  selectedDesign.value = design
  booking.value.design_id = design.id
  if (design.service_id) {
    booking.value.service_id = design.service_id
  }
  fetchAvailability()
  bookingModalOpen.value = true
}

function clearSelectedDesign() {
  selectedDesign.value = null
  booking.value.design_id = null
  fetchAvailability()
}

async function submitAppointment() {
  submittingBooking.value = true
  try {
    await api.post('/appointments', booking.value)
    $q.notify({ type: 'positive', message: 'Cita registrada con éxito.' })
    booking.value.start_time = ''
    booking.value.notes = ''
    bookingModalOpen.value = false
    await fetchAvailability()
  } catch (error) {
    const msg = error.response?.data?.message || 'No se pudo registrar la cita.'
    $q.notify({ type: 'negative', message: msg })
  } finally {
    submittingBooking.value = false
  }
}

async function submitQuote() {
  submittingQuote.value = true
  try {
    const formData = new FormData()
    formData.append('client_name', quote.value.client_name.trim())
    formData.append('client_phone', quote.value.client_phone.trim())
    formData.append('description', quote.value.description.trim())
    if (quote.value.reference_image) {
      formData.append('reference_image', quote.value.reference_image)
    }

    await api.post('/quotes', formData)
    $q.notify({ type: 'positive', message: 'Cotización enviada. Te contactaremos pronto.' })
    quote.value = {
      client_name: '',
      client_phone: '',
      description: '',
      reference_image: null,
    }
    await nextTick()
    quoteFormRef.value?.resetValidation()
  } catch (error) {
    const msg = error.response?.data?.message || 'Error al enviar la cotización.'
    $q.notify({ type: 'negative', message: msg })
  } finally {
    submittingQuote.value = false
  }
}

onMounted(async () => {
  window.addEventListener('open-booking-modal', openBookingModal)
  try {
    await Promise.all([
      fetchCategories(),
      fetchServices(),
      fetchFeaturedDesigns(),
      fetchDesigns(),
    ])
  } catch (error) {
    const msg =
      error.response?.data?.message ||
      'No se pudo conectar con la API de Laravel. Verifica que esté corriendo en el puerto 8000.'
    $q.notify({ type: 'negative', message: msg })
  }
})

onBeforeUnmount(() => {
  stopFeaturedRotation()
  window.removeEventListener('open-booking-modal', openBookingModal)
})
</script>

<style scoped>
.featured-fade-enter-active,
.featured-fade-leave-active {
  transition: opacity 0.35s ease, transform 0.35s ease;
}

.featured-fade-enter-from {
  opacity: 0;
  transform: translateX(12px);
}

.featured-fade-leave-to {
  opacity: 0;
  transform: translateX(-12px);
}

.featured-dot {
  width: 8px;
  height: 8px;
  border-radius: 999px;
  border: none;
  background: #d8d0c5;
  cursor: pointer;
  padding: 0;
  transition: all 0.25s ease;
}

.featured-dot.is-active {
  width: 22px;
  background: #c5a059;
}
</style>
