<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

definePageMeta({ colorMode: 'light' })

useSeoMeta({
  title: `${b.value?.title || 'Law Firm'} | Law Firm in Lahore`,
  description: `Professional legal services located in Lahore at ${b.value?.complete_address?.street || '13 Fane Road'}. Expert legal counsel tailored to your needs.`,
  ogTitle: `${b.value?.title || 'Law Firm'} | Law Firm in Lahore`,
  ogDescription: `Professional legal services located in Lahore at ${b.value?.complete_address?.street || '13 Fane Road'}. Expert legal counsel tailored to your needs.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Law Firm'} | Law Firm in Lahore`,
  twitterDescription: `Professional legal services located in Lahore at ${b.value?.complete_address?.street || '13 Fane Road'}. Expert legal counsel tailored to your needs.`,
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')

const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (contactForm.value.website) return
  formStatus.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #1e3a8a; --brand-dark: #172554; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <nav class="container mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="font-bold text-xl tracking-tight text-(--brand)">{{ b?.title }}</span>
        
        <div class="hidden md:flex gap-6 items-center">
          <a href="#about" class="text-sm hover:text-(--brand)">About</a>
          <a href="#services" class="text-sm hover:text-(--brand)">Services</a>
          <a href="#contact" class="text-sm hover:text-(--brand)">Contact</a>
          <a :href="`tel:${b?.phone}`" class="bg-(--brand) text-white px-4 py-2 rounded-md text-sm font-medium hover:bg-(--brand-dark)">Call Now</a>
        </div>
        
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-expanded="isMobileMenuOpen" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-200 px-4 py-4 flex flex-col gap-4">
        <a href="#about" @click="isMobileMenuOpen = false">About</a>
        <a href="#services" @click="isMobileMenuOpen = false">Services</a>
        <a href="#contact" @click="isMobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="skip">
      <section class="py-20 bg-(--brand-soft)">
        <div class="container mx-auto px-4 text-center">
          <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 mb-6 text-balance">{{ b?.title }}</h1>
          <p class="text-xl text-slate-600 mb-8 max-w-2xl mx-auto">Providing professional legal counsel and constellation law services in the heart of Lahore.</p>
          <div class="flex gap-4 justify-center">
            <a href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-md font-semibold hover:bg-(--brand-dark)">Send Enquiry</a>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 container mx-auto px-4">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Experienced Legal Counsel</h2>
            <p class="text-slate-600 mb-4">Located at {{ b?.complete_address?.street || 'Fane Road' }}, we provide comprehensive legal services tailored to the unique needs of our clients in {{ b?.complete_address?.city || 'Lahore' }}.</p>
            <p class="text-slate-600">Our commitment is to offer reliable, professional guidance and effective legal solutions with transparency and dedication to justice.</p>
          </div>
          <div class="bg-slate-100 rounded-2xl p-8 aspect-video flex items-center justify-center">
            <UIcon name="i-lucide-scale" class="size-24 text-(--brand)" />
          </div>
        </div>
      </section>

      <section id="services" class="py-20 bg-slate-50">
        <div class="container mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Our Legal Practice</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-6 rounded-xl border border-slate-200">
              <h3 class="font-semibold mb-2">Legal Consultation</h3>
              <p class="text-slate-600 text-sm">Professional advice and strategic planning for your legal concerns.</p>
            </div>
            <div class="bg-white p-6 rounded-xl border border-slate-200">
              <h3 class="font-semibold mb-2">Document Review</h3>
              <p class="text-slate-600 text-sm">Expert review and drafting of critical legal documentation.</p>
            </div>
            <div class="bg-white p-6 rounded-xl border border-slate-200">
              <h3 class="font-semibold mb-2">Legal Representation</h3>
              <p class="text-slate-600 text-sm">Dedicated advocacy and representation for your case.</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 container mx-auto px-4">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="mb-8">Reach out to our team to discuss your legal matters. We are available to assist you during business hours.</p>
            <div class="flex flex-col gap-4">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand)" />
                <span>{{ b?.phone || 'Not available' }}</span>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                <span>{{ b?.address }}</span>
              </div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl border border-slate-200 shadow-sm">
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="contactForm.name" required class="w-full border rounded p-2" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="contactForm.email" type="email" required class="w-full border rounded p-2" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="contactForm.message" required class="w-full border rounded p-2" rows="4"></textarea>
            </div>
            <input v-model="contactForm.website" type="text" tabindex="-1" class="hidden" aria-hidden="true" />
            <button type="submit" :disabled="formStatus === 'sending'" class="w-full bg-(--brand) text-white py-3 rounded-md font-semibold hover:bg-(--brand-dark)">Send Enquiry</button>
            <p v-if="formStatus === 'success'" class="mt-4 text-sm text-(--brand)">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-8 border-t border-slate-200 text-center text-sm text-slate-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. Professional legal counsel.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-2 pb-[env(safe-area-inset-bottom)] flex gap-2">
      <a :href="`tel:${b?.phone}`" class="flex-1 bg-slate-900 text-white text-center py-3 rounded font-bold">Call</a>
      <a href="#contact" class="flex-1 bg-(--brand) text-white text-center py-3 rounded font-bold">Contact</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
