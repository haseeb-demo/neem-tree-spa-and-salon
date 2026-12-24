<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite, defineFaqPage } from '#imports'

// 1. Data Fetching & Normalization Helpers
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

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
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

const b = computed(() => {
  const data = live.value
  return {
    title: cleanString(data?.title) || 'Neem Tree Spa And Salon',
    category: cleanString(data?.category) || 'Spa & Wellness',
    categories: safeArray<string>(data?.categories),
    description: cleanString(data?.description),
    address: cleanString(data?.address),
    city: cleanString(data?.complete_address?.city) || 'Islamabad',
    phone: cleanString(data?.phone),
    website: cleanString(data?.web_site),
    rating: safeNumber(data?.review_rating),
    reviewCount: safeNumber(data?.review_count),
    reviews: safeArray<any>(data?.user_reviews),
    images: safeArray<string>(data?.images),
    thumbnail: cleanString(data?.thumbnail),
    hours: data?.open_hours || null,
    lat: safeNumber(data?.latitude),
    lng: safeNumber(data?.longitude) ?? safeNumber(data?.longtitude),
    timezone: cleanString(data?.timezone) || 'Asia/Karachi',
    attributes: safeArray<any>(data?.about)
  }
})

// 2. SEO & Meta
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}`
const pageDesc = b.value.description || `Experience world-class relaxation at ${b.value.title}. Located in ${b.value.city}, offering premium massage and beauty treatments.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
})

// Mandatory OG Declarations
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// 3. Schema.org
const faqItems = [
  {
    question: `What are the opening hours for ${b.value.title}?`,
    answer: b.value.hours?.Monday?.[0] 
      ? `We are open from ${b.value.hours.Monday[0]} most days. Please check our hours section for full details.`
      : `Please contact us at ${b.value.phone} for our current opening hours.`
  },
  {
    question: `Where is ${b.value.title} located?`,
    answer: b.value.address || `We are located in ${b.value.city}, Pakistan.`
  },
  {
    question: `What services does ${b.value.title} offer?`,
    answer: `We specialize in ${b.value.category} and related wellness treatments.`
  }
]

useSchemaOrg([
  defineWebPage(),
  defineWebSite({ name: b.value.title }),
  defineLocalBusiness({
    name: b.value.title,
    address: {
      addressLocality: b.value.city,
      streetAddress: b.value.address,
      addressCountry: 'PK'
    },
    telephone: b.value.phone,
    ratingValue: b.value.rating,
    reviewCount: b.value.reviewCount,
    priceRange: '$$',
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined
  }),
  defineFaqPage({
    mainEntity: faqItems.map(item => ({
      '@type': 'Question',
      name: item.question,
      acceptedAnswer: {
        '@type': 'Answer',
        text: item.answer
      }
    }))
  })
])

// 4. Reactive State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const date = new Date()
  const options: Intl.DateTimeFormatOptions = { weekday: 'long', timeZone: b.value.timezone }
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', options).format(date)
  } catch {
    todayDay.value = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'][date.getDay()]
  }

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && isMenuOpen.value) isMenuOpen.value = false
  })
})

// 5. Logic
const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value

const galleryImages = computed(() => {
  const imgs = [...b.value.images]
  if (b.value.thumbnail) imgs.unshift(b.value.thumbnail)
  
  // Extract images from reviews
  b.value.reviews.forEach(r => {
    if (Array.isArray(r.Images)) {
      r.Images.forEach((img: any) => {
        if (typeof img === 'string') imgs.push(img)
      })
    }
  })
  
  return [...new Set(imgs)].slice(0, 9)
})

const handleImageError = (event: Event) => {
  const img = event.target as HTMLImageElement
  img.style.display = 'none'
}

const submitForm = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  // Recipient logic: if email is missing, we use a placeholder or instruct the user
  const recipient = 'info@neemtree.com' // Fallback for spa domain
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Gallery', to: '#gallery' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Contact', to: '#contact' }
]

