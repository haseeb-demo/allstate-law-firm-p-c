<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  definePageMeta, 
  defineOgImage,
  useSchemaOrg,
  defineLocalBusiness,
  defineWebPage,
  defineWebSite
} from '#imports'

/**
 * Technical Requirements & Page Configuration
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * Data Fetching & Normalization
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source
const b = computed(() => live.value)

/**
 * Defensive Utility Helpers
 */
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

/**
 * Computed Business Properties
 */
const businessName = computed(() => cleanString(b.value?.title) || 'Allstate Law Firm, P.C.')
const category = computed(() => cleanString(b.value?.category) || 'Bankruptcy attorney')
const phone = computed(() => cleanString(b.value?.phone))
const address = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Peoria')
const state = computed(() => cleanString(b.value?.complete_address?.state) || 'Arizona')
const email = computed(() => {
  const emails = safeArray<string>(b.value?.emails)
  return emails.length > 0 ? cleanString(emails[0]) : ''
})

const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))

const accessibilityOptions = computed(() => {
  const groups = safeArray<any>(b.value?.about)
  const accessibility = groups.find(g => g.id === 'accessibility')
  return safeArray<any>(accessibility?.options).filter(o => o.enabled === true)
})

const galleryImages = computed(() => {
  const rawImages = safeArray<any>(b.value?.images)
  const deduped = new Map()
  
  if (b.value?.thumbnail) deduped.set(b.value.thumbnail, { image: b.value.thumbnail, title: 'Office' })
  
  rawImages.forEach(img => {
    if (img.image && !deduped.has(img.image)) {
      deduped.set(img.image, img)
    }
  })
  
  return Array.from(deduped.values()).slice(0, 9)
})

/**
 * Review Management
 */
const reviews = computed(() => {
  const raw = safeArray<any>(b.value?.user_reviews)
  return raw
    .filter(r => cleanString(r.Description || r.text_original || r.text_translated))
    .slice(0, 6)
})

/**
 * SEO & Metadata
 */
const seoTitle = `${businessName.value} | ${category.value} in ${city.value}, ${state.value}`
const seoDescription = `Allstate Law Firm, P.C. provides professional ${category.value.toLowerCase()} services in ${city.value}. Located at ${address.value}. Fully accessible facilities.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image declarations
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
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    telephone: phone.value,
    geo: b.value?.latitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[0] : undefined,
      closes: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[1] : undefined
    })).filter(h => h.opens)
  })
])

/**
 * Interactive State
 */
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const errors = ref<Record<string, string>>({})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && isMenuOpen.value) {
      isMenuOpen.value = false
    }
  })
})

/**
 * Contact Form Logic
 */
const validateForm = () => {
  const newErrors: Record<string, string> = {}
  
  if (!contactForm.value.name.trim()) newErrors.name = 'Name is required'
  if (contactForm.value.name.length > 100) newErrors.name = 'Name too long'
  
  if (!contactForm.value.email.trim()) {
    newErrors.email = 'Email is required'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(contactForm.value.email)) {
    newErrors.email = 'Invalid email address'
  }
  
  if (!contactForm.value.message.trim()) newErrors.message = 'Message is required'
  if (contactForm.value.message.length > 2000) newErrors.message = 'Message too long'

  errors.value = newErrors
  return Object.keys(newErrors).length === 0
}

const handleContact = () => {
  if (contactForm.value.website) {
    // Silent honeypot rejection
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone || 'N/A'}\n\n` +
    `Message:\n${contactForm.value.message}`
  )

  const mailtoUrl = `mailto:${email.value || 'info@allstatelawfirm.com'}?subject=${subject}&body=${body}`
  
  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (e) {
    formStatus.value = 'error'
  }
}

/**
 * Navigation Helpers
 */
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

const closeMenu = () => {
  isMenuOpen.value = false
}

