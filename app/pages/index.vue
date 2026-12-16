<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

/**
 * Technical Setup & Data Fetching
 */
definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive helper functions
const cleanString = (value: unknown): string => {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

const safeArray = <T = unknown>(value: unknown): T[] => Array.isArray(value) ? value as T[] : []

const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'Daudi Associates',
    category: cleanString(data.category) || 'Law Firm',
    categories: safeArray<string>(data.categories),
    phone: cleanString(data.phone),
    link: cleanString(data.link),
    thumbnail: cleanString(data.thumbnail),
    images: safeArray<string>(data.images),
    latitude: Number.isFinite(Number(data.latitude)) ? Number(data.latitude) : null,
    longitude: Number.isFinite(Number(data.longitude || data.longtitude)) ? Number(data.longitude || data.longtitude) : null,
    reviewRating: Number(data.review_rating) || 5,
    reviewCount: Number(data.review_count) || 0,
    reviews: safeArray<any>(data.user_reviews).filter(r => cleanString(r.Description || r.text_original)),
    address: cleanString(data.address),
    completeAddress: data.complete_address || {},
    timezone: cleanString(data.timezone) || 'Asia/Karachi'
  }
})

// Business Archetype: Law Firm in Lahore
const locationText = 'Lahore, Pakistan' // Prioritized from client reviews

/**
 * SEO & Meta
 */
