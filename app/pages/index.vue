<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Mandatory Open Graph Images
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

// Data fetching with safe default
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback to embedded data if fetch returns null
const b = computed(() => rawData.value || {
  longitude: 67.0080641,
  title: "Ziauddin College of Dentistry",
  categories: ["Dental school", "Dentist"],
  category: "Dental school",
  address: "4/B Shahrah-e-Ghalib Rd, Block 6 Clifton, Karachi, 75600, Pakistan",
  open_hours: {
    "Friday": ["9 AM–5 PM"],
    "Monday": ["9 AM–5 PM"],
    "Saturday": ["Closed"],
    "Sunday": ["Closed"],
    "Thursday": ["9 AM–5 PM"],
    "Tuesday": ["9 AM–5 PM"],
    "Wednesday": ["9 AM–5 PM"]
  },
  phone: "+92 21 35862937",
  review_count: 63,
  review_rating: 4.2,
  latitude: 24.8179019,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLc0kV6LQYzv48jwodHsqxaNY-kCgz3a58hF610nIVVAkbP5Sy-1yV1COUX-YA-1Vie9In3xMrzAu3KLD7QGbe1flU2eaujs39oZiLq4xeOgG-LR_5DOcXe6IriJWaMFlArnxY9u3spjv9GV=w408-h725-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Block 6 Clifton",
    street: "4/B Shahrah-e-Ghalib Rd",
    city: "Karachi",
    postal_code: "75600",
    country: "PK"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Alishba Gulraiz",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIKXooUnc0Cv2EQgTzb6U9X2z-1LLepggfiB1HBsXQYEK6l0w=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "One of the cheapest dental hospital with all services provided and good doctors",
      When: "11 months ago",
      published_at: "2026-01-02T19:37:03.028577Z"
    },
    {
      Name: "JM",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJwTq_Y-e4qTLFdGlgIlf8DP_FNX4gsauM_XkhLvm0H6CSWgg=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "The university has recently been upgrading at a fast pace. Academia is very strong. Student centered faculty. Offers good opportunities to practice well in VR labs, and on phantom heads before laying hands on patients.",
      When: "3 years ago",
      published_at: "2020-08-19T11:48:39.673688Z"
    }
  ]
})

// SEO & Head setup
const businessName = computed(() => b.value?.title || 'Ziauddin College of Dentistry')
const categoryName = computed(() => b.value?.category || 'Dental school')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  },
  title: `${businessName.value} | ${categoryName.value} in ${city.value}`
})

useSeoMeta({
  title: `${businessName.value} | ${categoryName.value} in ${city.value}`,
  description: `Discover ${businessName.value}, a leading ${categoryName.value.toLowerCase()} located in ${city.value}. Professional dental education, clinical training, and patient care.`,
  ogTitle: `${businessName.value} | ${categoryName.value}`,
  ogDescription: `Explore programs, patient care, and clinical facilities at ${businessName.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value}`,
  twitterDescription: `Leading ${categoryName.value.toLowerCase()} in ${city.value}.`
})

