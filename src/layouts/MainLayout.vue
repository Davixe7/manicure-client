<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated class="bg-white text-dark" style="border-bottom: 1px solid #eae4dc;">
      <q-toolbar class="q-px-lg" style="max-width: 1280px; margin: 0 auto;">
        <q-toolbar-title
          class="font-editorial text-h5 text-weight-medium cursor-pointer"
          @click="goHome"
        >
          MariCure
        </q-toolbar-title>

        <div class="gt-sm row q-gutter-md items-center">
          <q-btn flat no-caps label="Diseños" @click="goSection('designs')" />
          <q-btn flat no-caps label="Agendar Cita" @click="openBookingModal()" />
          <q-btn flat no-caps label="Cotización" @click="goSection('quote')" />
          <q-btn flat no-caps label="Admin" to="/admin" />
          <q-btn
            unelevated
            no-caps
            class="btn-gold q-px-md"
            label="Reservar ahora"
            @click="openBookingModal()"
          />
        </div>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { useRoute, useRouter } from 'vue-router'

const router = useRouter()
const route = useRoute()

function goHome() {
  router.push('/')
}

async function goSection(sectionId) {
  if (route.path !== '/') {
    await router.push('/')
  }
  const el = document.getElementById(sectionId)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

async function openBookingModal() {
  if (route.path !== '/') {
    await router.push('/')
  }
  window.dispatchEvent(new CustomEvent('open-booking-modal'))
}
</script>