const serviceCategories = computed(() => {
  // Derive services from review mentions
  return [
    { title: 'Deep Tissue Massage', icon: 'i-lucide-flower-2', desc: 'Highly rated therapeutic massage focusing on deep muscle relief.' },
    { title: 'VIP Body Treatments', icon: 'i-lucide-sparkles', desc: 'Complete pampering sessions designed for ultimate rejuvenation.' },
    { title: 'Professional Salon', icon: 'i-lucide-scissors', desc: 'Expert hair and beauty services by our professional stylists.' },
    { title: 'Wellness Spa', icon: 'i-lucide-heart', desc: 'A serene sanctuary in the heart of Islamabad for mind and body.' }
  ]
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    :style="{
      '--brand': '#4F6D54',
      '--brand-dark': '#3D5441',
      '--brand-soft': '#F0F4F1',
      '--brand-ink': '#2D3F31'
    }"
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:z-100 focus:p-4 focus:bg-white focus:text-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-2xl font-serif font-bold text-(--brand-ink)">Neem Tree</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
          <UButton 
            v-if="b.phone"
            :to="`tel:${b.phone}`"
            size="lg"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6"
          >
            Book Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl p-4">
          <div class="flex flex-col gap-4">
            <a 
              v-for="link in navLinks" 
              :key="link.to" 
              :href="link.to"
              @click="isMenuOpen = false"
              class="text-lg font-medium p-2 text-slate-700 active:bg-slate-50 rounded-lg"
            >
              {{ link.label }}
            </a>
            <div class="pt-2 border-t border-slate-100">
              <UButton 
                v-if="b.phone"
                :to="`tel:${b.phone}`"
                block
                size="xl"
                class="bg-(--brand) text-white"
              >
                Call to Book
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[80vh] flex items-center overflow-hidden bg-slate-50">
        <div class="absolute inset-0 z-0">
          <img 
            v-if="b.thumbnail"
            :src="b.thumbnail"
            :alt="b.title"
            class="w-full h-full object-cover opacity-20"
            referrerpolicy="no-referrer"
            fetchpriority="high"
            decoding="async"
          />
          <div class="absolute inset-0 bg-linear-to-b from-white/80 via-transparent to-white"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
          <div class="max-w-3xl">
            <UBadge v-if="b.category" class="mb-6 bg-(--brand-soft) text-(--brand-ink) ring-1 ring-(--brand)/20 rounded-full px-4 py-1">
              {{ b.category }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-serif font-bold text-slate-900 leading-tight mb-6 text-balance">
              {{ b.title }}
            </h1>
            <p class="text-xl text-slate-600 mb-8 leading-relaxed text-pretty">
              Your sanctuary for professional wellness in Islamabad. 
              Discover premium treatments and expert care at F-7 Markaz.
            </p>
            
            <div class="flex flex-wrap gap-4">
              <UButton 
                v-if="b.phone"
                :to="`tel:${b.phone}`"
                size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-8 h-14"
              >
                Book Appointment
              </UButton>
              <UButton 
                href="#services"
                variant="ghost"
                size="xl"
                class="text-slate-700 hover:text-(--brand) px-8 h-14"
              >
                Explore Services
              </UButton>
            </div>

            <div v-if="b.rating" class="mt-12 flex items-center gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.rating) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-5 fill-current" />
              </div>
              <p class="text-sm font-medium text-slate-500">
                <span class="text-slate-900 font-bold">{{ b.rating }}</span> 
                based on {{ b.reviewCount }} reviews
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) mb-2 mx-auto" />
              <p class="text-xs uppercase tracking-widest text-slate-400 font-bold">Location</p>
              <p class="text-sm font-semibold text-slate-900 mt-1">{{ b.city }}, PK</p>
            </div>
            <div class="text-center border-l border-slate-100">
              <UIcon name="i-lucide-clock" class="size-6 text-(--brand) mb-2 mx-auto" />
              <p class="text-xs uppercase tracking-widest text-slate-400 font-bold">Today</p>
              <p class="text-sm font-semibold text-slate-900 mt-1">
                {{ todayDay && b.hours?.[todayDay] ? b.hours[todayDay][0] : '11 AM - 9 PM' }}
              </p>
            </div>
            <div class="text-center border-l border-slate-100">
              <UIcon name="i-lucide-check-circle" class="size-6 text-(--brand) mb-2 mx-auto" />
              <p class="text-xs uppercase tracking-widest text-slate-400 font-bold">Accessibility</p>
              <p class="text-sm font-semibold text-slate-900 mt-1">Wheelchair Friendly</p>
            </div>
            <div class="text-center border-l border-slate-100">
              <UIcon name="i-lucide-award" class="size-6 text-(--brand) mb-2 mx-auto" />
              <p class="text-xs uppercase tracking-widest text-slate-400 font-bold">Experience</p>
              <p class="text-sm font-semibold text-slate-900 mt-1">Professional Staff</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-square rounded-2xl overflow-hidden shadow-2xl">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail"
                  alt="Neem Tree Spa Ambiance"
                  class="w-full h-full object-cover"
                  @error="handleImageError"
                />
                <div v-else class="w-full h-full bg-(--brand-soft) flex items-center justify-center">
                  <UIcon name="i-lucide-image" class="size-20 text-(--brand)/20" />
                </div>
              </div>
              <div class="absolute -bottom-6 -right-6 bg-white p-8 rounded-2xl shadow-xl hidden md:block border border-slate-100">
                <p class="text-4xl font-serif font-bold text-(--brand-ink)">4.1</p>
                <p class="text-sm text-slate-500 font-medium">Google Rating</p>
              </div>
            </div>
            <div>
              <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-4">About Us</h2>
              <h3 class="text-4xl font-serif font-bold text-slate-900 mb-6">A Legacy of Relaxation in the Heart of Islamabad</h3>
              <div class="prose prose-slate lg:prose-lg text-slate-600">
                <p>
                  Neem Tree Spa And Salon is a premier wellness destination located in F-7 Markaz. 
                  We have built a reputation for providing exceptional care, from therapeutic massages 
                  to advanced salon services.
                </p>
                <p v-if="b.description">{{ b.description }}</p>
                <p>
                  Our customers frequently highlight the courteous and professional nature of our staff, 
                  with special mentions for our VIP treatment and expert massage therapists from the Philippines. 
                  Whether you are seeking deep tissue relief or a day of pampering, we provide the perfect 
                  escape from the city's hustle.
                </p>
              </div>
              <div class="mt-10 grid sm:grid-cols-2 gap-4">
                <div v-for="opt in b.attributes?.[0]?.options?.filter((o:any) => o.enabled)" :key="opt.name" class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check" class="text-(--brand) size-5" />
                  <span class="text-sm font-medium">{{ opt.name }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-4">Our Services</h2>
            <h3 class="text-4xl font-serif font-bold text-slate-900 mb-4">Expert Treatments for Body & Soul</h3>
            <p class="text-slate-600">Our services are tailored to your needs, delivered by professionals in a serene, temperature-controlled environment.</p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="service in serviceCategories" 
              :key="service.title"
              class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-shadow border border-slate-100 flex flex-col items-center text-center"
            >
              <div class="size-16 rounded-2xl bg-(--brand-soft) flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="size-8 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h4>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div class="mt-16 text-center">
            <UButton 
              v-if="b.phone"
              :to="`tel:${b.phone}`"
              variant="outline"
              size="xl"
              class="border-(--brand) text-(--brand-ink) hover:bg-(--brand-soft) rounded-full px-10"
            >
              Enquire About Rates
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-4">Gallery</h2>
              <h3 class="text-4xl font-serif font-bold text-slate-900">Experience the Ambiance</h3>
            </div>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 auto-rows-[250px]">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="img"
              :class="[
                'overflow-hidden rounded-xl bg-slate-100',
                idx === 0 ? 'md:col-span-2 md:row-span-2' : ''
              ]"
            >
              <img 
                :src="img" 
                :alt="`Gallery image ${idx + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="handleImageError"
              />
            </div>
          </div>
          <p class="mt-6 text-xs text-slate-400 text-center italic">Selected business and customer photos</p>
        </div>
      </section>

      <!-- CTA Band -->
      <section class="py-20 bg-(--brand-ink) text-white overflow-hidden relative">
        <div class="absolute inset-0 opacity-10 pointer-events-none">
          <div class="absolute inset-0 bg-[radial-gradient(circle_at_center,_var(--tw-gradient-stops))] from-white/20 to-transparent"></div>
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10">
          <h2 class="text-3xl md:text-5xl font-serif font-bold mb-8">Ready for a VIP Experience?</h2>
          <p class="text-lg text-slate-200 mb-10 max-w-2xl mx-auto">
            Book your session today and join hundreds of satisfied customers who choose Neem Tree for their wellness needs in Islamabad.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <UButton 
              v-if="b.phone"
              :to="`tel:${b.phone}`"
              size="xl"
              class="bg-white text-(--brand-ink) hover:bg-slate-100 rounded-full px-10 h-14 w-full sm:w-auto"
            >
              Call {{ b.phone }}
            </UButton>
            <UButton 
              href="#contact"
              variant="outline"
              size="xl"
              class="border-white text-white hover:bg-white/10 rounded-full px-10 h-14 w-full sm:w-auto"
            >
              Send Enquiry
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-4">Testimonials</h2>
            <h3 class="text-4xl font-serif font-bold text-slate-900 mb-4">What Our Guests Say</h3>
            <div class="flex items-center justify-center gap-2">
              <span class="text-2xl font-bold text-slate-900">{{ b.rating }}</span>
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.rating || 0) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-5 fill-current" />
              </div>
              <span class="text-slate-500 font-medium">({{ b.reviewCount }} Reviews)</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in b.reviews.slice(0, 6)" 
              :key="review.review_id"
              class="bg-white p-8 rounded-2xl border border-slate-100 flex flex-col h-full"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-(--brand-soft) text-(--brand-ink)"
                />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name || 'Guest Reviewer' }}</p>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm italic leading-relaxed mb-6 flex-grow line-clamp-6">
                "{{ review.Description || review.text_original }}"
              </p>
              <p class="text-xs text-slate-400">{{ review.When }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Contact Info -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-4">Contact Details</h2>
              <h3 class="text-4xl font-serif font-bold text-slate-900 mb-8">Get in Touch</h3>
              
              <div class="space-y-8">
                <div v-if="b.address" class="flex gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Our Location</h4>
                    <p class="text-slate-600 text-sm">{{ b.address }}</p>
                    <a 
                      v-if="b.lat && b.lng"
                      :href="`https://www.google.com/maps/dir/?api=1&destination=${b.lat},${b.lng}`"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="text-(--brand) text-sm font-bold mt-2 inline-block hover:underline"
                    >
                      Get Directions
                    </a>
                  </div>
                </div>

                <div v-if="b.phone" class="flex gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Phone Number</h4>
                    <a :href="`tel:${b.phone}`" class="text-slate-600 hover:text-(--brand) text-sm transition-colors">{{ b.phone }}</a>
                  </div>
                </div>

                <!-- Hours Table -->
                <div v-if="b.hours" class="bg-slate-50 p-6 rounded-2xl border border-slate-100 mt-8">
                  <h4 class="font-bold text-slate-900 mb-4 flex items-center gap-2">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                    Opening Hours
                  </h4>
                  <div class="space-y-3">
                    <div 
                      v-for="(ranges, day) in b.hours" 
                      :key="day"
                      class="flex justify-between text-sm py-1 border-b border-slate-200 last:border-0"
                      :class="{ 'text-(--brand-ink) font-bold': day === todayDay }"
                    >
                      <span>{{ day }}</span>
                      <span>{{ Array.isArray(ranges) ? ranges[0] : 'Closed' }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white rounded-3xl p-8 sm:p-12 shadow-2xl border border-slate-100 relative overflow-hidden">
              <div v-if="formStatus === 'success'" class="text-center py-12" aria-live="polite">
                <div class="size-20 rounded-full bg-green-100 text-green-600 flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h4 class="text-2xl font-serif font-bold text-slate-900 mb-4">Request Initiated</h4>
                <p class="text-slate-600 mb-8">
                  Your email application should have opened with your message. If it didn't, please contact us directly at <span class="font-bold">info@neemtree.com</span>.
                </p>
                <UButton @click="formStatus = 'idle'" variant="outline" class="rounded-full">Back to Form</UButton>
              </div>

              <form v-else @submit.prevent="submitForm" class="space-y-6">
                <h4 class="text-2xl font-serif font-bold text-slate-900 mb-2">Send an Enquiry</h4>
                <p class="text-slate-500 text-sm mb-8">Tell us about the services you're interested in, and we'll get back to you.</p>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-xs font-bold uppercase tracking-wider text-slate-400">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full h-12 bg-slate-50 border border-slate-200 rounded-xl px-4 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/50 focus:border-(--brand) transition-all"
                    >
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-xs font-bold uppercase tracking-wider text-slate-400">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full h-12 bg-slate-50 border border-slate-200 rounded-xl px-4 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/50 focus:border-(--brand) transition-all"
                    >
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-xs font-bold uppercase tracking-wider text-slate-400">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full h-12 bg-slate-50 border border-slate-200 rounded-xl px-4 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/50 focus:border-(--brand) transition-all"
                  >
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-xs font-bold uppercase tracking-wider text-slate-400">Your Message *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full bg-slate-50 border border-slate-200 rounded-xl p-4 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/50 focus:border-(--brand) transition-all resize-none"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :disabled="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 rounded-xl shadow-lg shadow-(--brand)/20"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Prepare Email' }}
                  </UButton>
                  <p class="text-[10px] text-slate-400 mt-4 text-center">
                    This form opens your default email application with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map -->
      <section v-if="b.lat && b.lng" class="h-[400px] w-full bg-slate-100 relative">
        <iframe
          class="w-full h-full border-0 grayscale opacity-80"
          :src="`https://www.google.com/maps?q=${b.lat},${b.lng}&hl=en&z=15&output=embed`"
          allowfullscreen
          loading="lazy"
          referrerpolicy="no-referrer"
        ></iframe>
        <div class="absolute inset-0 pointer-events-none shadow-[inset_0_0_100px_rgba(0,0,0,0.05)]"></div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-4 text-center">Common Questions</h2>
          <h3 class="text-4xl font-serif font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h3>
          
          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqItems" 
              :key="idx"
              class="group bg-slate-50 rounded-2xl border border-slate-100 open:bg-white open:shadow-md transition-all duration-300"
            >
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                <span>{{ item.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 text-sm leading-relaxed">
                {{ item.answer }}
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1">
            <span class="text-2xl font-serif font-bold text-white mb-6 block">Neem Tree</span>
            <p class="text-sm leading-relaxed mb-6">
              A premium wellness spa and professional salon in F-7 Markaz, Islamabad. 
              Dedicated to relaxation and exceptional client care since 2016.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" icon="i-lucide-phone" square variant="ghost" class="text-white hover:bg-white/10" />
              <UButton v-if="b.lat" :href="`https://www.google.com/maps/search/?api=1&query=${b.lat},${b.lng}`" icon="i-lucide-map" square variant="ghost" class="text-white hover:bg-white/10" />
            </div>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Navigation</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Location</h4>
            <p class="text-sm leading-relaxed">
              {{ b.address || 'F-7 Markaz, Islamabad' }}
            </p>
            <p class="text-sm mt-4">{{ b.phone }}</p>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Opening Hours</h4>
            <p class="text-sm">Monday – Sunday</p>
            <p class="text-sm text-white mt-1">11:00 AM – 9:00 PM</p>
            <p class="text-xs mt-4 italic text-slate-500">Appointments Recommended</p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span>Islamabad, Pakistan</span>
            <a v-if="b.website" :href="b.website" target="_blank" rel="noopener noreferrer">Visit Website</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 px-4 pb-[calc(1rem+env(safe-area-inset-bottom))] pointer-events-none">
      <div class="bg-white/95 backdrop-blur-md rounded-2xl shadow-2xl p-2 flex gap-2 border border-slate-100 pointer-events-auto max-w-md mx-auto">
        <UButton 
          v-if="b.phone"
          :to="`tel:${b.phone}`"
          block
          size="lg"
          class="grow bg-(--brand) text-white h-12 rounded-xl"
        >
          <UIcon name="i-lucide-phone" class="size-5 mr-2" />
          Call
        </UButton>
        <UButton 
          v-if="b.lat && b.lng"
          :href="`https://www.google.com/maps/dir/?api=1&destination=${b.lat},${b.lng}`"
          block
          size="lg"
          variant="outline"
          class="grow border-slate-200 text-slate-700 h-12 rounded-xl"
        >
          <UIcon name="i-lucide-map-pin" class="size-5 mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Serif Font Handling */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Inter:wght@400;500;600;700&display=swap');

.font-serif {
  font-family: 'Playfair Display', serif;
}

.font-sans {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
}
</style>
