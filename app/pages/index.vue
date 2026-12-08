<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage,
  defineOgImage,
  definePageMeta
} from '#imports'

// Technical requirements: Nuxt 4, Light mode only
definePageMeta({
  colorMode: 'light'
})

/**
 * ARCHETYPE: Legal & Professional Services (Tax Consultancy)
 * PRIMARY MOTIVATION: Trust, Expertise, Compliance, 24/7 Availability.
 * PRIMARY CTA: Phone Call or Email Enquiry.
 * ACCENT: Professional Navy/Slate (#1e293b).
 */

// 1. DATA ACQUISITION & NORMALIZATION
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded fallback data for truthfulness and robustness
const fallback = {
  longitude: 74.3035193,
  latitude: 31.5706153,
  title: "Best Tax Consultancy by Adv Ahsan Ranjha & Co",
  category: "Law firm",
  categories: ["Law firm"],
  address: "Second Floor Office No 1, Computer Plaza, Court St, St Nagar, Lahore, 54000, Pakistan",
  phone: "+92 307 8868667",
  review_count: 17,
  review_rating: 5,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeDL7RzzwzrqHu2ltr6LxCJ6yXFJllw8pchJgImF7NXv_jzxiO6rdF9hXk7PHZ9j4mc84aAtHf_A7AL3xFXtY_RA_RMkUdNfFXsB95mK_b9N9bAAc4rwaBjeClqsq5wiCS2sTAoqyea5aI=w973-h240-k-no",
  complete_address: {
    borough: "Saint Nagar",
    street: "Second Floor Office No 1, Computer Plaza, Court St",
    city: "Lahore",
    postal_code: "54000",
    country: "PK"
  },
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  user_reviews: [
    {
      Name: "Sajjad Sheikh",
      Rating: 5,
      text_original: "Excellent services and kind attitude regarding all matters. Specialy tax concerning thanx to Mr. Ahsan sb..",
      published_at: "2026-09-28T09:33:01.991476Z"
    },
    {
      Name: "Salman Yousaf",
      Rating: 5,
      text_original: "I have best experience in this consultancy they have professional team for all your Tax related issues such as ATL, Tax return and they also offer tax return and handling for business firm.",
      published_at: "2026-07-06T07:05:36.336393Z"
    },
    {
      Name: "M Usman Sohail",
      Rating: 5,
      text_original: "Outstanding legal services and exceptional client support. The lawyers are highly skilled, professional, and genuinely committed to achieving the best results for their clients.",
      published_at: "2026-06-28T08:59:41.808732Z"
    }
  ]
}

const b = computed(() => live.value || fallback)

// Helper: Clean and normalize strings
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

// Helper: Secure array handling
function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// 2. SEO & STRUCTURED DATA
const businessName = computed(() => clean(b.value?.title) || 'Best Tax Consultancy')
const businessCity = computed(() => clean(b.value?.complete_address?.city) || 'Lahore')
const businessCategory = computed(() => clean(b.value?.category) || 'Law Firm')

