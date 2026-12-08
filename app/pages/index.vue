<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Data fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source (Unified)
const b = computed(() => live.value || {
  title: "Best Tax Consultancy by Adv Ahsan Ranjha & Co",
  category: "Law firm",
  categories: ["Law firm"],
  address: "Second Floor Office No 1, Best Tax Consultancy by Adv Ahsan Ranjha & Co, Computer Plaza, Court St, St Nagar, Lahore, 54000, Pakistan",
  phone: "+92 307 8868667",
  review_count: 17,
  review_rating: 5,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeDL7RzzwzrqHu2ltr6LxCJ6yXFJllw8pchJgImF7NXv_jzxiO6rdF9hXk7PHZ9j4mc84aAtHf_A7AL3xFXtY_RA_RMkUdNfFXsB95mK_b9N9bAAc4rwaBjeClqsq5wiCS2sTAoqyea5aI=w973-h240-k-no",
  timezone: "Asia/Karachi",
  latitude: 31.5706153,
  longitude: 74.3035193,
  complete_address: {
    city: "Lahore",
    country: "PK",
    street: "Computer Plaza, Court St",
    postal_code: "54000"
  },
  open_hours: {
    Monday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Friday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"]
  },
  user_reviews: [
    {
      Name: "Sajjad Sheikh",
      Rating: 5,
      Description: "Excellent services and kind attitude regarding all matters. Specialy tax concerning thanx to Mr. Ahsan sb..",
      published_at: "2026-09-28T09:33:01Z"
    },
    {
      Name: "Salman Yousaf",
      Rating: 5,
      Description: "I have best experience in this consultancy they have professional team for all your Tax related issues such as ATL, Tax return and they also offer tax return and handling for business firm.",
      published_at: "2026-07-06T07:05:36Z"
    },
    {
      Name: "M Usman Sohail",
      Rating: 5,
      Description: "Outstanding legal services and exceptional client support. The lawyers are highly skilled, professional, and genuinely committed to achieving the best results.",
      published_at: "2026-06-28T08:59:41Z"
    }
  ]
})

// Helpers
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (s.toLowerCase() === 'n/a' || !s) ? '' : s
}

const businessName = computed(() => clean(b.value?.title) || 'Best Tax Consultancy')
const category = computed(() => clean(b.value?.category) || 'Law Firm')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Lahore')
const phone = computed(() => clean(b.value?.phone))
const rating = computed(() => Number(b.value?.review_rating) || 0)
const reviewCount = computed(() => Number(b.value?.review_count) || 0)

// SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessName.value} | Expert ${category.value} in ${city.value}`,
  description: `Professional legal and tax consultancy services in ${city.value}. Specializing in Tax returns, ATL, and civil matters with 24/7 availability. Highly rated by local clients.`,
  ogTitle: `${businessName.value} | ${category.value} Lahore`,
  ogDescription: `Trusted tax and legal advisors in Lahore. Open 24/7 for tax returns, ATL filing, and professional legal support.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Structured Data
useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Lahore',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    openingHoursSpecification: [
      { dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'], opens: '00:00', closes: '23:59' }
    ],
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

// Mobile Menu
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Form Logic
const form = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleSubmit = () => {
  if (form.website) { // Honeypot
    status.value = 'success'
    return
  }
  
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(form.email)) {
    formError.value = 'Please enter a valid email address.'
    return
  }

  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${clean(b.value?.emails?.[0]) || 'advahsanranjha@gmail.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  status.value = 'success'
}

// Opening Hours Management
const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Layout Assets (Placeholders as per guidelines)
const heroImg = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200" // Legal/Law stock
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-indigo-100" 
       :style="{ '--brand': '#1e3a8a', '--brand-dark': '#172554', '--brand-soft': '#eff6ff', '--brand-ink': '#1e3a8a' }">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-(--brand-ink) truncate max-w-[240px]">
          {{ businessName }}
        </a>
        
        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in ['Services', 'Reviews', 'Location', 'Contact']" :key="link" 
             :href="`#${link.toLowerCase()}`" 
             class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton v-if="phone" :to="`tel:${phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-gray-600" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="absolute top-18 left-0 w-full bg-white border-b border-gray-100 shadow-xl md:hidden">
          <div class="p-6 flex flex-col gap-4">
            <a v-for="link in ['Services', 'Reviews', 'Location', 'Contact']" :key="link" 
               :href="`#${link.toLowerCase()}`" @click="closeMenu"
               class="text-lg font-medium text-gray-900 border-b border-gray-50 pb-2">
              {{ link }}
            </a>
            <UButton v-if="phone" :to="`tel:${phone}`" block size="lg" class="bg-(--brand) text-white mt-2">
              Call {{ phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32 bg-linear-to-b from-blue-50 to-white">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8">
            <div class="space-y-4">
              <UBadge variant="subtle" class="bg-(--brand-soft) text-(--brand-ink) font-semibold px-3 py-1 rounded-full">
                {{ category }} in {{ city }}
              </UBadge>
              <h1 class="text-4xl md:text-6xl font-extrabold text-gray-900 leading-tight tracking-tight text-balance">
                Professional Legal & Tax Solutions
              </h1>
              <p class="text-lg text-gray-600 leading-relaxed max-w-lg text-pretty">
                Reliable advocacy led by Adv Ahsan Ranjha. We specialize in comprehensive tax consultancy, ATL filing, and civil litigation to protect your interests 24/7.
              </p>
            </div>
            
            <div class="flex flex-wrap gap-4 pt-4">
              <UButton :to="phone ? `tel:${phone}` : '#contact'" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl shadow-lg shadow-blue-900/20">
                {{ phone ? 'Call Representative' : 'Get in Touch' }}
              </UButton>
              <UButton to="#services" variant="ghost" size="xl" class="text-(--brand-ink) font-semibold">
                Our Expertise
              </UButton>
            </div>

            <div v-if="rating > 0" class="flex items-center gap-4 pt-6 border-t border-gray-100">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <p class="text-sm text-gray-500">
                <span class="font-bold text-gray-900">{{ rating }}/5</span> based on {{ reviewCount }} client reviews
              </p>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute inset-0 bg-(--brand) rounded-3xl rotate-2 opacity-5 scale-105 group-hover:rotate-1 transition-transform duration-500"></div>
            <img :src="heroImg" alt="Law firm consultation" class="relative rounded-3xl shadow-2xl object-cover aspect-4/3 w-full" fetchpriority="high" decoding="async">
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-(--brand-ink)">24/7</div>
              <div class="text-sm text-gray-500 uppercase tracking-widest font-semibold">Availability</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-(--brand-ink)">{{ rating }}★</div>
              <div class="text-sm text-gray-500 uppercase tracking-widest font-semibold">Client Rating</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-(--brand-ink)">Tax</div>
              <div class="text-sm text-gray-500 uppercase tracking-widest font-semibold">Consultancy</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-(--brand-ink)">ATL</div>
              <div class="text-sm text-gray-500 uppercase tracking-widest font-semibold">Experts</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl md:text-4xl font-bold text-gray-900">Comprehensive Legal Support</h2>
            <p class="text-gray-600">Expert guidance through complex financial and legal landscapes. We provide end-to-end support for individuals and businesses.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl border border-gray-100 hover:border-blue-100 hover:shadow-xl hover:shadow-blue-900/5 transition-all group">
              <div class="size-14 bg-blue-50 text-(--brand-ink) rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-file-text" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-3">Tax Returns & ATL</h3>
              <p class="text-gray-600">Complete handling of your FBR tax returns and ATL (Active Taxpayer List) status to ensure full compliance and peace of mind.</p>
            </div>
            <div class="p-8 rounded-3xl border border-gray-100 hover:border-blue-100 hover:shadow-xl hover:shadow-blue-900/5 transition-all group">
              <div class="size-14 bg-blue-50 text-(--brand-ink) rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-building" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-3">Business Consultancy</h3>
              <p class="text-gray-600">Strategic tax planning and financial management for firms and corporations, optimizing your tax burden while staying legal.</p>
            </div>
            <div class="p-8 rounded-3xl border border-gray-100 hover:border-blue-100 hover:shadow-xl hover:shadow-blue-900/5 transition-all group">
              <div class="size-14 bg-blue-50 text-(--brand-ink) rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-gavel" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-3">Civil Litigation</h3>
              <p class="text-gray-600">Professional advocacy for civil matters. Our skilled legal team is committed to achieving the best possible results in court.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-3xl md:text-4xl font-bold text-gray-900">What Our Clients Say</h2>
              <p class="text-gray-600 max-w-xl">We pride ourselves on professional service and exceptional client support.</p>
            </div>
            <div class="flex items-center gap-6">
              <div class="text-right">
                <div class="text-2xl font-bold text-gray-900">{{ rating }}.0 / 5</div>
                <div class="text-sm text-gray-500">{{ reviewCount }} Reviews</div>
              </div>
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in b.user_reviews.slice(0, 6)" :key="review.Name" class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="bg-blue-100 text-blue-800" />
                <div>
                  <div class="font-bold text-gray-900">{{ review.Name }}</div>
                  <div class="text-xs text-gray-400">{{ review.When || 'Recently' }}</div>
                </div>
              </div>
              <p class="text-gray-600 italic leading-relaxed">"{{ review.Description }}"</p>
              <div class="mt-4 flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div class="space-y-12">
              <div class="space-y-6">
                <h2 class="text-3xl font-bold text-gray-900">Visit Our Office</h2>
                <div class="flex gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0 mt-1" />
                  <div class="text-gray-600 text-lg leading-relaxed">
                    {{ b.address }}
                  </div>
                </div>
                <div v-if="phone" class="flex gap-4">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) shrink-0" />
                  <a :href="`tel:${phone}`" class="text-lg font-semibold hover:text-(--brand-ink) transition-colors">{{ phone }}</a>
                </div>
              </div>

              <div class="space-y-6">
                <h3 class="text-xl font-bold flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" />
                  Operating Hours
                </h3>
                <div class="grid gap-3 bg-gray-50 p-6 rounded-2xl border border-gray-100">
                  <div v-for="(hours, day) in b.open_hours" :key="day" 
                       class="flex justify-between items-center py-2 border-b border-gray-100 last:border-0"
                       :class="{ 'text-(--brand-ink) font-bold': today === day }">
                    <span class="text-sm font-medium">{{ day }}</span>
                    <span class="text-sm">{{ hours[0] || 'Closed' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="rounded-3xl overflow-hidden shadow-2xl border-8 border-white h-[500px]">
              <iframe 
                v-if="b.latitude && (b.longitude || b.longtitude)"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME&q=${b.latitude},${b.longitude || b.longtitude}`"
                class="w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-700"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Office Location Map">
              </iframe>
              <div v-else class="w-full h-full bg-gray-100 flex items-center justify-center p-8 text-center">
                <div class="space-y-4">
                  <UIcon name="i-lucide-map" class="size-12 text-gray-300 mx-auto" />
                  <p class="text-gray-500">Contact us for directions to our Lahore office.</p>
                  <UButton :to="b.link" target="_blank" color="neutral" variant="outline" class="rounded-full">View on Google Maps</UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-24 bg-(--brand-ink) text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20 items-center">
            <div class="space-y-8">
              <h2 class="text-4xl md:text-5xl font-bold text-balance leading-tight">Ready to Resolve Your Tax Matters?</h2>
              <p class="text-xl text-blue-100/80 leading-relaxed">
                Connect with Mr. Ahsan Ranjha and his expert team. Whether it's an ATL issue, a complex tax return, or legal representation, we are here to assist you 24/7.
              </p>
              
              <div class="space-y-6 pt-4">
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-white/10 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-6 text-blue-300" />
                  </div>
                  <span class="text-lg">Confidential & Expert Consultations</span>
                </div>
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-white/10 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-6 text-blue-300" />
                  </div>
                  <span class="text-lg">Proven Results for Tax Compliance</span>
                </div>
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-white/10 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-6 text-blue-300" />
                  </div>
                  <span class="text-lg">Specialized Business Tax Advisors</span>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 md:p-12 text-gray-900 shadow-2xl">
              <form @submit.prevent="handleSubmit" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" class="hidden" aria-hidden="true" tabindex="-1">
                
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-semibold text-gray-700">Full Name *</label>
                    <input id="name" v-model="form.name" type="text" required maxlength="100" autocomplete="name"
                           class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all bg-gray-50">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-semibold text-gray-700">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254" autocomplete="email"
                           class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all bg-gray-50">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-semibold text-gray-700">Phone Number</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" autocomplete="tel"
                         class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all bg-gray-50">
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-semibold text-gray-700">How can we help? *</label>
                  <textarea id="message" v-model="form.message" required maxlength="2000" rows="4"
                            class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all bg-gray-50 resize-none"></textarea>
                </div>

                <div v-if="formError" class="text-red-600 text-sm font-medium flex items-center gap-2" aria-live="polite">
                  <UIcon name="i-lucide-alert-circle" />
                  {{ formError }}
                </div>

                <UButton type="submit" size="xl" block :disabled="status === 'sending'" 
                         class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 rounded-xl">
                  {{ status === 'sending' ? 'Opening Email Client...' : 'Send Enquiry' }}
                </UButton>
                
                <p class="text-[10px] text-gray-400 text-center uppercase tracking-widest pt-2">
                  Opens your mail client with pre-filled details
                </p>

                <div v-if="status === 'success'" class="mt-4 p-4 bg-green-50 text-green-800 rounded-xl text-sm border border-green-100" aria-live="polite">
                  Thank you. Your email app should have opened. If not, please contact us at <strong>{{ phone }}</strong>.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-950 text-gray-400 py-16 border-t border-gray-900">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-3 gap-12 mb-12">
          <div class="space-y-6">
            <div class="text-white font-bold text-xl">{{ businessName }}</div>
            <p class="text-sm leading-relaxed max-w-xs">
              Professional law firm in Lahore specializing in Tax Consultancy, ATL filing, and expert legal advocacy for individual and corporate clients.
            </p>
          </div>
          
          <div class="space-y-6">
            <div class="text-white font-bold text-sm uppercase tracking-widest">Navigation</div>
            <div class="grid grid-cols-2 gap-4">
              <a v-for="link in ['Services', 'Reviews', 'Location', 'Contact']" :key="link" 
                 :href="`#${link.toLowerCase()}`" class="text-sm hover:text-white transition-colors">
                {{ link }}
              </a>
            </div>
          </div>

          <div class="space-y-6">
            <div class="text-white font-bold text-sm uppercase tracking-widest">Connect</div>
            <div class="space-y-4">
              <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-3 text-sm hover:text-white transition-colors">
                <UIcon name="i-lucide-phone" class="size-4" /> {{ phone }}
              </a>
              <div v-if="b.address" class="flex items-start gap-3 text-sm">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 mt-1" />
                <span>{{ b.address }}</span>
              </div>
            </div>
          </div>
        </div>

        <div class="pt-12 border-t border-gray-900 flex flex-col md:flex-row justify-between items-center gap-6 text-xs font-medium tracking-wide">
          <div>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All Rights Reserved.</div>
          <div class="flex gap-8">
            <a v-if="b.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps</a>
            <span>Lahore, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-50 flex gap-3 pb-[env(safe-area-inset-bottom)]">
      <UButton v-if="phone" :to="`tel:${phone}`" size="xl" block class="bg-(--brand) text-white shadow-2xl rounded-2xl h-14 grow">
        <UIcon name="i-lucide-phone" class="size-5 mr-2" />
        Call Now
      </UButton>
      <UButton v-if="b.link" :to="b.link" target="_blank" size="xl" block class="bg-white text-gray-900 border border-gray-200 shadow-2xl rounded-2xl h-14 shrink-0">
        <UIcon name="i-lucide-navigation" class="size-5" />
      </UButton>
    </div>
  </div>
</template>

<style>
/* Smooth typography and layout adjustments */
@media (prefers-reduced-motion: no-preference) {
  .scroll-smooth {
    scroll-behavior: smooth;
  }
}

/* Custom transitions */
.group:hover img {
  transform: scale(1.02);
  transition: transform 0.5s ease-in-out;
}

/* Accessible focus states */
a:focus-visible, button:focus-visible, input:focus-visible, textarea:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 4px;
}
</style>
