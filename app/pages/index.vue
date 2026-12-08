<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

useSeoMeta({
  title: `${b.value?.title || 'Faisal & Shakir Law Associates'} | Lawyers in Lahore`,
  description: 'Professional and reliable legal services in Lahore. Trusted law associates dedicated to expert guidance and client success.',
  ogTitle: b.value?.title,
  ogDescription: 'Professional legal services in Lahore. Highly recommended by clients for expertise, honesty, and dedicated representation.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: b.value?.title,
  twitterDescription: 'Trusted legal experts in Lahore.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'Faisal & Shakir Law Associates',
    address: b.value?.address || '12, Ganga Ram mansions, 53 The Mall, Lahore',
    telephone: b.value?.phone,
    geo: { latitude: b.value?.latitude, longitude: b.value?.longtitude }
  })
])

const isMobileMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0f172a; --brand-dark: #1e293b; --brand-soft: #f1f5f9; --brand-ink: #0f172a;">
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="container mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight text-gray-900">{{ b?.title }}</a>
        <div class="hidden md:flex gap-6">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
          <a href="#contact" class="px-4 py-2 text-sm bg-(--brand) text-white rounded-md hover:bg-(--brand-dark)">Contact Us</a>
        </div>
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main>
      <section id="hero" class="container mx-auto px-4 py-20 text-center">
        <h1 class="text-5xl font-extrabold tracking-tighter mb-6 text-gray-950">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Expert legal representation and reliable guidance in the heart of Lahore.</p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" size="lg" class="bg-(--brand)">Consult Us</UButton>
          <UButton href="tel:+923005440499" size="lg" variant="outline">{{ b?.phone }}</UButton>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="container mx-auto px-4">
          <h2 class="text-3xl font-bold mb-8">Professional Legal Services</h2>
          <div class="grid md:grid-cols-2 gap-12 items-center">
            <p class="text-lg leading-relaxed text-gray-700">
              Faisal & Shakir Law Associates is a premier legal practice based in Lahore. We are committed to providing professional, honest, and dedicated legal services. Our team brings deep expertise to handle complex cases, ensuring every client receives clear guidance and dependable representation.
            </p>
            <div class="p-6 bg-white rounded-xl border border-gray-100 shadow-sm">
              <h3 class="font-bold mb-4">Why Clients Choose Us</h3>
              <ul class="space-y-3">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="text-(--brand)" /> Professional and expert team</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="text-(--brand)" /> Honest and transparent guidance</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle" class="text-(--brand)" /> Highly cooperative approach</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 container mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Client Reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="review in (b?.user_reviews || []).slice(0, 6)" :key="review.review_id" class="p-6 border border-gray-100 rounded-lg shadow-sm">
            <div class="flex items-center gap-1 mb-3">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-yellow-400" />
            </div>
            <p class="text-gray-700 italic mb-4 line-clamp-4">"{{ review.Description || review.text_original }}"</p>
            <p class="text-sm font-bold">— {{ review.Name }}</p>
          </div>
        </div>
      </section>

      <section id="location" class="py-20 bg-gray-50">
        <div class="container mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold mb-8">Visit Our Office</h2>
          <p class="text-gray-600 mb-2">{{ b?.complete_address?.street }}</p>
          <p class="text-gray-600 mb-8">{{ b?.complete_address?.city }}, {{ b?.complete_address?.postal_code }}</p>
          <UButton :href="b?.link" target="_blank" variant="outline" icon="i-lucide-map-pin">Get Directions</UButton>
        </div>
      </section>

      <section id="contact" class="py-20 container mx-auto px-4">
        <div class="max-w-2xl mx-auto">
          <h2 class="text-3xl font-bold mb-8 text-center">Contact Us</h2>
          <form @submit.prevent class="space-y-4">
            <div class="grid md:grid-cols-2 gap-4">
              <div class="flex flex-col gap-1">
                <label for="name" class="text-sm font-medium">Name</label>
                <input id="name" required class="p-2 border rounded-md" />
              </div>
              <div class="flex flex-col gap-1">
                <label for="email" class="text-sm font-medium">Email</label>
                <input id="email" type="email" required class="p-2 border rounded-md" />
              </div>
            </div>
            <div class="flex flex-col gap-1">
              <label for="message" class="text-sm font-medium">Message</label>
              <textarea id="message" required class="p-2 border rounded-md h-32" />
            </div>
            <input name="website" tabindex="-1" class="hidden" aria-hidden="true" />
            <UButton type="submit" class="w-full bg-(--brand)">Send Enquiry</UButton>
            <p class="text-xs text-center text-gray-500">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12">
      <div class="container mx-auto px-4 text-center">
        <p class="font-bold text-white mb-2">{{ b?.title }}</p>
        <p class="text-sm mb-4">{{ b?.address }}</p>
        <p class="text-xs">© {{ new Date().getFullYear() }} Faisal & Shakir Law Associates.</p>
      </div>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