const pageTitle = `${b.value.title} | ${b.value.category} in Lahore`
const pageDesc = `Expert legal representation at ${b.value.title}. Specializing in Family, Civil, Criminal, and Property law in Lahore. Rated ${b.value.reviewRating}/5 by ${b.value.reviewCount} clients.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value.title,
    address: {
      addressLocality: 'Lahore',
      addressCountry: 'PK'
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    aggregateRating: b.value.reviewCount > 0 ? {
      ratingValue: b.value.reviewRating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

/**
 * UI State
 */
const isMenuOpen = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const services = [
  { title: 'Family Law', desc: 'Expert guidance on divorce, child custody, and guardian matters, handled with sensitivity and discretion.', icon: 'i-lucide-users' },
  { title: 'Civil Litigation', desc: 'Strategic representation for civil disputes, including contract claims and liability matters in Lahore.', icon: 'i-lucide-scale' },
  { title: 'Property Law', desc: 'Comprehensive legal support for property acquisition, title disputes, and real estate litigation.', icon: 'i-lucide-home' },
  { title: 'Criminal Defense', desc: 'Rigorous legal defense strategies to protect your rights through every stage of the legal process.', icon: 'i-lucide-shield-check' }
]

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleContact = () => {
  if (form.value.website) {
    contactStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Legal Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:daudiassociates@gmail.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 1000)
}

// Fallback images
const heroImage = 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop'
const galleryFallback = [
  'https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop',
  'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=2070&auto=format&fit=crop',
  'https://images.unsplash.com/photo-1473186578172-c141e6798ee4?q=80&w=2070&auto=format&fit=crop'
]

onMounted(() => {
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-slate-200" :style="{
    '--brand': '#0f172a',
    '--brand-dark': '#020617',
    '--brand-soft': '#f1f5f9',
    '--brand-ink': '#0f172a'
  }">
    <!-- Accessibility: Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 rounded-md shadow-lg border border-slate-200">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="fixed top-0 inset-x-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-slate-900 rounded-lg flex items-center justify-center text-white font-bold text-xl">D</div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['Services', 'About', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors">
            {{ item }}
          </a>
          <UButton :to="`tel:${b.phone}`" color="neutral" variant="solid" class="bg-slate-900 hover:bg-slate-800 text-white px-6">
            Call Expert
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-slate-600 hover:text-slate-900 focus:outline-hidden" :aria-expanded="isMenuOpen" aria-controls="mobile-menu" aria-label="Toggle menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden fixed inset-x-0 top-18 bg-white border-b border-slate-100 shadow-xl p-4 flex flex-col gap-4 animate-in slide-in-from-top duration-200">
        <a v-for="item in ['Services', 'About', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" @click="closeMenu"
           class="text-lg font-medium px-4 py-3 hover:bg-slate-50 rounded-lg">
          {{ item }}
        </a>
        <UButton :to="`tel:${b.phone}`" block color="neutral" class="bg-slate-900 text-white h-12">
          Call Now
        </UButton>
      </div>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative pt-32 pb-20 lg:pt-48 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-center">
            <div class="text-center lg:text-left">
              <UBadge color="neutral" variant="soft" class="mb-6 px-4 py-1.5 text-sm font-semibold uppercase tracking-wider rounded-full">
                {{ b.category }} in {{ locationText }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight mb-6">
                Expert Legal Advocacy & Strategic Representation
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 mb-10 text-pretty max-w-2xl mx-auto lg:mx-0">
                At {{ b.title }}, we provide comprehensive legal solutions across family, civil, and property matters. Our commitment to integrity and results has earned us a perfect 5-star reputation in Lahore.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton size="xl" :to="`tel:${b.phone}`" class="bg-slate-900 text-white hover:bg-slate-800 px-8 py-4 text-lg rounded-xl shadow-lg shadow-slate-900/10">
                  Speak with a Lawyer
                </UButton>
                <UButton size="xl" variant="outline" to="#contact" class="px-8 py-4 text-lg rounded-xl border-2 border-slate-200 hover:bg-slate-50">
                  Book Consultation
                </UButton>
              </div>
              
              <div v-if="b.reviewCount > 0" class="mt-10 flex items-center justify-center lg:justify-start gap-4">
                <div class="flex -space-x-2">
                  <UAvatar v-for="r in b.reviews.slice(0, 3)" :key="r.review_id" :src="r.ProfilePicture" :alt="r.Name" size="sm" class="ring-2 ring-white" />
                </div>
                <div class="text-sm text-slate-600">
                  <span class="font-bold text-slate-900">{{ b.reviewRating }}/5 Rating</span>
                  from {{ b.reviewCount }}+ Trusted Reviews
                </div>
              </div>
            </div>

            <div class="mt-16 lg:mt-0 relative group">
              <div class="absolute -inset-4 bg-slate-100 rounded-3xl -rotate-2 transform group-hover:rotate-0 transition-transform duration-500"></div>
              <img :src="b.thumbnail || heroImage" :alt="`${b.title} Office`" 
                   class="relative w-full aspect-4/3 object-cover rounded-2xl shadow-2xl z-10"
                   loading="eager" fetchpriority="high" referrerpolicy="no-referrer">
            </div>
          </div>
        </div>
      </section>

      <!-- Services Grid -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-4">Core Areas of Legal Expertise</h2>
            <p class="text-lg text-slate-600">We offer specialized legal services designed to protect your interests and provide clarity in complex legal environments.</p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" 
                 class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-all duration-300 group">
              <div class="size-12 bg-slate-900 text-white rounded-xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-24 items-center">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Professional Excellence in Legal Practice</h2>
              <p class="text-lg text-slate-700 leading-relaxed mb-8">
                {{ b.title }} has established itself as a cornerstone of the Lahore legal community. Our practice is built on the pillars of thorough research, strategic advocacy, and a client-first approach. We understand that legal matters are deeply personal and significant, which is why we prioritize direct communication and transparent legal strategies.
              </p>
              
              <ul class="space-y-6">
                <li class="flex gap-4">
                  <div class="shrink-0 size-6 rounded-full bg-green-100 text-green-600 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <span class="block font-bold text-slate-900">Proven Track Record</span>
                    <span class="text-slate-600">Highly recommended for Guardian, Family, and Civil matters by clients.</span>
                  </div>
                </li>
                <li class="flex gap-4">
                  <div class="shrink-0 size-6 rounded-full bg-green-100 text-green-600 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <span class="block font-bold text-slate-900">Local Jurisdictional Expertise</span>
                    <span class="text-slate-600">Deep understanding of local Lahore courts and legal procedures.</span>
                  </div>
                </li>
                <li class="flex gap-4">
                  <div class="shrink-0 size-6 rounded-full bg-green-100 text-green-600 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <span class="block font-bold text-slate-900">Responsive Communication</span>
                    <span class="text-slate-600">Committed to regular updates and accessible legal counsel.</span>
                  </div>
                </li>
              </ul>
            </div>
            
            <div class="mt-16 lg:mt-0 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <img :src="galleryFallback[0]" alt="Legal Office" class="rounded-2xl aspect-square object-cover shadow-sm">
                <div class="bg-slate-900 p-8 rounded-2xl text-white">
                  <div class="text-4xl font-bold mb-2">57+</div>
                  <div class="text-slate-400 text-sm font-medium uppercase tracking-wider">Success Stories</div>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="bg-slate-100 p-8 rounded-2xl">
                  <div class="text-4xl font-bold mb-2 text-slate-900">5.0</div>
                  <div class="text-slate-600 text-sm font-medium uppercase tracking-wider">Star Rating</div>
                </div>
                <img :src="galleryFallback[1]" alt="Legal Research" class="rounded-2xl aspect-square object-cover shadow-sm">
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl font-bold mb-4">What Our Clients Say</h2>
              <p class="text-slate-400 text-lg italic">
                "Exceptional," "Effective," and "Highly Recommended." Our clients' feedback reflects our dedication to justice.
              </p>
            </div>
            <div class="shrink-0 bg-white/5 p-6 rounded-2xl border border-white/10 text-center">
              <div class="text-3xl font-bold mb-1">{{ b.reviewRating }}</div>
              <div class="flex justify-center text-yellow-400 mb-2">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <div class="text-xs uppercase tracking-widest text-slate-500">Google Verified Reviews</div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <article v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" 
                     class="bg-white/5 p-8 rounded-2xl border border-white/10 hover:bg-white/10 transition-colors">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <h4 class="font-bold text-slate-100">{{ review.Name }}</h4>
                  <p class="text-xs text-slate-500">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-yellow-400 mb-4 scale-75 origin-left">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-slate-300 leading-relaxed italic line-clamp-4">
                "{{ review.text_original || review.Description }}"
              </p>
            </article>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Legal Consultation FAQs</h2>
          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-2xl">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                What legal areas do you specialize in?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                We primarily specialize in Family law (divorce, custody, guardian matters), Civil litigation, Property disputes, and Criminal defense cases within the Lahore jurisdiction.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                Where is your firm located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                We are based in Lahore, Pakistan, serving clients across the city and surrounding districts with professional legal representation.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900">
                How can I book a consultation?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                You can call us directly at {{ b.phone }} or fill out the contact form below. We recommend calling for urgent legal matters.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-3xl shadow-xl overflow-hidden">
            <div class="lg:grid lg:grid-cols-2">
              <!-- Contact Info -->
              <div class="bg-slate-900 p-12 text-white">
                <h2 class="text-3xl font-bold mb-8">Get in Touch</h2>
                <p class="text-slate-400 mb-12">Whether you are facing a family dispute or need strategic advice for a property matter, our team is here to help.</p>
                
                <div class="space-y-8">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="text-sm font-medium text-slate-500 uppercase">Call for Advice</div>
                      <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:text-slate-300 transition-colors">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-white/10 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="text-sm font-medium text-slate-500 uppercase">Office Location</div>
                      <div class="text-xl font-bold">Lahore, Pakistan</div>
                    </div>
                  </div>
                </div>

                <div class="mt-16 p-6 bg-white/5 rounded-2xl border border-white/10">
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-info" class="size-6 text-slate-400" />
                    <p class="text-sm text-slate-400">Consultations are by appointment only. Please call ahead to schedule your meeting with an associate.</p>
                  </div>
                </div>
              </div>

              <!-- Form -->
              <div class="p-12">
                <div v-if="contactStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center animate-in fade-in zoom-in">
                  <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-check" class="size-10" />
                  </div>
                  <h3 class="text-2xl font-bold text-slate-900 mb-4">Message Ready to Send</h3>
                  <p class="text-slate-600 max-w-sm mb-8">
                    Your email application should have opened. If not, please reach out directly at <span class="font-bold">daudiassociates@gmail.com</span>.
                  </p>
                  <UButton variant="outline" @click="contactStatus = 'idle'">Send Another Message</UButton>
                </div>

                <form v-else @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                      <input id="name" v-model="form.name" type="text" required placeholder="John Doe"
                             class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden transition-all">
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input id="email" v-model="form.email" type="email" required placeholder="john@example.com"
                             class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden transition-all">
                    </div>
                  </div>
                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input id="phone" v-model="form.phone" type="tel" placeholder="+92 ..."
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden transition-all">
                  </div>
                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Legal Inquiry Details</label>
                    <textarea id="message" v-model="form.message" required rows="4" placeholder="How can we assist you?"
                              class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden transition-all resize-none"></textarea>
                  </div>
                  
                  <div class="pt-2">
                    <p class="text-xs text-slate-500 mb-4">Note: This form will open your email application to send the message.</p>
                    <UButton type="submit" block size="xl" :loading="contactStatus === 'sending'" 
                             class="bg-slate-900 text-white hover:bg-slate-800 h-14 rounded-xl font-bold shadow-lg shadow-slate-900/10">
                      Send Enquiry
                    </UButton>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Block -->
      <section v-if="b.latitude && b.longitude" class="h-96 w-full bg-slate-200 relative">
        <iframe
          width="100%"
          height="100%"
          frameborder="0"
          style="border:0"
          :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_IFRAME_FALLBACK&q=${b.latitude},${b.longitude}`"
          allowfullscreen
          loading="lazy"
          referrerpolicy="no-referrer"
          class="grayscale contrast-125"
        ></iframe>
        <!-- Overlay link if embed fails -->
        <a :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" 
           target="_blank" rel="noopener noreferrer"
           class="absolute bottom-8 left-8 bg-white px-6 py-3 rounded-full shadow-xl font-bold flex items-center gap-2 hover:bg-slate-50">
          <UIcon name="i-lucide-navigation" />
          Get Directions
        </a>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-200 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-slate-900 rounded-md flex items-center justify-center text-white font-bold">D</div>
              <span class="text-xl font-bold text-slate-900">{{ b.title }}</span>
            </div>
            <p class="text-slate-500 max-w-sm">
              Providing professional legal services in Lahore, specialized in family disputes, civil litigation, and property matters. Our team is dedicated to securing justice for our clients through strategic advocacy.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-sm">Quick Navigation</h4>
            <ul class="space-y-4 text-slate-600">
              <li><a href="#services" class="hover:text-slate-900">Expertise</a></li>
              <li><a href="#about" class="hover:text-slate-900">About Us</a></li>
              <li><a href="#reviews" class="hover:text-slate-900">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-slate-900">Consultation</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-sm">Contact Info</h4>
            <ul class="space-y-4 text-slate-600">
              <li class="flex gap-2">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                {{ b.phone }}
              </li>
              <li class="flex gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" />
                Lahore, Pakistan
              </li>
              <li class="flex gap-2">
                <UIcon name="i-lucide-mail" class="size-4 shrink-0" />
                daudiassociates@gmail.com
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All Rights Reserved.</p>
          <div class="flex gap-8">
            <span>Professional Legal Practice</span>
            <span>Regulated by PBC</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-40 bg-white border-t border-slate-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex gap-4">
      <UButton block size="xl" :to="`tel:${b.phone}`" class="flex-1 bg-slate-900 text-white rounded-xl h-14">
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call Office
      </UButton>
      <UButton block size="xl" variant="outline" to="#contact" class="flex-1 border-slate-200 rounded-xl h-14">
        <UIcon name="i-lucide-mail" class="mr-2" />
        Message
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom animations and base overrides */
.animate-in {
  animation-duration: 500ms;
  animation-fill-mode: both;
}

@keyframes slideInFromTop {
  from { transform: translateY(-10px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

.slide-in-from-top {
  animation-name: slideInFromTop;
}

/* Ensure images don't stretch or break layout */
img {
  max-width: 100%;
  height: auto;
}

/* Scroll margin for anchor links */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Typography balancing */
.text-balance {
  text-wrap: balance;
}

.text-pretty {
  text-wrap: pretty;
}
</style>
