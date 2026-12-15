<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite, definePerson } from '#imports'

/**
 * ARCHETYPE: Legal & Professional Services
 * BUSINESS: Faisal & Shakir Law Associates
 * LOCATION: Lahore, Pakistan
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback / Static Source for hydration stability
const b = computed(() => live.value)

// Helper: String Cleaning
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (res.toLowerCase() === 'n/a' || !res) ? '' : res
}

// Helper: Array Safety
function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val : []
}

// Helper: Formatter
const formatPhone = (p: string) => clean(p)
const addressStr = computed(() => clean(b.value?.address))

// SEO & Meta
const siteTitle = computed(() => `${clean(b.value?.title) || 'Faisal & Shakir Law Associates'} | Professional Law Firm in Lahore`)
const siteDesc = computed(() => `Faisal & Shakir Law Associates is a top-rated law firm in Lahore, Pakistan, providing professional, honest, and expert legal counsel for individuals and businesses.`)

useSeoMeta({
  title: siteTitle,
  description: siteDesc,
  ogTitle: siteTitle,
  ogDescription: siteDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: siteTitle,
  twitterDescription: siteDesc
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// OG Images (Mandatory)
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema.org
useSchemaOrg([
  defineWebSite({ name: siteTitle.value }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value?.title || 'Faisal & Shakir Law Associates',
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Lahore',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude || 31.5628051,
      longitude: b.value?.longtitude || b.value?.longitude || 74.3169415
    },
    telephone: b.value?.phone || '',
    image: b.value?.thumbnail || 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200',
    priceRange: '$$'
  })
])

// Mobile Menu State
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Time/Hours Logic
const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Reviews Logic
const reviews = computed(() => {
  const raw = [...safeArr(b.value?.user_reviews || []), ...safeArr(b.value?.user_reviews_extended || [])]
  const unique = Array.from(new Map(raw.map(r => [r.review_id || Math.random(), r])).values())
  return unique.filter(r => clean(r.Description || r.text_original)).slice(0, 6)
})

// Contact Form Logic
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) {
    status.value = 'success'
    return
  }
  
  status.value = 'sending'
  
  const subject = encodeURIComponent(`Legal Enquiry from ${form.value.name}`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${clean(b.value?.emails?.[0]) || 'faisal@example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    status.value = 'success'
  }, 500)
}

// Brand Variables
const brandStyles = {
  '--brand': '#1e3a8a', // Deep Professional Blue
  '--brand-dark': '#172554',
  '--brand-soft': '#eff6ff',
  '--brand-ink': '#1e3a8a'
}

// Visual Assets
const heroImage = 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=1920' // Law Library
const aboutImage = 'https://images.unsplash.com/photo-1521791136064-7986c2920216?auto=format&fit=crop&q=80&w=1200' // Shaking hands / Consultation
const servicesImage = 'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=1200' // Legal documents
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-slate-900 font-sans antialiased">
    
    <!-- Navigation -->
    <header class="fixed top-0 z-50 w-full bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-scale" class="size-6" />
          </div>
          <span class="font-bold text-lg tracking-tight leading-tight hidden sm:block">
            {{ b?.title || 'Faisal & Shakir' }}
          </span>
          <span class="font-bold text-lg tracking-tight leading-tight sm:hidden">F&S Law</span>
        </div>

        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#expertise" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Expertise</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Location</a>
          <UButton :to="`tel:${b?.phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white border-none rounded-full px-6">
            Call Associate
          </UButton>
        </nav>

        <button @click="toggleMenu" class="md:hidden p-2 text-slate-600" aria-label="Toggle Menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl md:hidden">
          <div class="flex flex-col p-6 gap-4">
            <a href="#about" @click="closeMenu" class="text-lg font-semibold py-2">About</a>
            <a href="#expertise" @click="closeMenu" class="text-lg font-semibold py-2">Our Expertise</a>
            <a href="#reviews" @click="closeMenu" class="text-lg font-semibold py-2">Client Reviews</a>
            <a href="#location" @click="closeMenu" class="text-lg font-semibold py-2">Find Us</a>
            <UButton :to="`tel:${b?.phone}`" block size="lg" class="bg-(--brand) text-white mt-4">
              Call {{ b?.phone }}
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main class="pt-18">
      
      <!-- Hero Section -->
      <section class="relative bg-slate-900 min-h-[85vh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            alt="Law firm interior" 
            class="w-full h-full object-cover opacity-40" 
            loading="eager" 
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-b from-slate-900/60 via-slate-900/80 to-slate-900"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 py-20 w-full">
          <div class="max-w-3xl">
            <UBadge variant="subtle" class="mb-6 bg-blue-500/10 text-blue-300 border-blue-500/20 px-3 py-1 text-sm uppercase tracking-widest font-bold">
              Premier Law Associates in Lahore
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold text-white leading-tight mb-6 text-balance">
              Strategic Counsel & <span class="text-blue-400">Expert Legal Advocacy</span> for Every Client.
            </h1>
            <p class="text-lg md:text-xl text-slate-300 mb-10 leading-relaxed text-pretty max-w-2xl">
              Faisal & Shakir Law Associates represents a legacy of trust and legal excellence in Lahore. Led by Advocate Faisal Iqbal Bajwa, our firm is committed to delivering honest, professional, and result-oriented legal solutions.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton size="xl" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white border-none px-8 font-bold rounded-lg shadow-lg shadow-blue-900/20">
                Book Consultation
              </UButton>
              <UButton size="xl" variant="outline" :to="`tel:${b?.phone}`" class="text-white border-white/30 hover:bg-white/10 px-8 font-bold rounded-lg">
                Talk to an Expert
              </UButton>
            </div>

            <div v-if="b?.review_rating" class="mt-12 flex items-center gap-4">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <p class="text-slate-400 text-sm">
                <span class="text-white font-bold">{{ b?.review_rating }}.0 Rating</span> based on {{ b?.review_count }} verified client reviews.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Stats -->
      <section class="py-12 bg-slate-50 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-(--brand-ink)">5.0</div>
              <div class="text-slate-500 text-sm font-medium uppercase tracking-wider">Client Rating</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-(--brand-ink)">30+</div>
              <div class="text-slate-500 text-sm font-medium uppercase tracking-wider">Success Stories</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-(--brand-ink)">Lahore</div>
              <div class="text-slate-500 text-sm font-medium uppercase tracking-wider">The Mall HQ</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-(--brand-ink)">Professional</div>
              <div class="text-slate-500 text-sm font-medium uppercase tracking-wider">Ethics & Honesty</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-2xl relative z-10">
                <img :src="aboutImage" alt="Legal consultation" class="w-full h-full object-cover" loading="lazy" decoding="async" referrerpolicy="no-referrer" />
              </div>
              <div class="absolute -bottom-6 -right-6 w-64 h-64 bg-blue-100 rounded-2xl -z-10"></div>
              <div class="absolute -top-6 -left-6 w-32 h-32 bg-(--brand) rounded-2xl opacity-10 -z-10"></div>
            </div>

            <div class="space-y-8">
              <div>
                <h2 class="text-blue-600 font-bold tracking-widest text-sm uppercase mb-4">Dedicated to Justice</h2>
                <h3 class="text-3xl md:text-4xl font-extrabold text-slate-900 leading-tight">
                  Providing Comprehensive Legal Support for Individuals and Businesses.
                </h3>
              </div>
              
              <div class="space-y-4 text-slate-600 text-lg leading-relaxed">
                <p>
                  Located in the historic Ganga Ram Mansions on The Mall, Lahore, Faisal & Shakir Law Associates has built a reputation for professionalism and unwavering integrity. We understand that legal challenges can be daunting, which is why we prioritize clear communication and strategic planning.
                </p>
                <p>
                  Our practice is anchored by Advocate Faisal Iqbal Bajwa, whose dedication to the law and commitment to his clients' success are frequently highlighted by those we serve. Whether navigating complex litigation or seeking expert legal advice, our team provides the dependable guidance you need.
                </p>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 pt-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-blue-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-blue-600" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Highly Professional</h4>
                    <p class="text-sm text-slate-500">Committed to ethical legal practice and expert representation.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-blue-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-shield-check" class="size-6 text-blue-600" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Honest & Dependable</h4>
                    <p class="text-sm text-slate-500">Transparent guidance and realistic legal assessments.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Expertise / Services -->
      <section id="expertise" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-6">Our Areas of Expertise</h2>
            <p class="text-slate-600 text-lg">
              As a versatile Lawyers Association, we provide specialized legal services across various disciplines, ensuring high-standard representation in every case.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-slate-200 hover:shadow-xl hover:-translate-y-1 transition-all group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors text-blue-600">
                <UIcon name="i-lucide-gavel" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-4">Civil & Criminal Litigation</h3>
              <p class="text-slate-500 leading-relaxed">
                Expert handling of legal disputes and criminal proceedings with a focus on protecting client rights and achieving favorable outcomes.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200 hover:shadow-xl hover:-translate-y-1 transition-all group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors text-blue-600">
                <UIcon name="i-lucide-building-2" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-4">Corporate & Business Law</h3>
              <p class="text-slate-500 leading-relaxed">
                Strategic legal advice for businesses, including contract drafting, compliance, and dispute resolution for corporate entities in Lahore.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200 hover:shadow-xl hover:-translate-y-1 transition-all group">
              <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors text-blue-600">
                <UIcon name="i-lucide-file-text" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-4">Legal Consultancy</h3>
              <p class="text-slate-500 leading-relaxed">
                Dependable legal opinions and consultancy services to help clients navigate the complexities of Pakistani law with clarity.
              </p>
            </div>
          </div>

          <div class="mt-16 rounded-2xl overflow-hidden h-80 relative">
            <img :src="servicesImage" alt="Legal documents and desk" class="w-full h-full object-cover" loading="lazy" decoding="async" referrerpolicy="no-referrer" />
            <div class="absolute inset-0 bg-(--brand)/40 flex items-center justify-center p-8 text-center">
              <div class="max-w-2xl text-white">
                <h4 class="text-2xl font-bold mb-4">"Best client-attorney experience hands down."</h4>
                <p class="font-medium opacity-90">— Saliha Shakir, Client</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Testimonials -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-6">What Our Clients Say</h2>
              <p class="text-slate-600 text-lg">
                Our commitment to excellence is reflected in the feedback from our clients. We are proud to maintain a 5.0 rating for our legal services.
              </p>
            </div>
            <div class="shrink-0 bg-slate-50 p-6 rounded-2xl border border-slate-200 flex items-center gap-6">
              <div class="text-4xl font-black text-slate-900">5.0</div>
              <div>
                <div class="flex text-yellow-500 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-sm font-bold text-slate-500">{{ b?.review_count }} Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in reviews" :key="rev.review_id" class="bg-white border border-slate-200 p-8 rounded-2xl flex flex-col shadow-sm">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="lg" class="bg-slate-100" />
                <div>
                  <div class="font-bold text-slate-900">{{ rev.Name }}</div>
                  <div class="text-xs text-slate-400 font-medium">{{ rev.When || 'Recent Review' }}</div>
                </div>
              </div>
              <div class="flex text-yellow-500 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
              </div>
              <blockquote class="text-slate-600 italic leading-relaxed flex-grow">
                "{{ rev.Description || rev.text_original }}"
              </blockquote>
              <div class="mt-6 pt-6 border-t border-slate-100 flex items-center gap-2 text-xs font-bold text-blue-600 uppercase tracking-tighter">
                <UIcon name="i-lucide-google" /> Verified Review
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-3 gap-12">
            <div class="lg:col-span-1 space-y-10">
              <div>
                <h2 class="text-3xl font-extrabold text-slate-900 mb-6">Visit Our Chambers</h2>
                <p class="text-slate-600">Our firm is conveniently located on The Mall, one of Lahore's most prominent legal and commercial hubs.</p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-white border border-slate-200 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-blue-600" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Address</h4>
                    <p class="text-slate-500 text-sm leading-relaxed">{{ addressStr }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-white border border-slate-200 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5 text-blue-600" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Phone</h4>
                    <p class="text-slate-500 text-sm">{{ b?.phone }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-white border border-slate-200 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5 text-blue-600" />
                  </div>
                  <div class="w-full">
                    <h4 class="font-bold text-slate-900 mb-4">Office Hours</h4>
                    <div class="space-y-2">
                      <div v-for="(hours, day) in b?.open_hours" :key="day" 
                           class="flex justify-between text-sm py-1 border-b border-slate-100 last:border-none"
                           :class="{ 'font-bold text-blue-700': today === day }">
                        <span class="capitalize">{{ day }}</span>
                        <span>{{ safeArr(hours)[0] || 'Closed' }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <UButton :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addressStr)}`" target="_blank" block size="lg" class="bg-(--brand) text-white py-4 font-bold shadow-lg shadow-blue-200">
                Get Driving Directions
              </UButton>
            </div>

            <div class="lg:col-span-2 bg-slate-200 rounded-3xl overflow-hidden border border-slate-300 h-[500px] lg:h-auto shadow-inner relative">
              <iframe
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-700"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_VALID_KEY_OR_USE_IFRAME_DIRECT_SEARCH&q=${encodeURIComponent(addressStr)}&center=${b?.latitude},${b?.longitude}&zoom=16`"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <!-- Fallback if Key is missing in embed URL pattern above -->
              <iframe
                v-else
                class="w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-700"
                :src="`https://maps.google.com/maps?q=${encodeURIComponent(addressStr)}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                allowfullscreen
                loading="lazy"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24">
        <div class="max-w-3xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-extrabold text-slate-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-slate-500">Find answers to common questions about our legal services and firm.</p>
          </div>

          <div class="space-y-4">
            <UAccordion
              :items="[
                { label: 'Where is Faisal & Shakir Law Associates located?', content: `We are located at 12, Ganga Ram Mansions, 53 The Mall, Mozang Chungi, Lahore, 54000, Pakistan. Our office is situated in a major legal hub on The Mall.`, defaultOpen: true },
                { label: 'What are your office hours?', content: `We are open Monday through Saturday from 8:00 AM to 8:00 PM. We are closed on Sundays.` },
                { label: 'How can I book a legal consultation?', content: `You can call us directly at ${b?.phone} or fill out the contact form on our website to request a consultation with Advocate Faisal Iqbal Bajwa.` },
                { label: 'What types of cases do you handle?', content: `We handle a wide range of legal matters, including Civil and Criminal Litigation, Corporate Law, and general Legal Consultancy.` },
                { label: 'Is the firm led by experienced advocates?', content: `Yes, our firm is led by Advocate Faisal Iqbal Bajwa, who is highly regarded for his professionalism, honesty, and legal expertise by his clients.` }
              ]"
              color="neutral"
              variant="soft"
              class="border border-slate-200 rounded-xl overflow-hidden"
              :ui="{ 
                wrapper: 'bg-white', 
                item: { padding: 'px-6 py-4' }, 
                header: 'px-6 py-5 text-slate-900 font-bold hover:bg-slate-50 transition-colors' 
              }"
            />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-slate-900 rounded-[2.5rem] overflow-hidden shadow-2xl relative">
            <div class="absolute inset-0 bg-linear-to-br from-blue-600/20 to-transparent -z-10"></div>
            
            <div class="grid lg:grid-cols-2">
              <div class="p-10 lg:p-16 space-y-10">
                <div>
                  <h2 class="text-3xl lg:text-4xl font-extrabold text-white mb-6">Get Professional Legal Counsel Today</h2>
                  <p class="text-slate-400 text-lg">
                    Whether you have a specific legal concern or need ongoing counsel, our team is ready to assist you. Contact us through your preferred method below.
                  </p>
                </div>

                <div class="space-y-6">
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-xl bg-white/5 border border-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone-call" class="size-6 text-blue-400" />
                    </div>
                    <div>
                      <div class="text-xs font-bold text-slate-500 uppercase">Direct Call</div>
                      <div class="text-xl font-bold text-white">{{ b?.phone }}</div>
                    </div>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-xl bg-white/5 border border-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pinned" class="size-6 text-blue-400" />
                    </div>
                    <div>
                      <div class="text-xs font-bold text-slate-500 uppercase">Our Chambers</div>
                      <div class="text-lg font-bold text-white leading-tight">{{ addressStr }}</div>
                    </div>
                  </div>
                </div>

                <div class="pt-6 border-t border-white/10">
                  <p class="text-sm text-slate-500 italic">"Highly professional, cooperative, and knowledgeable. Truly appreciable dedication to work."</p>
                </div>
              </div>

              <div class="bg-white m-4 lg:m-10 rounded-3xl p-8 lg:p-12 shadow-inner">
                <form @submit.prevent="submitForm" class="space-y-6">
                  <!-- Honeypot -->
                  <input v-model="form.website" type="text" name="website" class="hidden" autocomplete="off" aria-hidden="true" tabindex="-1">
                  
                  <div v-if="status === 'success'" class="bg-green-50 border border-green-200 p-6 rounded-2xl text-center" aria-live="polite">
                    <UIcon name="i-lucide-check-circle-2" class="size-12 text-green-500 mx-auto mb-4" />
                    <h3 class="text-lg font-bold text-green-900 mb-2">Message Prepared</h3>
                    <p class="text-green-800 mb-4">Your email application should have opened. If not, please send your message directly to our office.</p>
                    <UButton block @click="status = 'idle'" color="neutral" variant="outline">Back to Form</UButton>
                  </div>

                  <div v-else class="space-y-4">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                      <div class="space-y-2">
                        <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                        <input id="name" v-model="form.name" required type="text" placeholder="Your Name" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all" maxlength="100">
                      </div>
                      <div class="space-y-2">
                        <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                        <input id="email" v-model="form.email" required type="email" placeholder="email@example.com" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all" maxlength="254">
                      </div>
                    </div>

                    <div class="space-y-2">
                      <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                      <input id="phone" v-model="form.phone" type="tel" placeholder="+92 300 0000000" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all" maxlength="30">
                    </div>

                    <div class="space-y-2">
                      <label for="message" class="text-sm font-bold text-slate-700">Message / Enquiry</label>
                      <textarea id="message" v-model="form.message" required rows="4" placeholder="How can we help you?" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all" maxlength="2000"></textarea>
                    </div>

                    <div class="pt-4">
                      <button type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all disabled:opacity-50">
                        {{ status === 'sending' ? 'Opening Email App...' : 'Send Enquiry' }}
                      </button>
                      <p class="text-[10px] text-slate-400 mt-4 text-center leading-tight">
                        *This form will open your default email application with the message ready to send. No data is stored on this server.
                      </p>
                    </div>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-slate-50 pt-24 pb-12 border-t border-slate-200">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2 space-y-8">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded-md flex items-center justify-center text-white shrink-0">
                <UIcon name="i-lucide-scale" class="size-5" />
              </div>
              <span class="font-bold text-xl tracking-tight leading-tight">Faisal & Shakir Law Associates</span>
            </div>
            <p class="text-slate-500 max-w-sm text-sm leading-relaxed">
              Leading lawyers association in Lahore, committed to legal integrity, honesty, and professional excellence. Serving individuals and businesses with dedicated legal advocacy across Pakistan.
            </p>
            <div class="flex gap-4">
              <a :href="b?.link" target="_blank" class="size-10 rounded-full bg-white border border-slate-200 flex items-center justify-center text-slate-600 hover:text-blue-600 transition-colors shadow-sm">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
            </div>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm font-medium text-slate-500">
              <li><a href="#about" class="hover:text-blue-600 transition-colors">About Firm</a></li>
              <li><a href="#expertise" class="hover:text-blue-600 transition-colors">Legal Expertise</a></li>
              <li><a href="#reviews" class="hover:text-blue-600 transition-colors">Client Testimonials</a></li>
              <li><a href="#location" class="hover:text-blue-600 transition-colors">Location & Directions</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Legal Hub</h4>
            <ul class="space-y-4 text-sm font-medium text-slate-500">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ b?.phone }}
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 mt-0.5" />
                <span class="leading-tight">{{ addressStr }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4" />
                Open Mon-Sat: 8am-8pm
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-6 text-xs text-slate-400 font-bold uppercase tracking-widest">
          <div>&copy; {{ new Date().getFullYear() }} Faisal & Shakir Law Associates. All Rights Reserved.</div>
          <div class="flex gap-8">
            <span class="flex items-center gap-1"><UIcon name="i-lucide-shield" class="size-3" /> Professional Integrity</span>
            <span class="flex items-center gap-1"><UIcon name="i-lucide-globe" class="size-3" /> Lahore, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 flex gap-3 pb-[env(safe-area-inset-bottom,12px)]">
      <UButton block size="xl" :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand) text-white font-bold">
        <UIcon name="i-lucide-phone-call" /> Call Now
      </UButton>
      <UButton block size="xl" variant="outline" :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addressStr)}`" target="_blank" class="flex-1 border-slate-200 text-slate-900 font-bold">
        <UIcon name="i-lucide-map" /> Directions
      </UButton>
    </div>

  </div>
</template>

<style>
/* Custom Layout variables for spacing consistency */
:root {
  --nav-h: 4.5rem;
  --wrap-max: 80rem;
}

.max-w-7xl {
  max-width: var(--wrap-max);
}

.h-18 {
  height: var(--nav-h);
}

.pt-18 {
  padding-top: var(--nav-h);
}

/* Custom shadow refinement for premium feel */
.shadow-2xl {
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.08);
}

/* Fluid typography for heading balance */
.text-balance {
  text-wrap: balance;
}

.text-pretty {
  text-wrap: pretty;
}

/* Performance and Layout Shift Safety */
img {
  content-visibility: auto;
}

/* Accessible focus states */
a:focus-visible, button:focus-visible, input:focus-visible, textarea:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}
</style>