const mapsUrl = computed(() => {
  const query = encodeURIComponent(address.value || businessName.value)
  return `https://www.google.com/maps/search/?api=1&query=${query}`
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-blue-100 font-sans" 
       :style="{
         '--brand': '#1e3a8a',
         '--brand-dark': '#172554',
         '--brand-soft': '#eff6ff',
         '--brand-ink': '#1e3a8a'
       }">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md shadow-lg">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-(--brand-ink) hover:opacity-90 transition-opacity">
          {{ businessName }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${phone}`" color="blue" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-18 left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4">
        <nav class="flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu" class="text-lg font-medium text-slate-700 py-2 border-b border-slate-50">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${phone}`" block size="lg" class="bg-(--brand) text-white mt-4">
            Call {{ phone }}
          </UButton>
        </nav>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div class="relative z-10">
            <UBadge v-if="category" color="blue" variant="soft" class="mb-4 bg-(--brand-soft) text-(--brand-ink)">
              {{ category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 leading-tight text-balance mb-6">
              Professional Bankruptcy Legal Services in Peoria
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 text-pretty max-w-xl">
              {{ businessName }} specializes in helping clients navigate financial challenges with expert legal guidance and a commitment to accessible representation.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="`tel:${phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 font-bold shadow-md">
                Get a Free Consultation
              </UButton>
              <UButton :to="mapsUrl" target="_blank" variant="outline" size="xl" color="gray" class="h-14 px-8 border-slate-200">
                Get Directions
              </UButton>
            </div>
            <div v-if="rating" class="mt-8 flex items-center gap-3">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5" />
              </div>
              <span class="text-sm font-medium text-slate-600">
                {{ rating }} Rating ({{ reviewCount }} reviews)
              </span>
            </div>
          </div>

          <div class="relative">
            <div class="relative rounded-3xl overflow-hidden shadow-2xl aspect-4/3 bg-slate-100">
              <img 
                v-if="b?.thumbnail || galleryImages[0]?.image"
                :src="b?.thumbnail || galleryImages[0]?.image" 
                :alt="businessName"
                class="size-full object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              />
              <div v-else class="size-full bg-linear-to-br from-slate-100 to-slate-200 flex items-center justify-center p-12">
                <UIcon name="i-lucide-landmark" class="size-32 text-slate-300" />
              </div>
            </div>
            <!-- Accent Element -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden lg:block border border-slate-50">
              <div class="flex items-center gap-4">
                <div class="bg-blue-50 p-3 rounded-full">
                  <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand-ink)" />
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-900">Peoria Local Practice</div>
                  <div class="text-xs text-slate-500">Trusted Community Support</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 flex flex-wrap justify-center md:justify-between items-center gap-8 md:gap-4">
          <div v-for="opt in accessibilityOptions" :key="opt.name" class="flex items-center gap-3 text-slate-700">
            <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-500 shrink-0" />
            <span class="text-sm font-semibold tracking-wide uppercase">{{ opt.name }}</span>
          </div>
          <div v-if="city" class="flex items-center gap-3 text-slate-700">
            <UIcon name="i-lucide-map-pin" class="size-5 text-blue-500 shrink-0" />
            <span class="text-sm font-semibold tracking-wide uppercase">{{ city }}, {{ state }}</span>
          </div>
        </div>
      </section>

      <!-- About & Services -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20 items-center">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8">
                Your Local Peoria Bankruptcy Attorney
              </h2>
              <div class="prose prose-slate prose-lg max-w-none text-slate-600">
                <p class="mb-4">
                  Navigating bankruptcy can be a stressful and overwhelming process. At {{ businessName }}, we focus on providing the guidance you need to achieve financial stability.
                </p>
                <p>
                  As a dedicated <strong>{{ category }}</strong>, our practice is built on principles of accessibility and professional advocacy. Our office in Peoria is fully wheelchair accessible, ensuring that every client can meet with us comfortably and with dignity.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-2 gap-6">
                <div v-for="i in 2" :key="i" class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="bg-white size-10 rounded-lg flex items-center justify-center shadow-sm mb-4">
                    <UIcon :name="i === 1 ? 'i-lucide-scale' : 'i-lucide-user-check'" class="size-5 text-(--brand-ink)" />
                  </div>
                  <h3 class="font-bold text-slate-900 mb-2">
                    {{ i === 1 ? 'Legal Expertise' : 'Client Focused' }}
                  </h3>
                  <p class="text-sm text-slate-500">
                    {{ i === 1 ? 'Deep understanding of Arizona bankruptcy law.' : 'Personalized attention to your unique situation.' }}
                  </p>
                </div>
              </div>
            </div>
            
            <div id="services" class="scroll-mt-24">
              <div class="bg-(--brand) rounded-3xl p-8 md:p-12 text-white">
                <h3 class="text-2xl font-bold mb-8 flex items-center gap-3">
                  <UIcon name="i-lucide-briefcase" class="size-6 text-blue-200" />
                  Legal Offerings
                </h3>
                <ul class="space-y-6">
                  <li v-for="item in ['Bankruptcy Filings', 'Legal Consultations', 'Debt Assessment', 'Asset Protection Guidance']" :key="item" class="flex items-start gap-4 pb-6 border-b border-white/10 last:border-0 last:pb-0">
                    <div class="mt-1 bg-white/20 p-1.5 rounded-full shrink-0">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <div>
                      <h4 class="font-bold text-lg mb-1">{{ item }}</h4>
                      <p class="text-blue-100 text-sm">Professional representation tailored to your financial needs.</p>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-slate-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-4">Our Office Location</h2>
            <p class="text-slate-500">View our professional practice in the heart of Peoria.</p>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="relative overflow-hidden rounded-2xl aspect-square group bg-slate-200"
                 :class="idx === 0 ? 'col-span-2 md:col-span-1 md:row-span-2 md:aspect-auto' : ''">
              <img 
                :src="img.image" 
                :alt="img.title || businessName"
                class="size-full object-cover transition-transform duration-500 group-hover:scale-105"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-4">Client Feedback</h2>
              <p class="text-slate-600 max-w-xl">We value transparency and the experiences shared by our clients in the Peoria community.</p>
            </div>
            <div v-if="rating" class="flex items-center gap-6 p-4 bg-slate-50 rounded-2xl border border-slate-100">
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900">{{ rating }}</div>
                <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">Rating</div>
              </div>
              <div class="w-px h-10 bg-slate-200"></div>
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900">{{ reviewCount }}</div>
                <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">Reviews</div>
              </div>
            </div>
          </div>

          <div v-if="reviews.length > 0" class="grid md:grid-cols-2 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="p-8 rounded-3xl bg-white border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="flex items-center justify-between mb-6">
                <div class="flex items-center gap-4">
                  <UAvatar 
                    :src="review.ProfilePicture" 
                    :alt="review.Name" 
                    :text="review.Name?.charAt(0)"
                    size="lg"
                    class="bg-slate-100"
                  />
                  <div>
                    <div class="font-bold text-slate-900">{{ review.Name }}</div>
                    <div class="text-xs text-slate-400">{{ review.published_at ? new Date(review.published_at).toLocaleDateString() : review.When }}</div>
                  </div>
                </div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= (review.Rating || 5) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-4" />
                </div>
              </div>
              <p class="text-slate-600 italic line-clamp-4 text-pretty">
                "{{ cleanString(review.Description || review.text_original || review.text_translated) }}"
              </p>
            </div>
          </div>
          <div v-else class="text-center py-12 bg-slate-50 rounded-3xl">
            <p class="text-slate-500">Our clients consistently trust us for bankruptcy legal support.</p>
          </div>
        </div>
      </section>

      <!-- Mid CTA -->
      <section class="py-20 bg-(--brand)">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <h2 class="text-3xl md:text-5xl font-bold text-white mb-8">Ready to move forward?</h2>
          <p class="text-xl text-blue-100 mb-10 text-pretty">
            Take the first step toward financial relief. We're here to help you understand your options under bankruptcy law.
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton :to="`tel:${phone}`" size="xl" class="bg-white text-(--brand-ink) hover:bg-blue-50 px-10 h-16 font-bold shadow-xl">
              Call (602) 218-8474
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold text-slate-900 mb-8">Contact & Visit Us</h2>
            
            <div class="space-y-10">
              <!-- Info Cards -->
              <div class="grid sm:grid-cols-2 gap-6">
                <div class="p-6 rounded-2xl bg-slate-50">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) mb-4" />
                  <div class="text-sm font-bold uppercase text-slate-400 mb-1">Phone</div>
                  <a :href="`tel:${phone}`" class="text-lg font-bold text-slate-900 hover:text-(--brand-ink)">{{ phone }}</a>
                </div>
                <div class="p-6 rounded-2xl bg-slate-50">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) mb-4" />
                  <div class="text-sm font-bold uppercase text-slate-400 mb-1">Office</div>
                  <div class="text-slate-900 font-bold leading-tight">{{ address }}</div>
                </div>
              </div>

              <!-- Opening Hours -->
              <div>
                <h3 class="text-xl font-bold text-slate-900 mb-6 flex items-center gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-slate-400" />
                  Practice Hours
                </h3>
                <div class="bg-slate-50 rounded-2xl p-6 border border-slate-100">
                  <div v-for="(hours, day) in b?.open_hours" :key="day" 
                       class="flex justify-between py-3 border-b border-slate-200 last:border-0"
                       :class="{'text-(--brand-ink) font-bold': day === today}">
                    <span class="text-sm">{{ day }}</span>
                    <span class="text-sm">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Contact Form / Map -->
          <div class="flex flex-col gap-10">
            <div class="bg-white border border-slate-100 rounded-3xl p-8 shadow-xl">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8">This form opens your email app with your message ready to send.</p>
              
              <form @submit.prevent="handleContact" class="space-y-5">
                <!-- Honeypot -->
                <input v-model="contactForm.website" type="text" name="website" class="hidden" tabindex="-1" aria-hidden="true" autocomplete="off" />
                
                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name *</label>
                    <input 
                      v-model="contactForm.name" 
                      id="name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all outline-hidden"
                      :aria-invalid="!!errors.name"
                      :aria-describedby="errors.name ? 'name-error' : undefined"
                    />
                    <p v-if="errors.name" id="name-error" class="text-xs text-red-500 mt-1" aria-live="polite">{{ errors.name }}</p>
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address *</label>
                    <input 
                      v-model="contactForm.email" 
                      id="email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all outline-hidden"
                      :aria-invalid="!!errors.email"
                      :aria-describedby="errors.email ? 'email-error' : undefined"
                    />
                    <p v-if="errors.email" id="email-error" class="text-xs text-red-500 mt-1" aria-live="polite">{{ errors.email }}</p>
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-slate-700 mb-2">Your Message *</label>
                  <textarea 
                    v-model="contactForm.message" 
                    id="message" 
                    rows="4" 
                    required 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all outline-hidden resize-none"
                    :aria-invalid="!!errors.message"
                    :aria-describedby="errors.message ? 'message-error' : undefined"
                  ></textarea>
                  <p v-if="errors.message" id="message-error" class="text-xs text-red-500 mt-1" aria-live="polite">{{ errors.message }}</p>
                </div>

                <UButton 
                  type="submit" 
                  size="xl" 
                  block 
                  :disabled="formStatus === 'sending'"
                  class="bg-(--brand) text-white h-14 font-bold shadow-lg"
                >
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin mr-2" />
                  {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                </UButton>

                <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 rounded-xl text-emerald-800 text-sm font-medium animate-pulse" aria-live="polite">
                  Your email app should have opened. If it did not, contact us directly at {{ email || phone }}.
                </div>
              </form>
            </div>

            <!-- Map fallback -->
            <div v-if="b?.latitude" class="rounded-3xl overflow-hidden shadow-lg border border-slate-100 aspect-video bg-slate-50">
              <iframe
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_BY_ACTUAL_IF_PROVIDED_BUT_COORD_FALLBACK_BELOW&q=${latitude},${longitude}`"
                v-if="false" 
              ></iframe>
              <div class="size-full flex flex-col items-center justify-center p-8 text-center">
                <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4" />
                <p class="text-slate-900 font-bold mb-4">{{ address }}</p>
                <UButton :to="mapsUrl" target="_blank" color="gray" variant="solid" class="bg-white border shadow-sm">
                  View on Google Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section v-if="accessibilityOptions.length > 0" class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-slate-900 text-center mb-16">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-100 overflow-hidden">
              <summary class="list-none p-6 font-bold text-slate-900 cursor-pointer flex justify-between items-center group-open:bg-slate-50 transition-colors">
                Is your office wheelchair accessible?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 text-slate-600 border-t border-slate-100">
                Yes, our office is fully wheelchair accessible. This includes a wheelchair accessible entrance, parking lot, and restroom facilities to ensure all clients can visit us comfortably.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-100 overflow-hidden">
              <summary class="list-none p-6 font-bold text-slate-900 cursor-pointer flex justify-between items-center group-open:bg-slate-50 transition-colors">
                What are your opening hours on Saturdays?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 text-slate-600 border-t border-slate-100">
                Our Peoria office is open on Saturdays from 9 AM to 2 PM to accommodate our clients' busy schedules.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-100 overflow-hidden">
              <summary class="list-none p-6 font-bold text-slate-900 cursor-pointer flex justify-between items-center group-open:bg-slate-50 transition-colors">
                Do you provide bankruptcy legal services?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 text-slate-600 border-t border-slate-100">
                Yes, {{ businessName }} is a professional {{ category }} practice specializing in legal support for bankruptcy filings and related financial matters.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-3 gap-12 border-b border-slate-800 pb-16 mb-12">
        <div>
          <div class="text-white font-bold text-xl mb-6">{{ businessName }}</div>
          <p class="text-sm leading-relaxed mb-6">
            Providing professional bankruptcy legal representation in Peoria, Arizona. Dedicated to helping clients navigate financial challenges with dignity and expertise.
          </p>
          <div class="flex gap-4">
            <UButton :to="mapsUrl" target="_blank" color="gray" variant="ghost" icon="i-lucide-map-pin" />
            <UButton :to="`tel:${phone}`" color="gray" variant="ghost" icon="i-lucide-phone" />
          </div>
        </div>
        <div>
          <h4 class="text-white font-bold mb-6">Navigation</h4>
          <ul class="space-y-4 text-sm">
            <li v-for="link in navLinks" :key="link.href">
              <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
            </li>
          </ul>
        </div>
        <div>
          <h4 class="text-white font-bold mb-6">Location</h4>
          <p class="text-sm mb-4">{{ address }}</p>
          <p class="text-sm mb-2">Phone: {{ phone }}</p>
          <p class="text-xs text-slate-500 mt-6">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
        </div>
      </div>
      <div class="max-w-7xl mx-auto px-4 text-center text-xs tracking-widest uppercase text-slate-600">
        {{ category }} &middot; Peoria, AZ &middot; {{ state }}
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 p-4 flex gap-3 z-50 pb-[env(safe-area-inset-bottom,16px)] shadow-2xl">
      <UButton :to="`tel:${phone}`" block size="lg" class="grow bg-(--brand) text-white font-bold h-14">
        Call Now
      </UButton>
      <UButton :to="mapsUrl" target="_blank" block size="lg" variant="outline" color="gray" class="grow font-bold h-14 border-slate-200">
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Nuxt 4 Tailwind 4 Hybrid Styling */
@layer base {
  :root {
    --brand: #1e3a8a;
    --brand-dark: #172554;
    --brand-soft: #eff6ff;
    --brand-ink: #1e3a8a;
  }
}

.scroll-smooth {
  scroll-behavior: smooth;
}

/* Ensure no horizontal overflow */
body {
  overflow-x: hidden;
  width: 100%;
}
</style>
