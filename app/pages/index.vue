<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

// Source business data
const business = {
  title: "Raza Events | Event Management & Wedding Planner Company",
  category: "Event management company",
  categories: [
    "Event management company",
    "Event planner",
    "Event venue"
  ],
  address: "House No, Raza Events | Event Management & Wedding Planner Company, 37 Street F11, Irfan Abad Taramri, Islamabad, 45500, Pakistan",
  complete_address: {
    street: "House No, 37 Street F11",
    borough: "Irfan Abad Taramri",
    city: "Islamabad",
    postal_code: "45500",
    state: "",
    country: "PK"
  },
  phone: "+92 324 9000599",
  latitude: 33.6420919,
  longitude: 73.1674525,
  review_count: 4,
  review_rating: 4,
  reviews_per_rating: {
    "1": 1,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 3
  },
  open_hours: {
    "Monday": ["10 AM–10 PM"],
    "Tuesday": ["10 AM–8:30 PM"],
    "Wednesday": ["10 AM–10 PM"],
    "Thursday": ["10 AM–10 PM"],
    "Friday": ["10 AM–10 PM"],
    "Saturday": ["10 AM–10 PM"],
    "Sunday": ["10 AM–10 PM"]
  },
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLc9nY197oaVbxaSTHAYpSHEKyQcrcV_PcDCRncC3edP1eyCs5FIHb8rAubMsHlhql7in8lDlVz4NNp3JiP4DXpBJivjGojgNL7Vs7m-hmZxloZedOA-wh-H9S5OHJT5gBccSjnQ=w426-h240-k-no",
  link: "https://www.google.com/maps/place/Raza+Events+%7C+Event+Management+%26+Wedding+Planner+Company/data=!4m7!3m6!1s0x38dfeb13db9c9de1:0xe06890a2ac47ce27!8m2!3d33.6420919!4d73.1674525!16s%2Fg%2F11fpqq_rd8!19sChIJ4Z2c2xPr3zgRJ85HrKKQaOA?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  place_id: "ChIJ4Z2c2xPr3zgRJ85HrKKQaOA",
  user_reviews: [
    {
      Name: "Sahar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJm3Pr1sNoCWu6XBfJAKRuZ5s1gx98AgUQhAYQRM_L9h5aonw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Highly recommended. We have a very good experience with Raza events.",
      Images: null,
      When: "a year ago",
      text_original: "Highly recommended. We have a very good experience with Raza events.",
      text_translated: "",
      published_at: "2024-12-14T13:36:30.683801Z"
    },
    {
      Name: "Muhammad Irshad",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW1nqeVH7en3knrtpC5ieaMCc21gTihoWfYP7ES9hvjH8i8QAc=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "10 months ago",
      text_original: "",
      text_translated: "",
      published_at: "2026-02-02T15:53:59.911551Z"
    },
    {
      Name: "Azra Shereen",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL76DzKdpEpKlsA-tvwhzolondu34VRfpGkhL9madY0F-Q5rA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "3 years ago",
      text_original: "",
      text_translated: "",
      published_at: "2023-09-16T16:49:48.34572Z"
    },
    {
      Name: "Gulam and the Gulam and all",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJZ85WxornhCrnlMMIc-BYIWTmetWwqmPTutfWauDJXAfGf4A=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "",
      Images: null,
      When: "4 years ago",
      text_original: "",
      text_translated: "",
      published_at: "2022-02-03T15:32:47.610434Z"
    }
  ]
}

// Brand accent style variables
const brandStyle = {
  '--brand': '#be123c',
  '--brand-dark': '#9f1239',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

// Clean phone link
const phoneHref = computed(() => {
  const digits = business.phone.replace(/[^\d+]/g, '')
  return digits ? `tel:${digits}` : null
})

// Address formatting
const formattedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
    'Pakistan'
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address.replace(/\|/g, '').trim()
})