// Schema.org
useSchemaOrg([
  defineWebPage({
    name: businessName.value
  }),
  defineLocalBusiness({
    name: businessName.value,
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || ''
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.8179019,
      longitude: b.value?.longitude || 67.0080641
    }
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)

// Active Day Calculation
const todayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  if (b.value?.timezone) {
    try {
      const options = { timeZone: b.value.timezone, weekday: 'long' as const }
      todayName.value = new Intl.DateTimeFormat('en-US', options).format(d)
    } catch {
      todayName.value = days[d.getDay()]
    }
  } else {
    todayName.value = days[d.getDay()]
  }
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function handleContactSubmit() {
  if (form.value.website.trim() !== '') {
    // Honeypot triggered silently
    formStatus.value = 'success'
    formFeedback.value = 'Your message has been prepared.'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill out all required fields.'
    return
  }

  if (email.length > 254 || !email.includes('@')) {
    formStatus.value = 'error'
    formFeedback.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = 'info@ziauddindentistry.edu.pk' // fallback business contact email
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone.trim() || 'N/A'}\n\nMessage:\n${message}`)

  try {
    window.location.href = `mailto:${recipientEmail}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
    formFeedback.value = `Your email app should have opened. If it did not, contact us directly at ${recipientEmail}.`
  } catch {
    formStatus.value = 'error'
    formFeedback.value = `Could not open email app. Please contact us directly at ${recipientEmail}.`
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900 shadow-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand) font-bold text-xl transition-transform group-hover:scale-105">
            ZD
          </div>
          <div class="flex flex-col">
            <span class="font-semibold text-lg text-neutral-900 tracking-tight leading-none">
              {{ b?.title || 'Ziauddin College of Dentistry' }}
            </span>
            <span class="text-xs text-neutral-500 mt-1 font-medium">
              {{ b?.category || 'Dental School & Hospital' }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-neutral-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-neutral-600 hover:text-(--brand) transition-colors">Services & Programs</a>
          <a href="#gallery" class="text-sm font-medium text-neutral-600 hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="text-sm font-medium text-neutral-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-neutral-600 hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="text-sm font-medium text-neutral-600 hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium text-(--brand) bg-(--brand-soft) rounded-lg hover:bg-teal-100 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            {{ b.phone }}
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium text-white bg-(--brand) rounded-lg hover:bg-(--brand-dark) transition-colors shadow-xs">
            Enquire Now
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-lg text-neutral-600 hover:text-neutral-900 hover:bg-neutral-100 transition-colors"
          aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Services & Programs</a>
        <a @click="mobileMenuOpen = false" href="#gallery" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Gallery</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">FAQ</a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center px-4 py-2.5 text-sm font-medium text-(--brand) bg-(--brand-soft) rounded-lg">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call {{ b.phone }}
          </a>
          <a @click="mobileMenuOpen = false" href="#contact" class="flex items-center justify-center px-4 py-2.5 text-sm font-medium text-white bg-(--brand) rounded-lg">
            Enquire Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-neutral-900 text-white py-20 lg:py-32">
        <div class="absolute inset-0 opacity-20 bg-[radial-gradient(#2dd4bf_1px,transparent_1px)] [background-size:16px_16px]"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6">
              <div v-if="b?.category" class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-500/10 text-teal-400 text-xs font-semibold uppercase tracking-wider border border-teal-500/20">
                <UIcon name="i-lucide-graduation-cap" class="w-3.5 h-3.5" />
                {{ b.category }}
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-white text-balance leading-tight">
                {{ b?.title || 'Excellence in Dental Education & Care' }}
              </h1>
              
              <p class="text-lg text-neutral-300 text-pretty leading-relaxed max-w-2xl">
                Providing advanced academic programs, clinical patient care, and state-of-the-art dental training facilities in {{ b?.complete_address?.city || 'Karachi' }}.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 text-base font-semibold text-neutral-900 bg-teal-400 rounded-xl hover:bg-teal-300 transition-colors shadow-lg shadow-teal-500/20">
                  Enquire Today
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-6 py-3 text-base font-semibold text-white bg-neutral-800 rounded-xl hover:bg-neutral-700 transition-colors border border-neutral-700">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2 text-teal-400" />
                  Call Clinic
                </a>
              </div>

              <!-- Rating Badge -->
              <div v-if="b?.review_rating" class="pt-6 flex items-center gap-4 border-t border-neutral-800 mt-8">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <div class="text-sm text-neutral-300">
                  <strong class="text-white font-semibold">{{ b.review_rating }} / 5.0</strong> rating based on <span class="underline">{{ b.review_count || 0 }} patient and student reviews</span>
                </div>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-neutral-800 bg-neutral-800 aspect-4/3 lg:aspect-square">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="Ziauddin College of Dentistry facility" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center text-neutral-500 p-8 text-center">
                  <UIcon name="i-lucide-building-2" class="w-16 h-16 mb-4 text-teal-500/40" />
                  <p class="text-sm font-medium">Ziauddin College of Dentistry Campus & Facilities</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-neutral-50 border-b border-neutral-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 bg-white rounded-xl shadow-xs border border-neutral-100">
              <div class="inline-flex p-2 rounded-lg bg-teal-50 text-(--brand) mb-2">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
              </div>
              <h3 class="text-xs font-semibold text-neutral-500 uppercase tracking-wider">Location</h3>
              <p class="text-sm font-medium text-neutral-900 mt-1 truncate">{{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}</p>
            </div>

            <div class="p-4 bg-white rounded-xl shadow-xs border border-neutral-100">
              <div class="inline-flex p-2 rounded-lg bg-teal-50 text-(--brand) mb-2">
                <UIcon name="i-lucide-star" class="w-5 h-5" />
              </div>
              <h3 class="text-xs font-semibold text-neutral-500 uppercase tracking-wider">Google Rating</h3>
              <p class="text-sm font-medium text-neutral-900 mt-1">{{ b?.review_rating || 'N/A' }} Stars ({{ b?.review_count || 0 }} reviews)</p>
            </div>

            <div class="p-4 bg-white rounded-xl shadow-xs border border-neutral-100">
              <div class="inline-flex p-2 rounded-lg bg-teal-50 text-(--brand) mb-2">
                <UIcon name="i-lucide-accessibility" class="w-5 h-5" />
              </div>
              <h3 class="text-xs font-semibold text-neutral-500 uppercase tracking-wider">Accessibility</h3>
              <p class="text-sm font-medium text-neutral-900 mt-1">Wheelchair Accessible</p>
            </div>

            <div class="p-4 bg-white rounded-xl shadow-xs border border-neutral-100">
              <div class="inline-flex p-2 rounded-lg bg-teal-50 text-(--brand) mb-2">
                <UIcon name="i-lucide-clock" class="w-5 h-5" />
              </div>
              <h3 class="text-xs font-semibold text-neutral-500 uppercase tracking-wider">Today Status</h3>
              <p class="text-sm font-medium text-neutral-900 mt-1">
                {{ todayName && b?.open_hours?.[todayName] ? b.open_hours[todayName].join(', ') : 'Check schedule below' }}
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-info" class="w-3.5 h-3.5" />
                About Our Institution
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
                Committed to Academic Excellence & Clinical Precision
              </h2>
              
              <p class="text-base text-neutral-600 leading-relaxed">
                {{ b?.title || 'Ziauddin College of Dentistry' }} stands as a distinguished institution dedicated to training future dental professionals and delivering top-tier oral healthcare services. Located in {{ b?.complete_address?.street || 'Karachi' }}, our facility blends rigorous academic training with hands-on clinical experience.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-teal-100 text-(--brand) mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Advanced Training & VR Labs</h3>
                    <p class="text-sm text-neutral-600">Equipped with modern dental technology, phantom head training stations, and dedicated clinical wards.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-teal-100 text-(--brand) mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Experienced Faculty</h3>
                    <p class="text-sm text-neutral-600">Learn and receive treatment under the supervision of leading specialists and dental surgeons.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-teal-100 text-(--brand) mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Comprehensive Patient Care</h3>
                    <p class="text-sm text-neutral-600">Affordable dental treatments and specialized oral care services for the community.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-(--brand-soft) rounded-3xl p-8 border border-teal-100 space-y-6">
                <h3 class="text-xl font-bold text-(--brand-ink)">Institutional Details</h3>
                
                <div class="space-y-4">
                  <div class="flex items-center justify-between pb-4 border-b border-teal-100/60">
                    <span class="text-sm font-medium text-neutral-600">Category</span>
                    <span class="text-sm font-semibold text-neutral-900">Dental School & Hospital</span>
                  </div>
                  <div class="flex items-center justify-between pb-4 border-b border-teal-100/60">
                    <span class="text-sm font-medium text-neutral-600">City / Region</span>
                    <span class="text-sm font-semibold text-neutral-900">{{ b?.complete_address?.city || 'Karachi' }}</span>
                  </div>
                  <div class="flex items-center justify-between pb-4 border-b border-teal-100/60">
                    <span class="text-sm font-medium text-neutral-600">Accessibility</span>
                    <span class="text-sm font-semibold text-neutral-900">Wheelchair Accessible</span>
                  </div>
                  <div class="flex items-center justify-between pb-4 border-b border-teal-100/60">
                    <span class="text-sm font-medium text-neutral-600">Contact Number</span>
                    <span class="text-sm font-semibold text-neutral-900">{{ b?.phone || 'Available' }}</span>
                  </div>
                </div>

                <div class="pt-2">
                  <a href="#contact" class="w-full flex items-center justify-center px-6 py-3 text-sm font-semibold text-white bg-(--brand) rounded-xl hover:bg-(--brand-dark) transition-colors shadow-xs">
                    Get in Touch with Admissions & Clinic
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-t border-b border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Academic & Clinical Offerings
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Comprehensive Dental Programs & Patient Services
            </h2>
            <p class="text-base text-neutral-600">
              As a premier dental college, we provide rigorous educational courses and full-scale dental treatments to patients.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-200 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center font-bold text-lg">
                  <UIcon name="i-lucide-graduation-cap" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900">Undergraduate & Graduate Education</h3>
                <p class="text-sm text-neutral-600 leading-relaxed">
                  Rigorous academic curriculum covering oral pathology, orthodontics, maxillo-facial surgery, and comprehensive dental sciences.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-neutral-100">
                <span class="text-xs font-semibold text-(--brand)">Academic Track</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-200 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center font-bold text-lg">
                  <UIcon name="i-lucide-stethoscope" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900">Clinical Patient Care</h3>
                <p class="text-sm text-neutral-600 leading-relaxed">
                  Affordable, high-quality dental treatments provided under expert supervision, including checkups, restorative care, and orthodontics.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-neutral-100">
                <span class="text-xs font-semibold text-(--brand)">Patient Services</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-200 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center font-bold text-lg">
                  <UIcon name="i-lucide-cpu" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900">Advanced Simulation Labs</h3>
                <p class="text-sm text-neutral-600 leading-relaxed">
                  State-of-the-art virtual reality (VR) simulation labs and phantom head stations for precision hands-on pre-clinical practice.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-neutral-100">
                <span class="text-xs font-semibold text-(--brand)">Modern Facilities</span>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="b?.thumbnail" id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Facility & Campus
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Glimpse Inside Our College
            </h2>
            <p class="text-base text-neutral-600">
              Explore our campus, clinical spaces, and learning environments.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div class="rounded-2xl overflow-hidden shadow-sm border border-neutral-200 bg-neutral-100 aspect-video">
              <img 
                :src="b.thumbnail" 
                alt="Ziauddin College of Dentistry facility view" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-teal-500/10 text-teal-400 text-xs font-semibold uppercase tracking-wider border border-teal-500/20">
                Why Choose Us
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white text-balance">
                A Reputed Name in Dental Education & Patient Care
              </h2>
              <p class="text-neutral-300 leading-relaxed text-pretty">
                Students and patients alike choose Ziauddin College of Dentistry for our strong academic foundations, clinical opportunities, and approachable faculty.
              </p>
              <div class="pt-4">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 text-sm font-semibold text-neutral-900 bg-teal-400 rounded-xl hover:bg-teal-300 transition-colors">
                  Contact Admissions
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="bg-neutral-800 p-6 rounded-2xl border border-neutral-700/60 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-teal-500/10 text-teal-400 flex items-center justify-center">
                  <UIcon name="i-lucide-award" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-semibold text-white">Strong Academic Standing</h3>
                <p class="text-sm text-neutral-300">Well-reputed dental institution recognized for robust curriculum and clinical training.</p>
              </div>

              <div class="bg-neutral-800 p-6 rounded-2xl border border-neutral-700/60 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-teal-500/10 text-teal-400 flex items-center justify-center">
                  <UIcon name="i-lucide-users" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-semibold text-white">Experienced Specialists</h3>
                <p class="text-sm text-neutral-300">Learn and receive care under leading oral & maxillofacial surgeons and expert faculty.</p>
              </div>

              <div class="bg-neutral-800 p-6 rounded-2xl border border-neutral-700/60 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-teal-500/10 text-teal-400 flex items-center justify-center">
                  <UIcon name="i-lucide-heart-handshake" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-semibold text-white">Affordable Healthcare</h3>
                <p class="text-sm text-neutral-300">Providing accessible, high-quality dental hospital services to the local community.</p>
              </div>

              <div class="bg-neutral-800 p-6 rounded-2xl border border-neutral-700/60 space-y-3">
                <div class="w-10 h-10 rounded-lg bg-teal-500/10 text-teal-400 flex items-center justify-center">
                  <UIcon name="i-lucide-accessibility" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-semibold text-white">Accessible Facilities</h3>
                <p class="text-sm text-neutral-300">Fully wheelchair accessible entrance and parking facilities for all visitors.</p>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-y border-teal-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-bold tracking-tight text-(--brand-ink)">
            Ready to Join Our Program or Book an Appointment?
          </h2>
          <p class="text-neutral-600 max-w-2xl mx-auto text-sm sm:text-base">
            Reach out to our administrative team or clinic desk for program admissions, course information, or patient appointments.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <a href="#contact" class="px-6 py-3 text-sm font-semibold text-white bg-(--brand) rounded-xl hover:bg-(--brand-dark) transition-colors shadow-xs">
              Send an Enquiry
            </a>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-6 py-3 text-sm font-semibold text-(--brand-ink) bg-white border border-teal-200 rounded-xl hover:bg-teal-50 transition-colors">
              Call {{ b.phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Selected Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Selected Reviews
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              What Patients & Students Say
            </h2>
            <p class="text-base text-neutral-600">
              Genuine feedback from Google reviews reflecting experiences at our college and clinic.
            </p>
          </div>

          <div v-if="b?.user_reviews && b.user_reviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(review, index) in b.user_reviews.slice(0, 6)" 
              :key="review.review_id || index"
              class="bg-neutral-50 p-8 rounded-2xl border border-neutral-200 flex flex-col justify-between shadow-2xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-400">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-neutral-500">{{ review.When || 'Recent' }}</span>
                </div>

                <p class="text-sm text-neutral-700 leading-relaxed italic">
                  "{{ review.Description || review.text_original || 'No text provided.' }}"
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-neutral-200 flex items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-teal-100 text-(--brand) font-bold flex items-center justify-center overflow-hidden">
                  <img v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name || 'Reviewer'" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <span v-else>{{ (review.Name || 'U').charAt(0) }}</span>
                </div>
                <div>
                  <h3 class="text-sm font-semibold text-neutral-900">{{ review.Name || 'Anonymous' }}</h3>
                  <span class="text-xs text-neutral-500">Google Reviewer</span>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center text-neutral-500 py-12">
            <p>No reviews available at the moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Schedule
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Opening Hours
            </h2>
            <p class="text-base text-neutral-600">
              Plan your visit according to our standard operating hours.
            </p>
          </div>

          <div v-if="b?.open_hours" class="bg-white rounded-2xl shadow-xs border border-neutral-200 overflow-hidden">
            <div 
              v-for="(times, day) in b.open_hours" 
              :key="day"
              class="flex items-center justify-between px-6 py-4 border-b border-neutral-100 last:border-none"
              :class="{ 'bg-teal-50/50 font-semibold text-(--brand-ink)': todayName === day }"
            >
              <span class="text-sm text-neutral-800 flex items-center gap-2">
                {{ day }}
                <span v-if="todayName === day" class="text-xs px-2 py-0.5 rounded-full bg-teal-100 text-(--brand)">Today</span>
              </span>
              <span class="text-sm text-neutral-600">
                {{ Array.isArray(times) ? times.join(', ') : times }}
              </span>
            </div>
          </div>
          <div v-else class="text-center text-neutral-500 py-8">
            <p>Operating hours information is currently unavailable.</p>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="b?.address" id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Location & Directions
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Visit Our Campus
            </h2>
            <p class="text-base text-neutral-600">
              Conveniently located in Clifton, Karachi with accessible entrance and parking.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            
            <div class="lg:col-span-5 bg-neutral-50 p-8 rounded-2xl border border-neutral-200 flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Contact & Address Details</h3>
                
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-100 text-(--brand) shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <strong class="block text-sm font-semibold text-neutral-900">Address</strong>
                    <span class="text-sm text-neutral-600">{{ b.address }}</span>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-100 text-(--brand) shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <strong class="block text-sm font-semibold text-neutral-900">Phone</strong>
                    <a :href="`tel:${b.phone}`" class="text-sm text-(--brand) hover:underline">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-100 text-(--brand) shrink-0 mt-1">
                    <UIcon name="i-lucide-accessibility" class="w-5 h-5" />
                  </div>
                  <div>
                    <strong class="block text-sm font-semibold text-neutral-900">Accessibility</strong>
                    <span class="text-sm text-neutral-600">Wheelchair accessible entrance and parking lot available.</span>
                  </div>
                </div>
              </div>

              <div>
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.address)}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full flex items-center justify-center px-4 py-3 text-sm font-semibold text-white bg-(--brand) rounded-xl hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-neutral-200 bg-neutral-100 min-h-[350px]">
              <iframe 
                v-if="b?.latitude && b?.longitude"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                width="100%" 
                height="100%" 
                style="border:0; min-height: 350px;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Ziauddin College of Dentistry Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-neutral-500 p-8 text-center">
                <p>Map coordinates unavailable.</p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              FAQ
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-neutral-600">
              Find quick answers regarding admissions, clinic visits, and services.
            </p>
          </div>

          <div class="space-y-4">
            
            <details class="bg-white rounded-2xl p-6 border border-neutral-200 shadow-xs group">
              <summary class="font-semibold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>Where is Ziauddin College of Dentistry located?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                We are located at {{ b?.address || '4/B Shahrah-e-Ghalib Rd, Block 6 Clifton, Karachi, 75600, Pakistan' }}.
              </p>
            </details>

            <details class="bg-white rounded-2xl p-6 border border-neutral-200 shadow-xs group">
              <summary class="font-semibold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                We operate Monday through Friday from 9 AM to 5 PM. We are closed on Saturdays and Sundays.
              </p>
            </details>

            <details class="bg-white rounded-2xl p-6 border border-neutral-200 shadow-xs group">
              <summary class="font-semibold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>How can I contact the clinic or admissions office?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                You can reach us by phone at {{ b?.phone || '+92 21 35862937' }} or by filling out the contact enquiry form on this page.
              </p>
            </details>

            <details class="bg-white rounded-2xl p-6 border border-neutral-200 shadow-xs group">
              <summary class="font-semibold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>Is the facility wheelchair accessible?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-neutral-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                Yes, we feature wheelchair accessible entrances and parking lots to accommodate all visitors comfortably.
              </p>
            </details>

          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                Get in Touch
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
                Send Us an Enquiry
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                Have questions about our dental programs, clinical treatments, or appointments? Send us a message and our team will get back to you.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-3 text-neutral-700">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 block">Phone</span>
                    <a :href="`tel:${b.phone}`" class="text-sm font-semibold text-neutral-900 hover:underline">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-neutral-700">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 block">Address</span>
                    <span class="text-sm font-semibold text-neutral-900">{{ b?.address || 'Clifton, Karachi' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-neutral-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="contact-name" 
                      v-model="form.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="John Doe"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="contact-email" 
                      v-model="form.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-neutral-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="contact-phone" 
                    v-model="form.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-neutral-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="How can we assist you with admissions or clinic services?"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full flex items-center justify-center px-6 py-3.5 text-base font-semibold text-white bg-(--brand) rounded-xl hover:bg-(--brand-dark) transition-colors shadow-xs min-h-[44px]"
                  >
                    Send Enquiry via Email App
                  </button>
                  <p class="text-xs text-neutral-500 mt-2 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <!-- Feedback -->
                <div v-if="formFeedback" aria-live="polite" class="p-4 rounded-xl text-sm" :class="{ 'bg-teal-50 text-(--brand-ink)': formStatus === 'success', 'bg-red-50 text-red-700': formStatus === 'error' }">
                  {{ formFeedback }}
                </div>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-lg bg-teal-500/10 text-teal-400 flex items-center justify-center font-bold">
                ZD
              </div>
              <span class="font-semibold text-white text-base">{{ b?.title || 'Ziauddin College of Dentistry' }}</span>
            </div>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Leading dental institution providing academic excellence and professional clinical healthcare in {{ b?.complete_address?.city || 'Karachi' }}.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services & Programs</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider">Contact Details</h3>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li v-if="b?.address">{{ b.address }}</li>
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider">Operating Hours</h3>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Monday – Friday: 9 AM – 5 PM<br />
              Saturday – Sunday: Closed
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Ziauddin College of Dentistry' }}. All rights reserved.</p>
          <p>Committed to oral health and professional dental education.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center justify-around gap-4">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 py-2.5 px-4 text-sm font-semibold text-(--brand) bg-(--brand-soft) rounded-xl">
        <UIcon name="i-lucide-phone" class="w-4 h-4" />
        Call Us
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-2.5 px-4 text-sm font-semibold text-white bg-(--brand) rounded-xl shadow-xs">
        <UIcon name="i-lucide-mail" class="w-4 h-4" />
        Enquire
      </a>
    </div>

  </div>
</template>
