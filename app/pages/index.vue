<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Types & Data
interface Review {
  review_id: string
  Name: string
  ProfilePicture: string
  Rating: number
  Description: string
  published_at: string
}

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Meta
const title = computed(() => `${b.value?.title || 'Legal Services'} | Lawyers in ${b.value?.complete_address?.city || 'Lahore'}`)
const description = computed(() => b.value?.title ? `Professional legal services at ${b.value.title}. Experienced team offering dedicated legal support in ${b.value?.complete_address?.city || 'Lahore'}.` : 'Professional legal services in Lahore.')

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Utilities
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const phone = computed(() => cleanString(b.value?.phone))

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitContact = () => {
  const { name, email, message } = form.value
  if (!name || !email || !message) return
  
  const mailto = `mailto:${encodeURIComponent('faisalshakirlaw@example.com')}` + 
    `?subject=${encodeURIComponent(`Enquiry from ${name} via website`)}` +
    `&body=${encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone}\n\nMessage:\n${message}`)}`
  
  window.location.href = mailto
  status.value = 'success'
}

// Mobile Menu
const isMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans" style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Navigation -->
    <header class="fixed w-full z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-(--brand)">{{ b?.title || 'Faisal & Shakir' }}</a>
        
        <nav class="hidden md:flex gap-8 items-center">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand) transition-colors">{{ link.name }}</a>
          <a href="#contact" class="px-5 py-2.5 bg-(--brand) text-white rounded-md text-sm font-semibold hover:bg-(--brand-dark) transition">Get Consultation</a>
        </nav>

        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" class="md:hidden bg-white border-t p-4 space-y-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMenuOpen = false" class="block py-2 font-medium">{{ link.name }}</a>
      </div>
    </header>

    <main class="pt-20">
      <!-- Hero -->
      <section class="py-20 md:py-32 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <UBadge color="blue" variant="soft" class="mb-4">Professional Legal Counsel</UBadge>
          <h1 class="text-4xl md:text-6xl font-extrabold text-slate-950 mb-6 text-balance">{{ b?.title || 'Dedicated Legal Excellence' }}</h1>
          <p class="text-lg md:text-xl text-slate-600 mb-10 text-pretty max-w-2xl mx-auto">Providing professional, honest, and cooperative legal services in {{ b?.complete_address?.city || 'Lahore' }}.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <a href="#contact" class="px-8 py-4 bg-(--brand) text-white rounded-md font-bold hover:bg-(--brand-dark) transition shadow-lg">Schedule Consultation</a>
            <a :href="`tel:${phone}`" class="px-8 py-4 bg-white border border-slate-200 rounded-md font-bold hover:bg-slate-50 transition">Call {{ phone }}</a>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 max-w-5xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h2 class="text-3xl font-bold mb-6">Experienced Legal Partners</h2>
          <p class="text-slate-600 mb-6 leading-relaxed">At {{ b?.title }}, we prioritize client success through professional integrity and legal expertise. Our firm is dedicated to handling complex cases with dedication and care, ensuring our clients receive the guidance they deserve.</p>
          <p class="text-slate-600 leading-relaxed">Based in Ganga Ram Mansions, Lahore, we have built a reputation for being dependable, honest, and highly professional. Whether navigating corporate matters or civil disputes, our experts stand by you.</p>
        </div>
        <div class="bg-slate-100 h-80 rounded-2xl flex items-center justify-center border border-slate-200">
          <UIcon name="i-lucide-gavel" class="size-20 text-slate-300" />
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Core Practice Areas</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in ['Legal Consultation', 'Civil Litigation', 'Document Review']" :key="service" class="p-8 bg-white rounded-xl shadow-sm border border-slate-100">
              <UIcon name="i-lucide-check-circle-2" class="size-8 text-(--brand) mb-4" />
              <h3 class="text-xl font-semibold mb-3">{{ service }}</h3>
              <p class="text-slate-500 text-sm">Professional legal assessment and dedicated representation tailored to your specific case needs.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-2">Selected Reviews</h2>
        <p class="text-slate-600 mb-12">Clients consistently rate us 5 stars for professionalism and honest guidance.</p>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="rev in b?.user_reviews?.slice(0, 6)" :key="rev.review_id" class="p-6 bg-white border border-slate-100 rounded-lg shadow-sm">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
              <div>
                <p class="font-semibold text-sm">{{ rev.Name }}</p>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3" />
                </div>
              </div>
            </div>
            <p class="text-slate-600 text-sm line-clamp-4">{{ rev.Description }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 bg-(--brand-soft)">
        <div class="max-w-6xl mx-auto px-4 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Our Office</h2>
            <p class="mb-8 text-slate-700">Get in touch with our team for professional legal support. We operate from 8 AM to 8 PM, Monday to Saturday.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ phone }}</div>
              <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ b?.address }}</div>
            </div>
          </div>
          <form @submit.prevent="submitContact" class="bg-white p-8 rounded-xl shadow-md space-y-4">
            <div>
              <label class="block text-sm font-medium mb-1" for="name">Name</label>
              <input v-model="form.name" id="name" required class="w-full p-3 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1" for="email">Email</label>
              <input v-model="form.email" id="email" type="email" required class="w-full p-3 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1" for="message">Message</label>
              <textarea v-model="form.message" id="message" required rows="4" class="w-full p-3 border rounded-md"></textarea>
            </div>
            <button type="submit" class="w-full py-3 bg-(--brand) text-white font-semibold rounded-md">Send Enquiry via Email</button>
            <p class="text-xs text-slate-400">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 border-t border-slate-100 text-center text-sm text-slate-500">
      <p>&copy; {{ currentYear }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <!-- Mobile CTA -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t flex pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${phone}`" class="flex-1 p-4 text-center font-bold text-(--brand)">Call Now</a>
      <a href="#contact" class="flex-1 p-4 text-center font-bold bg-(--brand) text-white">Consult</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
