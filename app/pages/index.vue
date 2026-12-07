<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

// Constants and CSS Variables for Branding
const brandVars = {
  '--brand': '#0ea5e9', // Sky blue for dental/clinical trust
  '--brand-dark': '#0284c7',
  '--brand-soft': '#f0f9ff',
  '--brand-ink': '#0369a1'
}

// Data Fetching
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO
useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental clinic in Karachi`,
  description: 'Professional dental and aesthetic services in DHA, Karachi. Experience expert care with Dr. Waleed.',
  ogTitle: b.value?.title,
  ogDescription: 'Expert dental and aesthetic care in Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Helpers
function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

const businessName = computed(() => b.value?.title || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const addressString = computed(() => b.value?.address || 'Karachi, Pakistan')

// Form Logic
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function submitForm() {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  window.location.href = `mailto:${b.value?.phone ? 'info@example.com' : 'contact@example.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}

// UI State
const mobileMenuOpen = ref(false)
const todayIndex = ref<number | null>(null)
onMounted(() => {
  todayIndex.value = new Date().getDay() - 1 // 0=Mon
})
</script>

<template>
  <div :style="brandVars" class="min-h-dvh bg-white text-slate-900 scroll-smooth">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#hero" class="font-bold text-lg text-(--brand-ink)">{{ businessName }}</a>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton href="#contact" class="bg-(--brand) hover:bg-(--brand-dark)">Book Now</UButton>
      </nav>
    </header>

    <main>
      <!-- Hero -->
      <section id="hero" class="py-20 px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold mb-6 text-balance">
          Professional Dental & Aesthetic Care
        </h1>
        <p class="text-lg text-slate-600 mb-8 max-w-2xl mx-auto">
          Providing high-quality dental treatments and aesthetic services in the heart of DHA, Karachi.
        </p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" class="bg-(--brand) px-8 py-3">Book Appointment</UButton>
          <UButton variant="outline" href="#location">Get Directions</UButton>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-(--brand-soft) py-12">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
          <div>
            <div class="text-2xl font-bold text-(--brand-ink)">{{ b?.review_rating || 5.0 }}</div>
            <div class="text-sm text-slate-600">Rating</div>
          </div>
          <div>
            <div class="text-2xl font-bold text-(--brand-ink)">{{ b?.review_count || 50 }}+</div>
            <div class="text-sm text-slate-600">Reviews</div>
          </div>
          <div>
            <div class="text-2xl font-bold text-(--brand-ink)">Dental</div>
            <div class="text-sm text-slate-600">Specialty</div>
          </div>
          <div>
            <div class="text-2xl font-bold text-(--brand-ink)">Karachi</div>
            <div class="text-sm text-slate-600">Location</div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 px-4 max-w-4xl mx-auto">
        <h2 class="text-3xl font-bold mb-10 text-center">Selected Reviews</h2>
        <div class="grid gap-6">
          <div v-for="review in b?.user_reviews?.slice(0, 3)" :key="review.review_id" class="p-6 bg-white border border-slate-100 rounded-xl shadow-sm">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-semibold">{{ review.Name }}</p>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-slate-700 leading-relaxed">{{ review.Description }}</p>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 px-4 max-w-7xl mx-auto">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="mb-8 text-slate-600">We are here to help with your dental health needs. Reach out to schedule your visit.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ addressString }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="p-8 bg-white border rounded-2xl shadow-sm space-y-4">
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-1">
                <label class="text-sm font-medium">Name</label>
                <input v-model="form.name" required class="w-full p-2 border rounded" placeholder="Your Name" />
              </div>
              <div class="space-y-1">
                <label class="text-sm font-medium">Email</label>
                <input v-model="form.email" type="email" required class="w-full p-2 border rounded" placeholder="Email" />
              </div>
            </div>
            <div class="space-y-1">
              <label class="text-sm font-medium">Message</label>
              <textarea v-model="form.message" required class="w-full p-2 border rounded h-24" placeholder="How can we help?" />
            </div>
            <input v-model="form.website" type="text" class="hidden" tabindex="-1" aria-hidden="true" />
            <UButton type="submit" class="w-full justify-center bg-(--brand)">Prepare Email</UButton>
            <p v-if="status === 'success'" class="text-sm text-emerald-600 text-center">Your email app should have opened.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 bg-slate-50 border-t text-center text-sm text-slate-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :href="`tel:${b?.phone}`" class="flex-1 justify-center bg-(--brand)">Call Now</UButton>
      <UButton href="#contact" class="flex-1 justify-center border-(--brand) text-(--brand-ink)">Book</UButton>
    </div>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
