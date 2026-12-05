<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

const title = computed(() => cleanString(b.value?.title) || 'Raza Events')
const category = computed(() => cleanString(b.value?.category) || 'Event Management Company')
const categories = computed(() => safeArray<string>(b.value?.categories))
const phone = computed(() => cleanString(b.value?.phone))
const link = computed(() => cleanString(b.value?.link))
const thumbnail = computed(() => cleanString(b.value?.thumbnail))
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 0)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) ?? 0)
const reviewsPerRating = computed(() => b.value?.reviews_per_rating || {})

const addressObj = computed(() => b.value?.complete_address || {})
const fullAddressStr = computed(() => {
  const parts = [
    addressObj.value?.street,
    addressObj.value?.borough,
    addressObj.value?.city,
    addressObj.value?.postal_code,
    addressObj.value?.country
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : cleanString(b.value?.address)
})

const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const reviews = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list.filter(r => cleanString(r?.text_original || r?.Description || r?.text_translated))
})

const openHours = computed(() => b.value?.open_hours || {})

const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const currentDayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const d = new Date().getDay()
    const map = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = map[d] || ''
  }
})

const mobileMenuOpen = ref(false)
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  if (cleanString(contactForm.value.website)) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }
  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name) {
    formError.value = 'Please enter your name.'
    return
  }
  if (!email || !email.includes('@')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!message) {
    formError.value = 'Please enter your message.'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone)}\n\nMessage:\n${message}`)
  
  // fallback email recipient if none provided in info
  const recipient = 'info@razaevents.example'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const mapEmbedUrl = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=15&output=embed`
  }
  if (fullAddressStr.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddressStr.value)}&z=15&output=embed`
  }
  return ''
})

const mapExternalUrl = computed(() => {
  if (link.value) return link.value
  if (latitude.value !== null && longitude.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${latitude.value},${longitude.value}`
  }
  if (fullAddressStr.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddressStr.value)}`
  }
  return 'https://maps.google.com'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | Event Management & Wedding Planning in Islamabad`,
  description: `Discover professional event management and wedding planning services with ${title.value}. Highly recommended by clients in Islamabad. Get in touch today.`,
  ogTitle: `${title.value} | Event Management`,
  ogDescription: `Professional event planning and wedding services in Islamabad.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: `Professional event planning and wedding services in Islamabad.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-rose-100 selection:text-rose-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold text-lg tracking-tight text-zinc-900 flex items-center gap-2">
          <span class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-black text-sm">RE</span>
          <span class="truncate max-w-[220px] sm:max-w-md">{{ title }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-900 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Consultation
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 focus:outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Hours</a>
        <a href="#contact" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-2 text-sm font-semibold text-zinc-900">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="w-full text-center py-3 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-xs" @click="mobileMenuOpen = false">
            Book Consultation
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-20 md:pb-28 bg-linear-to-b from-(--brand-soft)/30 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>{{ category }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-zinc-900 text-balance">
                Crafting Unforgettable Events & Weddings in Islamabad
              </h1>

              <p class="text-lg text-zinc-600 text-pretty max-w-2xl">
                Dedicated event management and wedding planning company delivering exceptional celebrations tailored to your vision. Trusted by clients for seamless coordination and elegant execution.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-sm inline-flex items-center gap-2">
                  <span>Get in Touch</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="px-6 py-3.5 rounded-xl border border-zinc-300 text-zinc-800 font-semibold text-sm hover:bg-zinc-50 transition-colors inline-flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  <span>Call Now</span>
                </a>
              </div>

              <!-- Rating badge summary -->
              <div v-if="reviewRating > 0 && reviewCount > 0" class="pt-4 flex items-center gap-3 text-sm text-zinc-600 border-t border-zinc-200/60 max-w-md">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(reviewRating) ? 'i-lucide-star' : 'i-lucide-star'" :class="i <= Math.round(reviewRating) ? 'fill-amber-400 text-amber-400' : 'text-zinc-300'" class="size-4" />
                </div>
                <span class="font-bold text-zinc-900">{{ reviewRating.toFixed(1) }}</span>
                <span class="text-zinc-400">•</span>
                <span>Based on {{ reviewCount }} Google reviews</span>
              </div>
            </div>

            <!-- Hero Image / Thumbnail -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl overflow-hidden shadow-xl border border-zinc-200/80 bg-zinc-100 aspect-4/3">
                <img 
                  v-if="thumbnail" 
                  :src="thumbnail" 
                  alt="Raza Events Venue & Setup"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-zinc-400 bg-zinc-50">
                  <UIcon name="i-lucide-calendar-heart" class="size-16 text-(--brand)" />
                  <span class="mt-3 font-semibold text-zinc-700">Raza Events</span>
                </div>

                <!-- Floating badge -->
                <div class="absolute bottom-4 left-4 right-4 bg-white/90 backdrop-blur-md p-4 rounded-2xl border border-zinc-100 shadow-lg flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div class="min-w-0">
                    <p class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Location</p>
                    <p class="text-sm font-semibold text-zinc-900 truncate">{{ addressObj?.borough || 'Islamabad, Pakistan' }}</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights / Quick Facts -->
      <section class="py-12 bg-zinc-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center md:text-left">
            
            <div class="space-y-1">
              <p class="text-zinc-400 text-xs uppercase font-semibold tracking-wider">Rating</p>
              <p class="text-2xl sm:text-3xl font-bold flex items-center justify-center md:justify-start gap-2">
                <span>{{ reviewRating > 0 ? reviewRating.toFixed(1) : '5.0' }}</span>
                <UIcon name="i-lucide-star" class="size-5 text-amber-400 fill-amber-400" />
              </p>
              <p class="text-xs text-zinc-400">{{ reviewCount }} verified client reviews</p>
            </div>

            <div class="space-y-1">
              <p class="text-zinc-400 text-xs uppercase font-semibold tracking-wider">Specialization</p>
              <p class="text-lg sm:text-xl font-bold truncate">Wedding & Events</p>
              <p class="text-xs text-zinc-400">Full-service planning</p>
            </div>

            <div class="space-y-1">
              <p class="text-zinc-400 text-xs uppercase font-semibold tracking-wider">Service Area</p>
              <p class="text-lg sm:text-xl font-bold truncate">{{ addressObj?.city || 'Islamabad' }}</p>
              <p class="text-xs text-zinc-400">{{ addressObj?.borough || 'Taramri Region' }}</p>
            </div>

            <div class="space-y-1">
              <p class="text-zinc-400 text-xs uppercase font-semibold tracking-wider">Direct Contact</p>
              <p class="text-lg sm:text-xl font-bold truncate">
                <a v-if="phone" :href="`tel:${phone}`" class="hover:text-(--brand) transition-colors">{{ phone }}</a>
                <span v-else>Available</span>
              </p>
              <p class="text-xs text-zinc-400">Fast response via phone</p>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span>About Our Company</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Transforming Your Special Moments Into Timeless Memories
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Based in Islamabad, <strong class="font-semibold text-zinc-900">{{ title }}</strong> specializes in professional event management and bespoke wedding planning. We bring together meticulous organization, creative design, and dedicated coordination to ensure every celebration runs effortlessly.
              </p>
              <p class="text-zinc-600 text-base leading-relaxed">
                Whether you are planning an intimate gathering or a grand wedding ceremony, our experienced team works closely with you to bring your exact vision to life.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3 p-4 rounded-2xl bg-zinc-50 border border-zinc-100">
                  <div class="size-8 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Personalized Planning</h3>
                    <p class="text-xs text-zinc-500 mt-1">Tailored packages designed around your unique style and requirements.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-2xl bg-zinc-50 border border-zinc-100">
                  <div class="size-8 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Seamless Coordination</h3>
                    <p class="text-xs text-zinc-500 mt-1">On-the-ground management ensuring stress-free celebrations.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="rounded-3xl bg-zinc-100 border border-zinc-200/80 p-8 sm:p-12 space-y-6 shadow-sm">
                <h3 class="text-xl font-bold text-zinc-900">Categories & Expertise</h3>
                <div class="flex flex-wrap gap-2">
                  <span v-for="cat in categories" :key="cat" class="px-3.5 py-1.5 rounded-full bg-white text-zinc-800 text-sm font-medium border border-zinc-200 shadow-2xs">
                    {{ cat }}
                  </span>
                  <span v-if="!categories.length" class="px-3.5 py-1.5 rounded-full bg-white text-zinc-800 text-sm font-medium border border-zinc-200">
                    {{ category }}
                  </span>
                </div>

                <div class="pt-6 border-t border-zinc-200/80 space-y-4">
                  <div class="flex items-center gap-3 text-sm text-zinc-700">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0" />
                    <span>{{ fullAddressStr || 'Islamabad, Pakistan' }}</span>
                  </div>
                  <div v-if="phone" class="flex items-center gap-3 text-sm text-zinc-700">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                    <a :href="`tel:${phone}`" class="hover:underline font-semibold">{{ phone }}</a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-28 bg-zinc-50 border-t border-b border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Our Professional Services</h2>
            <p class="text-zinc-600 text-base">Comprehensive event management solutions tailored to create flawless experiences.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-4 flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-party-popper" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900">Event Management</h3>
                <p class="text-zinc-600 text-sm mt-2 leading-relaxed">
                  Full-scale event production, conceptualization, vendor coordination, and stage design for corporate gatherings, private parties, and celebrations.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire about event planning</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-4 flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-heart-handshake" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900">Wedding Planning</h3>
                <p class="text-zinc-600 text-sm mt-2 leading-relaxed">
                  Expert wedding planning services covering theme conceptualization, décor, catering coordination, guest management, and day-of execution.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Plan your dream wedding</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-4 flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-building-2" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900">Event Venues & Setup</h3>
                <p class="text-zinc-600 text-sm mt-2 leading-relaxed">
                  Guidance on selecting ideal venues in Islamabad paired with stunning custom floral styling, lighting arrangements, and seating layouts.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Discuss venue requirements</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span>Client Trust</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Why Clients Highly Recommend Raza Events
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Our clients frequently highlight our attentive service, professional coordination, and ability to deliver memorable celebrations without the stress.
              </p>
              <div>
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors">
                  Schedule a Consultation
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">01</div>
                <h3 class="font-bold text-zinc-900 text-lg">Highly Recommended</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">Consistently praised in customer reviews for delivering wonderful experiences on special occasions.</p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">02</div>
                <h3 class="font-bold text-zinc-900 text-lg">Detailed Coordination</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">Meticulous attention to scheduling, décor, and guest comfort from start to finish.</p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">03</div>
                <h3 class="font-bold text-zinc-900 text-lg">Local Expertise</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">Deeply familiar with Islamabad venues, vendors, and regional celebration traditions.</p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-100 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">04</div>
                <h3 class="font-bold text-zinc-900 text-lg">Personalized Touch</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">Every event is custom-designed to match your exact taste and preferences.</p>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA Banner -->
      <section class="py-16 bg-(--brand-soft) border-t border-b border-rose-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900 text-balance">
            Ready to Plan Your Next Event in Islamabad?
          </h2>
          <p class="text-zinc-700 text-base max-w-2xl mx-auto text-pretty">
            Contact Raza Events today to discuss your wedding or upcoming celebration with our planning specialists.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact" class="px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-xs">
              Send an Enquiry
            </a>
            <a v-if="phone" :href="`tel:${phone}`" class="px-6 py-3.5 rounded-xl bg-white border border-zinc-300 text-zinc-800 font-semibold text-sm hover:bg-zinc-50 transition-colors">
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Selected Client Reviews</h2>
            <p class="text-zinc-600 text-base">Read feedback from clients who trusted us with their special celebrations.</p>
          </div>

          <div v-if="reviews.length" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews.slice(0, 6)" :key="review.review_id" class="p-8 rounded-3xl bg-zinc-50 border border-zinc-200/80 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= (review.Rating || 5) ? 'fill-amber-400 text-amber-400' : 'text-zinc-300'" class="size-4" />
                  </div>
                  <span class="text-xs text-zinc-400 font-medium">{{ review.When || 'Recent' }}</span>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ cleanString(review.text_original || review.Description || review.text_translated) }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-zinc-200/60">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center shrink-0 overflow-hidden text-sm">
                  <img v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name || 'Reviewer'" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <span v-else>{{ (review.Name || 'G').charAt(0) }}</span>
                </div>
                <div>
                  <h3 class="font-semibold text-zinc-900 text-sm">{{ review.Name || 'Google User' }}</h3>
                  <p class="text-xs text-zinc-500">Verified Google Review</p>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-zinc-500">
            <p>No reviews available to display at this moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto bg-white rounded-3xl border border-zinc-200/80 p-8 sm:p-12 shadow-sm space-y-8">
            <div class="text-center space-y-2">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span>Working Schedule</span>
              </div>
              <h2 class="text-2xl sm:text-3xl font-bold text-zinc-900">Opening Hours</h2>
              <p class="text-zinc-600 text-sm">We are available during the following hours throughout the week.</p>
            </div>

            <div class="divide-y divide-zinc-100">
              <div v-for="day in daysOfWeek" :key="day" class="py-3.5 flex items-center justify-between text-sm">
                <span class="font-medium" :class="day === currentDayName ? 'text-(--brand) font-bold' : 'text-zinc-700'">
                  {{ day }} <span v-if="day === currentDayName" class="ml-2 text-xs px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand)">Today</span>
                </span>
                <span class="font-semibold text-zinc-900">
                  {{ openHours[day] ? openHours[day].join(', ') : 'Closed' }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="fullAddressStr || latitude !== null" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span>Our Location</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Visit Our Office</h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Conveniently located in Islamabad. Schedule a visit or consultation for your upcoming wedding or event.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-8 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Address</h3>
                    <p class="text-sm text-zinc-600 mt-0.5">{{ fullAddressStr }}</p>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-3">
                  <div class="size-8 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Phone</h3>
                    <p class="text-sm text-zinc-600 mt-0.5">
                      <a :href="`tel:${phone}`" class="hover:underline text-(--brand) font-semibold">{{ phone }}</a>
                    </p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-zinc-900 text-white font-medium text-sm hover:bg-zinc-800 transition-colors shadow-xs">
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-zinc-200/80 shadow-sm aspect-16/10 bg-zinc-100">
                <iframe 
                  v-if="mapEmbedUrl" 
                  :src="mapEmbedUrl" 
                  class="w-full h-full border-0" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-zinc-400">
                  <span>Map location available upon request</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              <span>Common Questions</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Frequently Asked Questions</h2>
            <p class="text-zinc-600 text-base">Everything you need to know about planning your event with us.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-zinc-200/80 p-6 shadow-2xs open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 list-none">
                <span>What services does Raza Events provide?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We provide full-service event management and wedding planning, covering conceptualization, décor, vendor coordination, and on-site execution in Islamabad.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200/80 p-6 shadow-2xs open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 list-none">
                <span>How can I book a consultation?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                You can easily get in touch by calling us directly at <span v-if="phone" class="font-semibold text-zinc-900">{{ phone }}</span> or by filling out the contact enquiry form on this page.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200/80 p-6 shadow-2xs open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 list-none">
                <span>Where is Raza Events located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                Our office is located at {{ fullAddressStr || 'Islamabad, Pakistan' }}.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200/80 p-6 shadow-2xs open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are open throughout the week, primarily from morning until evening (e.g., 10 AM–10 PM most days). Check our opening hours section for specific daily details.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span>Get in Touch</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Let's Plan Your Celebration</h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Have questions or ready to start planning? Reach out to us via phone or use the contact form to open your email app with your message ready.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="phone" class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-400 font-medium uppercase tracking-wider">Phone</p>
                    <a :href="`tel:${phone}`" class="font-semibold text-zinc-900 hover:text-(--brand)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-400 font-medium uppercase tracking-wider">Address</p>
                    <p class="font-semibold text-zinc-900 text-sm">{{ fullAddressStr || 'Islamabad, Pakistan' }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-zinc-50 border border-zinc-200/80 p-8 sm:p-10 rounded-3xl shadow-xs">
                <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                  
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div v-if="formError" class="p-4 rounded-xl bg-rose-50 border border-rose-200 text-rose-800 text-sm" role="alert">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm space-y-1" aria-live="polite">
                    <p class="font-semibold">Your email application should have opened.</p>
                    <p class="text-xs">If it did not open automatically, please contact us directly via phone or email.</p>
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-rose-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="contactForm.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                        placeholder="Enter your name"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-rose-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                        placeholder="name@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone_input" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone_input" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-zinc-900">Your Message <span class="text-rose-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="contactForm.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="Tell us about your event date, type, and requirements..."
                    ></textarea>
                  </div>

                  <div class="space-y-3">
                    <button 
                      type="submit" 
                      class="w-full py-4 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-xs flex items-center justify-center gap-2 min-h-[44px]"
                    >
                      <span>Send Enquiry via Email App</span>
                      <UIcon name="i-lucide-send" class="size-4" />
                    </button>
                    <p class="text-xs text-zinc-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                </form>
              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-start">
          
          <div class="space-y-4">
            <span class="text-white font-bold text-lg tracking-tight">{{ title }}</span>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional event management and wedding planning company dedicated to unforgettable celebrations in Islamabad.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-white font-semibold text-sm">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h3 class="text-white font-semibold text-sm">Contact Information</h3>
            <div class="space-y-2 text-sm">
              <p v-if="phone">Phone: <a :href="`tel:${phone}`" class="text-white hover:underline">{{ phone }}</a></p>
              <p>{{ fullAddressStr || 'Islamabad, Pakistan' }}</p>
            </div>
          </div>

        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Professional Event Management Services</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a v-if="phone" :href="`tel:${phone}`" class="flex-1 py-3 rounded-xl bg-zinc-100 text-zinc-900 font-semibold text-sm text-center flex items-center justify-center gap-2">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm text-center flex items-center justify-center gap-2 shadow-xs">
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>

  </div>
</template>