useSeoMeta({
  title: `${businessName.value} | Expert Tax & Legal Services in ${businessCity.value}`,
  description: `Professional ${businessCategory.value} in ${businessCity.value} providing 24/7 expert consultancy for tax returns, ATL handling, and legal matters. Rated ${b.value?.review_rating}/5.`,
  ogTitle: `${businessName.value} | ${businessCategory.value}`,
  ogDescription: `Trusted legal and tax consultancy in Lahore. 24/7 professional support for business firms and individuals.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineWebPage(),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    telephone: b.value?.phone,
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 17
    }
  })
])

// Mandatory OG Image Declarations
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

// 3. UI STATE
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// 4. CONTACT FORM LOGIC
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const errors = ref<Record<string, string>>({})

function validateForm() {
  errors.value = {}
  if (!form.value.name.trim()) errors.value.name = 'Name is required'
  if (!form.value.email.trim() || !form.value.email.includes('@')) errors.value.email = 'Valid email is required'
  if (!form.value.message.trim()) errors.value.message = 'Message is required'
  return Object.keys(errors.value).length === 0
}

function handleContact() {
  if (form.value.website) {
    status.value = 'success'
    return
  }

  if (!validateForm()) return

  status.value = 'sending'
  
  const recipient = b.value?.phone ? 'advahsanranjha@example.com' : 'contact@example.com' 
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  try {
    window.location.href = mailtoUrl
    status.value = 'success'
  } catch (e) {
    status.value = 'error'
  }
}

// 5. COMPUTED SECTIONS
const services = [
  { name: 'Tax Return Filing', desc: 'Expert preparation and filing of individual and corporate income tax returns.' },
  { name: 'ATL Registration', desc: 'Ensuring your active status on the Active Taxpayers List for reduced withholding.' },
  { name: 'Business Firm Handling', desc: 'Comprehensive tax management and compliance for small to large scale firms.' },
  { name: 'Legal Consultancy', desc: 'Professional legal advice on civil, corporate, and commercial matters.' }
]

const reviews = computed(() => {
  return safeArray(b.value?.user_reviews)
    .filter(r => clean(r.text_original || r.Description))
    .slice(0, 6)
})

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps?q=${lat},${lng}&output=embed`
  }
  return null
})
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 selection:bg-slate-200" 
    style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 h-16 sm:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="bg-(--brand) size-10 rounded-lg flex items-center justify-center text-white">
            <UIcon name="i-lucide-scale" class="size-6" />
          </div>
          <span class="font-bold text-lg sm:text-xl tracking-tight text-slate-900 line-clamp-1">
            {{ b?.title || 'Ahsan Ranjha & Co' }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-slate-600 transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-slate-600 transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-slate-600 transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-slate-600 transition-colors">Contact</a>
          <UButton 
            v-if="b?.phone" 
            :to="`tel:${b.phone}`" 
            size="md" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl p-4 space-y-4">
          <a @click="isMenuOpen = false" href="#about" class="block py-2 text-lg font-medium text-slate-700">About</a>
          <a @click="isMenuOpen = false" href="#services" class="block py-2 text-lg font-medium text-slate-700">Services</a>
          <a @click="isMenuOpen = false" href="#reviews" class="block py-2 text-lg font-medium text-slate-700">Reviews</a>
          <a @click="isMenuOpen = false" href="#contact" class="block py-2 text-lg font-medium text-slate-700">Contact</a>
          <div class="pt-2 border-t border-slate-50">
             <UButton 
              v-if="b?.phone" 
              :to="`tel:${b.phone}`" 
              block 
              size="lg" 
              class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold"
            >
              {{ b.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-slate-50 pt-16 pb-24 lg:pt-32 lg:pb-40 overflow-hidden">
        <div class="absolute inset-0 z-0 pointer-events-none opacity-10">
          <svg class="h-full w-full" viewBox="0 0 100 100" preserveAspectRatio="none">
            <pattern id="grid" width="10" height="10" patternUnits="userSpaceOnUse">
              <path d="M 10 0 L 0 0 0 10" fill="none" stroke="currentColor" stroke-width="0.5"/>
            </pattern>
            <rect width="100%" height="100%" fill="url(#grid)" />
          </svg>
        </div>

        <div class="max-w-7xl mx-auto px-4 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 lg:gap-20 items-center">
            <div class="space-y-8 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-white shadow-sm border border-slate-200 rounded-full">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-xs font-bold uppercase tracking-wider text-slate-500">
                  Top Rated Tax Consultancy
                </span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight text-pretty">
                Professional Legal & Tax Experts in <span class="text-(--brand-ink)">Lahore</span>
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed text-balance">
                Specialized in FBR returns, ATL handling, and comprehensive business firm legalities. Adv Ahsan Ranjha & Co provides reliable, 24/7 expert services tailored to your needs.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton 
                  href="#contact"
                  size="xl" 
                  class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-full px-8 shadow-lg shadow-slate-200"
                >
                  Send Enquiry
                </UButton>
                <UButton 
                  v-if="b?.phone"
                  :to="`tel:${b.phone}`"
                  variant="outline"
                  size="xl" 
                  class="w-full sm:w-auto border-2 border-slate-200 hover:bg-white text-slate-900 font-bold rounded-full px-8"
                >
                  Call {{ b.phone }}
                </UButton>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute -inset-4 bg-linear-to-tr from-slate-200 to-transparent rounded-3xl -rotate-2 opacity-50 group-hover:rotate-0 transition-transform duration-500"></div>
              <div class="relative bg-white p-2 rounded-2xl shadow-2xl overflow-hidden aspect-video sm:aspect-square lg:aspect-[4/5]">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="businessName"
                  class="w-full h-full object-cover rounded-xl"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  decoding="async"
                />
                <div v-else class="w-full h-full bg-(--brand-soft) flex items-center justify-center">
                   <UIcon name="i-lucide-briefcase" class="size-20 text-slate-300" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center space-y-1">
              <p class="text-3xl font-bold text-slate-900">5.0</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Google Rating</p>
            </div>
            <div class="text-center space-y-1">
              <p class="text-3xl font-bold text-slate-900">17+</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Happy Clients</p>
            </div>
            <div class="text-center space-y-1">
              <p class="text-3xl font-bold text-slate-900">24/7</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Available Support</p>
            </div>
            <div class="text-center space-y-1">
              <p class="text-3xl font-bold text-slate-900">Lahore</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Primary Office</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 leading-tight">
                Dedicated to Your Professional Compliance & Legal Success
              </h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                Adv Ahsan Ranjha & Co is a premier legal and tax firm based in Lahore, Pakistan. We specialize in navigating the complexities of FBR regulations, tax filing, and business legal structures. 
              </p>
              <p class="text-lg text-slate-600 leading-relaxed">
                Our team is recognized for a kind attitude and professional diligence in all matters. Whether you are an individual needing help with tax returns or a business firm requiring strategic tax handling, our 24/7 availability ensures you never miss a deadline.
              </p>
              
              <ul class="space-y-4">
                <li v-for="item in ['Professional Team of Experts', 'ATL Status Management', 'Civil & Corporate Legalities', 'Kind & Responsive Attitude']" :key="item" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand-ink) shrink-0" />
                  <span class="font-semibold text-slate-700">{{ item }}</span>
                </li>
              </ul>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="bg-slate-100 rounded-2xl aspect-[4/5] overflow-hidden">
                <img src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=600" alt="Law library" class="w-full h-full object-cover" />
              </div>
              <div class="bg-slate-100 rounded-2xl aspect-[4/5] overflow-hidden mt-8">
                <img src="https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=600" alt="Legal documents" class="w-full h-full object-cover" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Our Core Offerings</h2>
            <p class="text-slate-600 max-w-2xl mx-auto">Providing specialized tax and legal solutions for individuals and corporations in Pakistan.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.name" class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100 group">
              <div class="bg-(--brand-soft) size-12 rounded-xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-file-text" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.name }}</h3>
              <p class="text-slate-600 leading-relaxed text-sm">
                {{ service.desc }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">Client Feedback</h2>
              <div class="flex items-center gap-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="font-bold text-slate-900">5.0 Based on 17 Reviews</span>
              </div>
            </div>
            <UButton 
              v-if="b?.link" 
              :to="b.link" 
              target="_blank" 
              rel="noopener noreferrer" 
              variant="link" 
              class="text-(--brand-ink) font-bold p-0"
            >
              View on Google Maps <UIcon name="i-lucide-external-link" class="ml-1 size-4" />
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="flex flex-col bg-slate-50 p-8 rounded-2xl border border-slate-100">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="md"
                  class="border-2 border-white shadow-sm"
                />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
              </div>
              <p class="text-slate-600 italic leading-relaxed text-sm grow">
                "{{ clean(review.text_original || review.Description) }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 bg-slate-50 border-y border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-12 gap-12">
            <!-- Info -->
            <div class="lg:col-span-5 space-y-10">
              <div class="space-y-4">
                <h2 class="text-3xl font-bold text-slate-900">Visit Our Office</h2>
                <p class="text-slate-600">Our firm is conveniently located at Computer Plaza, Lahore, and we are available 24/7 for your consultancy needs.</p>
              </div>

              <div class="space-y-6">
                <div class="flex gap-4">
                  <div class="bg-white size-10 rounded-lg shadow-sm border border-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 mb-1">Address</p>
                    <p class="text-sm text-slate-600 leading-relaxed">{{ b?.address }}</p>
                    <UButton 
                      v-if="b?.link" 
                      :to="b.link" 
                      target="_blank" 
                      variant="link" 
                      class="p-0 text-xs font-bold text-(--brand-ink) mt-2"
                    >
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="bg-white size-10 rounded-lg shadow-sm border border-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 mb-1">Contact</p>
                    <p v-if="b?.phone" class="text-sm text-slate-600">{{ b.phone }}</p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="bg-white size-10 rounded-lg shadow-sm border border-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div class="grow">
                    <p class="font-bold text-slate-900 mb-3">Opening Hours</p>
                    <div class="grid grid-cols-2 gap-y-2 text-sm">
                      <template v-for="(hours, day) in b?.open_hours" :key="day">
                        <span :class="{'font-bold text-(--brand-ink)': mounted && todayDay === day}" class="text-slate-500">{{ day }}</span>
                        <span :class="{'font-bold text-(--brand-ink)': mounted && todayDay === day}" class="text-slate-900 text-right">{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                      </template>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map -->
            <div class="lg:col-span-7 h-96 lg:h-auto rounded-3xl overflow-hidden shadow-xl border-4 border-white">
              <iframe 
                v-if="mapUrl"
                :src="mapUrl" 
                class="w-full h-full border-0" 
                allowfullscreen 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="w-full h-full bg-slate-200 flex items-center justify-center text-slate-400">
                 <UIcon name="i-lucide-map" class="size-16" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4">
          <div class="bg-white rounded-3xl shadow-2xl border border-slate-50 overflow-hidden">
            <div class="p-8 sm:p-12">
              <div class="text-center space-y-4 mb-12">
                <h2 class="text-3xl font-bold text-slate-900 tracking-tight">Direct Consultation Enquiry</h2>
                <p class="text-slate-600">Please fill out the form below. This will open your email application with your message prepared.</p>
              </div>

              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="sr-only" aria-hidden="true">
                  <input v-model="form.website" tabindex="-1" autocomplete="off" name="website" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700 ml-1">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                      :aria-invalid="!!errors.name"
                    />
                    <p v-if="errors.name" class="text-xs text-red-500">{{ errors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700 ml-1">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                      :aria-invalid="!!errors.email"
                    />
                    <p v-if="errors.email" class="text-xs text-red-500">{{ errors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700 ml-1">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700 ml-1">How can we help? *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    rows="4" 
                    required 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                    :aria-invalid="!!errors.message"
                  ></textarea>
                  <p v-if="errors.message" class="text-xs text-red-500">{{ errors.message }}</p>
                </div>

                <div class="pt-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block
                    :loading="status === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 rounded-xl"
                  >
                    Generate Email Enquiry
                  </UButton>
                </div>

                <div v-if="status === 'success'" aria-live="polite" class="bg-green-50 text-green-700 p-4 rounded-xl text-center text-sm font-medium">
                  Your email application should have opened. If it did not, contact us directly at {{ b?.phone }}
                </div>
                <div v-if="status === 'error'" aria-live="polite" class="bg-red-50 text-red-700 p-4 rounded-xl text-center text-sm font-medium">
                  There was an issue opening your email app. Please copy our contact details instead.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-slate-50 border-t border-slate-100">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-slate-900 text-center mb-12 tracking-tight">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-800 list-none">
                What are your consultation hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 text-sm leading-relaxed border-t border-slate-50 pt-4">
                We are available 24 hours a day, 7 days a week, including Fridays and Sundays. You can reach out to us at any time for urgent tax or legal matters.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-800 list-none">
                Do you handle FBR tax returns?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 text-sm leading-relaxed border-t border-slate-50 pt-4">
                Yes, our core expertise lies in preparing and filing income tax returns with the FBR for individuals, businesses, and firms.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-800 list-none">
                How can I get on the ATL?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 text-sm leading-relaxed border-t border-slate-50 pt-4">
                Our team provides professional handling for the Active Taxpayers List (ATL). We ensure your compliance status is up-to-date to help you benefit from reduced withholding tax rates.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2 space-y-6">
            <div class="flex items-center gap-2 text-white">
              <UIcon name="i-lucide-scale" class="size-8" />
              <span class="text-2xl font-bold tracking-tight">{{ b?.title || 'Ahsan Ranjha & Co' }}</span>
            </div>
            <p class="max-w-md leading-relaxed">
              Professional law firm and tax consultancy in Lahore, Pakistan. Dedicated to providing ethical, kind, and highly skilled legal representation and tax advisory.
            </p>
          </div>
          <div>
            <p class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Quick Links</p>
            <nav class="flex flex-col gap-4 text-sm">
              <a href="#about" class="hover:text-white transition-colors">About Firm</a>
              <a href="#services" class="hover:text-white transition-colors">Services</a>
              <a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a>
              <a href="#contact" class="hover:text-white transition-colors">Contact Us</a>
            </nav>
          </div>
          <div>
            <p class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Contact Information</p>
            <div class="space-y-4 text-sm">
              <p class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 mt-0.5" />
                {{ b?.address }}
              </p>
              <p v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ b.phone }}
              </p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ b?.title || 'Best Tax Consultancy' }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#" class="hover:text-white">Privacy Policy</a>
            <a href="#" class="hover:text-white">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white border-t border-slate-100 shadow-[0_-8px_30px_rgb(0,0,0,0.08)] px-4 py-3 pb-[env(safe-area-inset-bottom)] flex gap-3">
      <UButton 
        v-if="b?.phone" 
        :to="`tel:${b.phone}`" 
        block 
        size="lg" 
        class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl h-14"
      >
        <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
      </UButton>
      <UButton 
        v-if="b?.link" 
        :to="b.link" 
        target="_blank" 
        block 
        size="lg" 
        variant="outline"
        class="grow border-2 border-slate-200 text-slate-900 font-bold rounded-xl h-14"
      >
        <UIcon name="i-lucide-map-pin" class="mr-2" /> Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom Brand Styles */
:root {
  --brand: #1e293b;
  --brand-dark: #0f172a;
  --brand-soft: #f1f5f9;
  --brand-ink: #1e293b;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto !important;
  }
}
</style>