// Directions URL
const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(formattedAddress.value)}`
})

// Map embed URL
const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return null
})

// Days list and hours parsing
const weekDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const parsedHours = computed(() => {
  return weekDays.map((day) => {
    const dayHours = business.open_hours[day as keyof typeof business.open_hours]
    const text = dayHours && dayHours.length ? dayHours.join(', ') : 'Closed'
    return { day, text, isClosed: text.toLowerCase() === 'closed' }
  })
})

// Hydration-safe today highlight
const todayName = ref<string | null>(null)
onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone })
    todayName.value = formatter.format(new Date())
  } catch {
    todayName.value = null
  }
})

const todayHoursText = computed(() => {
  if (!todayName.value) return null
  const dayData = parsedHours.value.find((h) => h.day === todayName.value)
  return dayData ? dayData.text : null
})

// Reviews processing
const writtenReviews = computed(() => {
  return business.user_reviews.filter((r) => r.text_original && r.text_original.trim().length > 0)
})

const ratingDistribution = computed(() => {
  const total = business.review_count || 1
  return [5, 4, 3, 2, 1].map((stars) => {
    const count = Number(business.reviews_per_rating[String(stars) as keyof typeof business.reviews_per_rating] || 0)
    const percentage = Math.round((count / total) * 100)
    return { stars, count, percentage }
  })
})

const formatMonthYear = (isoDate: string) => {
  if (!isoDate) return ''
  try {
    const date = new Date(isoDate)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

// Mobile navigation menu state & handlers
const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

const handleKeyDown = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})

// Image error handling
const hideBrokenImage = (event: Event) => {
  const target = event.target as HTMLElement
  if (target) {
    target.style.display = 'none'
  }
}

// SEO Meta
useSeoMeta({
  title: 'Raza Events | Event Management & Wedding Planner in Islamabad',
  description: 'Raza Events provides comprehensive event management, wedding planning, and venue coordination in Irfan Abad Taramri, Islamabad.',
  ogTitle: 'Raza Events | Event Management & Wedding Planner Company',
  ogDescription: 'Full-service event management and wedding planning company based in Irfan Abad Taramri, Islamabad, Pakistan.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Raza Events | Event Management & Wedding Planner Company',
  twitterDescription: 'Full-service event management and wedding planning company based in Irfan Abad Taramri, Islamabad, Pakistan.'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Images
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: 'Raza Events | Event Management & Wedding Planner Company',
    category: 'Event management company',
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.borough,
      postalCode: business.complete_address.postal_code,
      addressCountry: 'PK'
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to content link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-sm focus:shadow-sm"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
        <a href="#hero" class="font-serif text-xl sm:text-2xl font-bold tracking-tight text-slate-900 hover:text-(--brand-ink) transition-colors">
          Raza Events
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-700" aria-label="Main navigation">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
        </nav>

        <!-- CTA Header Action -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            v-if="phoneHref"
            :href="phoneHref"
            class="inline-flex items-center gap-2 px-4 py-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call Now</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-sm text-slate-700 hover:text-slate-900 hover:bg-slate-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3"
      >
        <nav class="flex flex-col space-y-2 text-base font-medium text-slate-800" aria-label="Mobile navigation">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-sm hover:bg-slate-50 hover:text-(--brand-ink)">About</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-sm hover:bg-slate-50 hover:text-(--brand-ink)">Services</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-sm hover:bg-slate-50 hover:text-(--brand-ink)">Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-sm hover:bg-slate-50 hover:text-(--brand-ink)">Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-sm hover:bg-slate-50 hover:text-(--brand-ink)">Location</a>
        </nav>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a
            v-if="phoneHref"
            :href="phoneHref"
            @click="closeMobileMenu"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
          <a
            :href="directionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            @click="closeMobileMenu"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 text-base font-semibold text-slate-800 bg-slate-100 hover:bg-slate-200 rounded-sm shadow-xs transition-colors"
          >
            <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-slate-600" aria-hidden="true" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="scroll-mt-24 bg-white border-b border-slate-200 py-12 sm:py-16 lg:py-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-pretty">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-semibold">
                <UIcon name="i-lucide-sparkles" class="size-4 shrink-0" aria-hidden="true" />
                <span>Event Management & Wedding Planning</span>
              </div>

              <h1 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-extrabold text-slate-900 tracking-tight leading-tight">
                Raza Events
              </h1>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed max-w-2xl">
                Professional event management, wedding planning, and venue coordination services located in Irfan Abad Taramri, Islamabad.
              </p>

              <!-- Rating Badge -->
              <div class="flex items-center gap-3 pt-1">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 4" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 text-slate-300" aria-hidden="true" />
                </div>
                <span class="text-sm font-semibold text-slate-900">4.0</span>
                <span class="text-slate-400">·</span>
                <a href="#reviews" class="text-sm text-slate-600 hover:text-(--brand-ink) underline decoration-slate-300 underline-offset-4">
                  4 Google reviews
                </a>
              </div>

              <!-- CTAs -->
              <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a
                  v-if="phoneHref"
                  :href="phoneHref"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call {{ business.phone }}</span>
                </a>

                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 text-base font-semibold text-slate-800 bg-slate-100 hover:bg-slate-200 border border-slate-200 rounded-sm transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-slate-400"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-slate-600" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero Image Box -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-sm overflow-hidden bg-slate-100 border border-slate-200 shadow-sm aspect-4/3 sm:aspect-16/10 lg:aspect-4/3">
                <img
                  v-if="business.thumbnail"
                  :src="business.thumbnail"
                  alt="Raza Events – Event Management & Wedding Planner Company"
                  width="800"
                  height="600"
                  decoding="async"
                  loading="eager"
                  fetchpriority="high"
                  class="w-full h-full object-cover"
                  @error="hideBrokenImage"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center bg-gradient-to-br from-slate-100 to-slate-200 text-slate-500">
                  <UIcon name="i-lucide-calendar-heart" class="size-16 mb-2 text-(--brand-ink)" aria-hidden="true" />
                  <span class="font-serif text-lg font-semibold text-slate-800">Raza Events</span>
                  <span class="text-xs text-slate-500 mt-1">Islamabad, Pakistan</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-slate-100 border-b border-slate-200 py-4">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4 text-center divide-y md:divide-y-0 md:divide-x divide-slate-200">
            <div class="py-2 md:py-0 px-2 flex flex-col items-center justify-center">
              <span class="text-xs uppercase tracking-wider font-semibold text-slate-500">Category</span>
              <span class="text-sm font-semibold text-slate-900 mt-0.5">Event Management</span>
            </div>
            <div class="py-2 md:py-0 px-2 flex flex-col items-center justify-center">
              <span class="text-xs uppercase tracking-wider font-semibold text-slate-500">Location</span>
              <span class="text-sm font-semibold text-slate-900 mt-0.5">Islamabad, PK</span>
            </div>
            <div class="py-2 md:py-0 px-2 flex flex-col items-center justify-center">
              <span class="text-xs uppercase tracking-wider font-semibold text-slate-500">Google Rating</span>
              <span class="text-sm font-semibold text-slate-900 mt-0.5 flex items-center gap-1">
                <span>4.0</span>
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-400" aria-hidden="true" />
                <span class="text-xs font-normal text-slate-600">(4 reviews)</span>
              </span>
            </div>
            <div class="py-2 md:py-0 px-2 flex flex-col items-center justify-center">
              <span class="text-xs uppercase tracking-wider font-semibold text-slate-500">Today's Hours</span>
              <span class="text-sm font-semibold text-slate-900 mt-0.5">
                {{ todayHoursText || '10:00 AM – 10:00 PM' }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-20 bg-white border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight">
              About Raza Events
            </h2>
            <div class="w-12 h-0.5 bg-(--brand) mx-auto"></div>
            <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty pt-2">
              Raza Events is an event management and wedding planner company located at House No 37, Street F11, Irfan Abad Taramri in Islamabad. We assist clients with event planning, wedding execution, and venue coordination to help make gatherings structured and memorable.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="p-6 rounded-sm bg-slate-50 border border-slate-200 space-y-3">
              <div class="w-10 h-10 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-calendar-range" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="font-bold text-slate-900 text-lg">Event Management</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Full coordination services for private gatherings, corporate events, and social functions in Islamabad.
              </p>
            </div>

            <div class="p-6 rounded-sm bg-slate-50 border border-slate-200 space-y-3">
              <div class="w-10 h-10 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="font-bold text-slate-900 text-lg">Wedding Planning</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Dedicated planning and setup support tailored for wedding celebrations and special ceremonies.
              </p>
            </div>

            <div class="p-6 rounded-sm bg-slate-50 border border-slate-200 space-y-3">
              <div class="w-10 h-10 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-building" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="font-bold text-slate-900 text-lg">Event Venue</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Venue management options and space planning for hosting guests and functions.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-20 bg-slate-50 border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
              <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight">
                Services & Capabilities
              </h2>
              <p class="text-slate-600 mt-2 text-sm sm:text-base">
                Primary category offerings provided by Raza Events in Islamabad.
              </p>
            </div>
            <a
              v-if="phoneHref"
              :href="phoneHref"
              class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:text-(--brand-dark) transition-colors"
            >
              <span>Inquire for Details</span>
              <UIcon name="i-lucide-arrow-right" class="size-4 shrink-0" aria-hidden="true" />
            </a>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div
              v-for="cat in business.categories"
              :key="cat"
              class="bg-white p-6 rounded-sm border border-slate-200 shadow-xs space-y-4 hover:border-(--brand) transition-colors"
            >
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold px-2.5 py-1 rounded-sm bg-slate-100 text-slate-700">Official Category</span>
                <UIcon name="i-lucide-check-circle2" class="size-5 text-(--brand-ink)" aria-hidden="true" />
              </div>
              <h3 class="font-serif font-bold text-xl text-slate-900">{{ cat }}</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Professional services tailored for {{ cat.toLowerCase() }} requirements in the Islamabad area.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-20 bg-white border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
            <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight">
              Customer Feedback
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Reviews and rating summary from Google Maps listing
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
            <!-- Rating Breakdown Card -->
            <div class="lg:col-span-4 bg-slate-50 p-6 rounded-sm border border-slate-200 space-y-6">
              <div class="text-center space-y-2">
                <div class="text-4xl font-extrabold text-slate-900">4.0</div>
                <div class="flex items-center justify-center text-amber-500 gap-1">
                  <UIcon v-for="i in 4" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 text-slate-300" aria-hidden="true" />
                </div>
                <div class="text-sm font-medium text-slate-600">Based on 4 Google reviews</div>
              </div>

              <!-- Rating Distribution Bars -->
              <div class="space-y-2 pt-2 border-t border-slate-200">
                <div
                  v-for="item in ratingDistribution"
                  :key="item.stars"
                  class="flex items-center text-xs text-slate-600 gap-2"
                >
                  <span class="w-8 font-medium shrink-0">{{ item.stars }} star</span>
                  <div class="grow h-2 bg-slate-200 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-400 rounded-full transition-all duration-300"
                      :style="{ width: `${item.percentage}%` }"
                    ></div>
                  </div>
                  <span class="w-6 text-right shrink-0 text-slate-500">{{ item.count }}</span>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 text-sm font-semibold text-slate-800 bg-white hover:bg-slate-100 border border-slate-200 rounded-sm transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4 shrink-0 text-slate-500" aria-hidden="true" />
                  <span>View on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Review Cards List -->
            <div class="lg:col-span-8 space-y-4">
              <h3 class="text-lg font-bold text-slate-900">Selected Customer Reviews</h3>
              
              <!-- Review with written text -->
              <div
                v-for="review in writtenReviews"
                :key="review.published_at"
                class="p-6 bg-white rounded-sm border border-slate-200 shadow-xs space-y-4"
              >
                <div class="flex items-center justify-between gap-4">
                  <div class="flex items-center gap-3">
                    <UAvatar
                      :src="review.ProfilePicture"
                      :alt="review.Name"
                      size="md"
                      icon="i-lucide-user"
                    />
                    <div>
                      <div class="font-semibold text-slate-900 text-sm">{{ review.Name }}</div>
                      <div class="text-xs text-slate-500">{{ formatMonthYear(review.published_at) }}</div>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                </div>
                <blockquote class="text-slate-700 text-sm leading-relaxed whitespace-pre-line italic">
                  "{{ review.text_original }}"
                </blockquote>
              </div>

              <!-- Other rating entries note -->
              <div class="p-4 bg-slate-50 rounded-sm border border-slate-200 text-xs text-slate-600 flex items-start gap-2">
                <UIcon name="i-lucide-info" class="size-4 text-slate-500 shrink-0 mt-0.5" aria-hidden="true" />
                <span>
                  Additional Google ratings exist without written feedback text (including 5-star ratings by Muhammad Irshad and Azra Shereen).
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-20 bg-slate-50 border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-10">
            <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight">
              Hours of Operation
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Weekly operating schedule for Raza Events in Islamabad
            </p>
          </div>

          <div class="bg-white rounded-sm border border-slate-200 shadow-xs overflow-hidden max-w-2xl mx-auto">
            <div class="divide-y divide-slate-200">
              <div
                v-for="row in parsedHours"
                :key="row.day"
                class="px-6 py-4 flex items-center justify-between text-sm transition-colors"
                :class="[
                  todayName === row.day ? 'bg-(--brand-soft) font-semibold' : 'hover:bg-slate-50'
                ]"
              >
                <div class="flex items-center gap-2">
                  <span :class="todayName === row.day ? 'text-(--brand-ink) font-bold' : 'text-slate-900'">
                    {{ row.day }}
                  </span>
                  <UBadge
                    v-if="todayName === row.day"
                    color="neutral"
                    variant="subtle"
                    size="xs"
                    class="text-xs"
                  >
                    Today
                  </UBadge>
                </div>
                <span :class="row.isClosed ? 'text-rose-600 font-medium' : 'text-slate-700'">
                  {{ row.text }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Map Section -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-20 bg-white border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight">
                  Visit & Contact Us
                </h2>
                <p class="text-slate-600 text-sm sm:text-base mt-2">
                  Located in the Irfan Abad Taramri area of Islamabad.
                </p>
              </div>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3 p-4 rounded-sm bg-slate-50 border border-slate-200">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Address</h3>
                    <p class="text-sm text-slate-600 mt-1 leading-relaxed">
                      {{ formattedAddress }}
                    </p>
                    <a
                      :href="directionsUrl"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="inline-flex items-center gap-1.5 text-xs font-semibold text-(--brand-ink) hover:text-(--brand-dark) mt-2"
                    >
                      <span>Get directions on Google Maps</span>
                      <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-sm bg-slate-50 border border-slate-200">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Phone</h3>
                    <p class="text-sm text-slate-600 mt-1">
                      {{ business.phone }}
                    </p>
                    <a
                      v-if="phoneHref"
                      :href="phoneHref"
                      class="inline-flex items-center gap-1.5 text-xs font-semibold text-(--brand-ink) hover:text-(--brand-dark) mt-2"
                    >
                      <span>Call now</span>
                      <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Iframe Container -->
            <div class="lg:col-span-7">
              <div class="rounded-sm overflow-hidden border border-slate-200 bg-slate-100 shadow-xs h-80 sm:h-96 relative">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  title="Map showing Raza Events"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="w-full h-full"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center p-6 text-center text-slate-600">
                  <span>Map data available on Google Maps</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Contact Banner Section -->
      <section class="py-16 bg-slate-900 text-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-2xl sm:text-3xl font-bold tracking-tight text-white">
            Plan Your Next Event in Islamabad
          </h2>
          <p class="text-slate-300 max-w-xl mx-auto text-sm sm:text-base leading-relaxed">
            Get in touch with Raza Events to discuss your event management or wedding planning needs.
          </p>
          <div class="pt-2 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a
              v-if="phoneHref"
              :href="phoneHref"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-6 py-3.5 text-base font-semibold text-slate-100 bg-slate-800 hover:bg-slate-700 border border-slate-700 rounded-sm transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" aria-hidden="true" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div>
            <span class="font-serif text-xl font-bold text-white tracking-tight">Raza Events</span>
            <p class="text-xs text-slate-400 mt-2 leading-relaxed">
              Event Management & Wedding Planner Company based in Irfan Abad Taramri, Islamabad, Pakistan.
            </p>
          </div>

          <div>
            <h3 class="text-xs uppercase tracking-wider font-semibold text-slate-300">Quick Links</h3>
            <ul class="mt-3 space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div>
            <h3 class="text-xs uppercase tracking-wider font-semibold text-slate-300">Contact Details</h3>
            <div class="mt-3 space-y-2 text-sm text-slate-400">
              <p>House No 37 Street F11, Irfan Abad Taramri, Islamabad, PK</p>
              <p v-if="phoneHref">
                <a :href="phoneHref" class="hover:text-white transition-colors">{{ business.phone }}</a>
              </p>
              <p class="text-xs text-slate-500 pt-1">
                Open 10:00 AM – 10:00 PM (Tue: 10:00 AM – 8:30 PM)
              </p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} Raza Events. All rights reserved.</p>
          <a
            :href="business.link"
            target="_blank"
            rel="noopener noreferrer"
            class="hover:text-slate-400 underline"
          >
            Google Maps Listing
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>
