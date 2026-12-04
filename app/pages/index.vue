<script setup lang="ts">
const business = {
  title: "Jugnu Marquee & Event Lawn",
  category: "Wedding venue",
  address: "Jugnu Marquee, Expressway, Nawaz, 44000, Pakistan",
  phone: "+92 305 5711041",
  review_count: 643,
  review_rating: 4.2,
  reviews_per_rating: { "1": 36, "2": 20, "3": 74, "4": 136, "5": 377 },
  latitude: 33.6472208,
  longitude: 73.109174,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdmr8uE_xu3v_wQeHKREzkNCTCub7hGhIhZzcNr9W03QOoN5h4ucbzEchUclHo3Z2oIA_hICPKrU3uM5pzpD6SlQvuYw-EqrOsiEowUS1f40e-qzF_dTNH8dND81wQP05T9k2JJ=w1200-k-no",
  open_hours: {
    "Monday": ["12–10 AM", "12 PM–12 AM"],
    "Tuesday": ["12–10 AM", "12 PM–12 AM"],
    "Wednesday": ["12–10 AM", "12 PM–12 AM"],
    "Thursday": ["12–10 AM", "12 PM–12 AM"],
    "Friday": ["12–10 AM", "12 PM–12 AM"],
    "Saturday": ["12–10 AM", "12 PM–12 AM"],
    "Sunday": ["12–10 AM", "12 PM–12 AM"]
  },
  accessibility: [
    "Wheelchair accessible entrance",
    "Wheelchair accessible parking lot",
    "Wheelchair accessible restroom"
  ],
  reviews: [
    { name: "Bilal Baig", rating: 5, date: "November 2026", text: "Everything was wonderfully managed from food, Nikkah setup, stage/hall decor, and Qawali." },
    { name: "Mazhar QaYyum", rating: 4, date: "January 2024", text: "The venue is absolutely stunning, with well-maintained lawns and a marquee that exudes elegance." },
    { name: "Danish Khan", rating: 5, date: "October 2024", text: "A very wonderful experience, marquee has outstanding ambition and well decorated." }
  ]
}

definePageMeta({ colorMode: 'light' })

useSeoMeta({
  title: `${business.title} | Wedding Venue in Nawaz`,
  description: `Host your memorable events at ${business.title}, a wedding venue in Nawaz. Rated ${business.review_rating} stars by ${business.review_count} visitors.`,
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const brand = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

const mobileMenuOpen = ref(false)
const todayHighlight = ref<string | null>(null)

onMounted(() => {
  const day = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  todayHighlight.value = day
})
</script>

<template>
  <div :style="brand" class="min-h-dvh bg-white text-stone-900 font-sans">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="font-bold text-lg tracking-tight">{{ business.title }}</span>
        
        <div class="hidden md:flex items-center gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand-ink)">About</a>
          <a href="#reviews" class="hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand-ink)">Contact</a>
          <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="bg-(--brand) text-white px-4 py-2 rounded-md hover:bg-(--brand-dark)">Call Now</a>
        </div>
        
        <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-stone-200 bg-white p-4 space-y-4">
        <a href="#about" @click="mobileMenuOpen = false" class="block">About</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block">Contact</a>
      </div>
    </header>

    <main id="skip">
      <section class="max-w-7xl mx-auto px-4 py-12 md:py-20">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-4xl md:text-5xl font-extrabold tracking-tight mb-6 text-stone-950">{{ business.title }}</h1>
            <p class="text-xl text-stone-600 mb-8">Professional wedding venue and event lawn in Nawaz, offering stunning spaces for your most memorable occasions.</p>
            <div class="flex flex-wrap gap-4">
              <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="bg-(--brand) text-white px-6 py-3 rounded-lg font-semibold hover:bg-(--brand-dark)">Call to Book</a>
              <a href="#visit" class="bg-stone-100 px-6 py-3 rounded-lg font-semibold hover:bg-stone-200">Get Directions</a>
            </div>
            <div class="mt-8 flex items-center gap-2 text-sm text-stone-500">
              <UIcon name="i-lucide-star" class="text-amber-400" />
              <span><strong>{{ business.review_rating }}</strong> from {{ business.review_count }} reviews</span>
            </div>
          </div>
          <img :src="business.thumbnail" alt="Jugnu Marquee & Event Lawn Exterior" class="rounded-2xl shadow-xl w-full aspect-video object-cover" width="1200" height="630" loading="eager" fetchpriority="high" @error="$event.target.style.display='none'">
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-16">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-6 text-stone-950">About Our Venue</h2>
          <p class="text-lg leading-relaxed text-stone-700 mb-6">Jugnu Marquee & Event Lawn provides a spacious and elegant setting for weddings, Nikkah ceremonies, and Mehendi events. With well-maintained lawns and sophisticated marquee facilities, we are dedicated to making your event a success.</p>
          <div class="grid md:grid-cols-2 gap-4">
            <div v-for="attr in business.accessibility" :key="attr" class="flex items-center gap-2">
              <UIcon name="i-lucide-check" class="text-(--brand-ink)" />
              <span class="text-sm font-medium">{{ attr }}</span>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-16 max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-10 text-stone-950">Selected Reviews</h2>
        <div class="grid gap-8">
          <div v-for="review in business.reviews" :key="review.name" class="border-b border-stone-200 pb-8">
            <div class="flex items-center gap-4 mb-3">
              <div class="size-10 rounded-full bg-stone-200 flex items-center justify-center font-bold text-(--brand-ink)">{{ review.name[0] }}</div>
              <div>
                <p class="font-bold text-stone-900">{{ review.name }}</p>
                <p class="text-xs text-stone-500">{{ review.date }}</p>
              </div>
            </div>
            <p class="text-stone-700 italic leading-relaxed whitespace-pre-line">"{{ review.text }}"</p>
          </div>
        </div>
      </section>

      <section id="visit" class="py-16 bg-white">
        <div class="max-w-4xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Visit Us</h2>
            <p class="text-lg text-stone-700 mb-4">{{ business.address }}</p>
            <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`" target="_blank" rel="noopener noreferrer" class="text-(--brand-ink) font-semibold flex items-center gap-2 hover:underline">
              Get Directions <UIcon name="i-lucide-arrow-right" />
            </a>
          </div>
          <div class="h-64 rounded-xl overflow-hidden shadow-inner bg-stone-100">
            <iframe :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`" width="100%" height="100%" frameborder="0" style="border:0;" loading="lazy" title="Map showing location" referrerpolicy="no-referrer-when-downgrade"></iframe>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-stone-900 text-stone-400 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="font-bold text-white mb-2">{{ business.title }}</p>
        <p class="text-sm">© {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>
