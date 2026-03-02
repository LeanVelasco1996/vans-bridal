// Responsive improvements applied (mobile menu, flexible images, spacing)

<template>
  <div class="min-h-screen">
    <!-- NAVBAR -->
    <nav class="bg-white shadow-md fixed w-full z-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 py-4 flex justify-between items-center">
        <div class="text-xl sm:text-2xl font-bold text-pink-600 tracking-wide">
          Vans Bridal Gown
        </div>

        <!-- Desktop Menu -->
        <ul class="hidden md:flex gap-6 font-medium">
          <li><a href="#home" class="hover:text-pink-600">Home</a></li>
          <li><a href="#about" class="hover:text-pink-600">About</a></li>
          <li><a href="#products" class="hover:text-pink-600">Gown</a></li>
          <li><a href="#packages" class="hover:text-pink-600">Package</a></li>
          <li><a href="#contact" class="hover:text-pink-600">Contact</a></li>
        </ul>

        <!-- Mobile Button -->
        <button @click="mobileOpen = !mobileOpen" class="md:hidden text-2xl">☰</button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileOpen" class="md:hidden bg-white border-t">
        <ul class="flex flex-col p-4 gap-3 font-medium">
          <li><a @click="mobileOpen = false" href="#home">Home</a></li>
          <li><a @click="mobileOpen = false" href="#about">About</a></li>
          <li><a @click="mobileOpen = false" href="#products">Gown</a></li>
          <li><a @click="mobileOpen = false" href="#packages">Package</a></li>
          <li><a @click="mobileOpen = false" href="#contact">Contact</a></li>
        </ul>
      </div>
    </nav>

    <!-- HERO -->
    <section id="home" class="relative h-[90vh] sm:h-screen overflow-hidden">
      <div v-for="(slide, index) in slides" :key="index" class="absolute inset-0 transition-opacity duration-1000"
        :class="currentSlide === index ? 'opacity-100 z-10' : 'opacity-0 z-0'">
        <img :src="slide" class="w-full h-full object-cover" />
        <div class="absolute inset-0 bg-black/40"></div>
      </div>

      <div class="relative z-20 h-full flex flex-col items-center justify-center text-white text-center px-4">
        <h1
          class="text-4xl sm:text-6xl md:text-7xl lg:text-8xl xl:text-9xl font-bold mb-4 font-serif italic tracking-wide leading-tight">
          Vans Bridal Gown
        </h1>
        <p class="text-sm sm:text-lg">Elegant gowns for your perfect wedding day</p>
      </div>
    </section>

    <!-- ABOUT -->
    <section id="about" class="min-h-screen bg-white px-4 sm:px-6 py-20 sm:py-24">
      <div class="max-w-6xl mx-auto grid md:grid-cols-2 gap-10 items-start">
        <div>
          <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 sm:gap-4 mb-8">
            <img src="https://images.pexels.com/photos/1024993/pexels-photo-1024993.jpeg"
              class="rounded-2xl shadow-lg object-cover h-32 sm:h-40 w-full" />
            <img src="https://images.pexels.com/photos/265722/pexels-photo-265722.jpeg"
              class="rounded-2xl shadow-lg object-cover h-32 sm:h-40 w-full" />
            <img src="https://images.pexels.com/photos/931177/pexels-photo-931177.jpeg"
              class="rounded-2xl shadow-lg object-cover h-32 sm:h-40 w-full" />
            <img src="https://images.pexels.com/photos/2253879/pexels-photo-2253879.jpeg"
              class="rounded-2xl shadow-lg object-cover h-32 sm:h-40 w-full" />
            <img src="https://images.pexels.com/photos/3014856/pexels-photo-3014856.jpeg"
              class="rounded-2xl shadow-lg object-cover h-32 sm:h-40 w-full" />
            <img src="https://images.pexels.com/photos/1128782/pexels-photo-1128782.jpeg"
              class="rounded-2xl shadow-lg object-cover h-32 sm:h-40 w-full" />
            <img src="https://images.pexels.com/photos/1702373/pexels-photo-1702373.jpeg"
              class="rounded-2xl shadow-lg object-cover h-32 sm:h-40 w-full sm:col-span-3" />
          </div>

          <div class="p-5 sm:p-6 rounded-lg shadow-sm bg-slate-100">
            <h3 class="text-lg sm:text-xl font-bold mb-4">Leave a Rating</h3>

            <input v-model="form.name" type="text" placeholder="Your name"
              class="w-full mb-3 p-3 bg-white rounded-xl" />
            <textarea v-model="form.message" placeholder="Your testimonial"
              class="w-full mb-3 p-3 bg-white rounded-xl"></textarea>

            <div class="flex gap-2 mb-4">
              <button v-for="n in 5" :key="n" @click="form.rating = n" type="button" class="text-2xl"
                :class="n <= form.rating ? 'text-yellow-400' : 'text-gray-300'">★</button>
            </div>

            <button @click="addTestimonial"
              class="w-full sm:w-auto bg-pink-600 hover:bg-pink-700 text-white px-6 py-2 rounded-xl font-semibold">
              Submit Rating
            </button>
          </div>
        </div>

        <div class="text-center md:text-left flex flex-col">
          <h1 class="text-3xl sm:text-4xl font-bold mb-6">About Us</h1>
          <p class="text-gray-600 leading-relaxed text-base sm:text-lg mb-10">
            <span class="font-semibold text-pink-600">Vans Bridal Gown</span>
            hand-picks magnificent and luxury wedding gowns for you. We believe every one of you deserves to be the most
            beautiful bride and shine on your wedding day. By offering sale, rental, and packages, your dream dress is
            always within reach.
            <br /><br />
            Besides being beautiful, it’s also every bride’s wish to be unique. To fulfil your dream, we work tirelessly
            bringing in new design every month. We also take care of your entourage and guests. All wedding and formal
            wears for bridesmaid, groomsman, parents, godparents, kids, and basically everyone.
          </p>

          <h2 class="text-xl sm:text-2xl font-bold mb-4">Client Ratings & Testimonials</h2>
          <div class="space-y-4">
            <div v-for="(t, i) in testimonials" :key="i" class="p-4 rounded-2xl shadow-sm bg-gray-50">
              <div class="flex items-center gap-1 mb-2">
                <span v-for="n in 5" :key="n" class="text-xl"
                  :class="n <= t.rating ? 'text-yellow-400' : 'text-gray-300'">★</span>
              </div>
              <p class="text-gray-600 italic">"{{ t.message }}"</p>
              <p class="text-sm font-semibold mt-2">— {{ t.name }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PRODUCTS -->
    <section id="products" class="h-auto py-20 sm:py-24 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <h1 class="text-3xl sm:text-4xl font-bold text-center mb-12">Our Wedding Gowns</h1>

        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-8">
          <div v-for="product in products" :key="product.id"
            class="bg-white rounded-2xl shadow-lg overflow-hidden flex flex-col">
            <img :src="product.image" @click="openImageViewer(product)"
              class="h-64 sm:h-80 w-full object-cover cursor-pointer" />
            <div class="p-5 flex flex-col flex-1">
              <h3 class="text-lg sm:text-xl font-bold mb-2">{{ product.name }}</h3>
              <p class="text-gray-600 text-sm flex-1">{{ product.description }}</p>
              <p class="text-pink-600 font-bold text-lg mt-3">₱{{ product.price }}</p>

              <button @click="goToContact"
                class="mt-4 bg-pink-600 hover:bg-pink-700 text-white py-2 rounded-xl font-semibold">
                Contact Us
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>
    <!-- IMAGE VIEWER MODAL -->
    <div v-if="showImageModal" class="fixed inset-0 bg-black/80  flex items-center justify-center z-50 p-4">
      <div class="relative max-w-4xl mt-9 w-full">
        <div class="bg-white rounded-2xl overflow-hidden shadow-2xl">
          <button @click="showImageModal = false"
            class="absolute -top-10 left-0 text-white text-lg bg-black/40 px-4 py-1 rounded-lg">
            ←
          </button>
          <img :src="selectedImage?.image" class="w-full max-h-[71vh] object-contain bg-black" />
          <div class="p-6">
            <h3 class="text-2xl font-bold mb-2">{{ selectedImage?.name }}</h3>
            <p class="text-gray-600 mb-3">{{ selectedImage?.description }}</p>
            <p class="text-pink-600 font-bold text-xl">₱{{ selectedImage?.price }}</p>
          </div>
        </div>
      </div>
    </div>

    <!-- BOOKING MODAL -->
    <div v-if="showModal" class="fixed inset-0 bg-black/50 flex items-center justify-center z-50 px-4">
      <div class="bg-white rounded-2xl shadow-xl w-full max-w-md p-6 relative">
        <button @click="showModal = false" class="absolute top-3 right-3 text-gray-500 hover:text-black">✕</button>

        <h2 class="text-xl sm:text-2xl font-bold mb-4">Book: {{ selectedProduct?.name }}</h2>

        <input v-model="booking.name" placeholder="Your Name" class="w-full mb-3 p-3 border rounded-xl" />
        <input v-model="booking.contact" placeholder="Contact Number" class="w-full mb-3 p-3 border rounded-xl" />
        <input v-model="booking.date" type="date" class="w-full mb-4 p-3 border rounded-xl" />

        <button @click="submitBooking"
          class="w-full bg-pink-600 hover:bg-pink-700 text-white py-2 rounded-xl font-semibold">
          Submit Booking
        </button>
      </div>
    </div>

    <!-- PACKAGE -->
    <section id="packages" class="h-auto py-20 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <h1 class="text-3xl sm:text-4xl font-bold text-center mb-12">Wedding Packages</h1>

        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6 sm:gap-8">
          <div v-for="pkg in packages" :key="pkg.id"
            class="bg-gray-50 rounded-lg shadow-sm overflow-hidden flex flex-col">
            <img :src="pkg.image" class="h-48 sm:h-56 w-full object-cover" />

            <div class="p-5 flex flex-col flex-1">
              <h3 class="text-lg sm:text-xl font-bold mb-2">{{ pkg.name }}</h3>
              <p class="text-gray-600 text-sm flex-1">{{ pkg.description }}</p>
              <p class="text-pink-600 font-bold text-lg mt-3">₱{{ pkg.price }}</p>

              <button @click="goToContact"
                class="mt-4 bg-pink-600 hover:bg-pink-700 text-white py-2 rounded-xl font-semibold">
                Contact Us
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CONTACT -->
    <!-- CONTACT -->
    <section id="contact" class="min-h-screen bg-gray-50 py-16 sm:py-24 px-4 sm:px-6">
      <div class="max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-6 sm:gap-10">

        <!-- LEFT: FORM -->
        <div class="bg-white p-5 sm:p-6 md:p-8 rounded-2xl shadow">
          <h2 class="text-2xl sm:text-3xl font-bold mb-6 text-center md:text-left">
            Contact Us
          </h2>

          <div class="space-y-3">
            <input v-model="contactForm.name" placeholder="Full Name"
              class="w-full p-3 border rounded-xl text-sm sm:text-base focus:outline-none focus:ring-2 focus:ring-pink-500" />

            <input v-model="contactForm.email" placeholder="Email Address"
              class="w-full p-3 border rounded-xl text-sm sm:text-base focus:outline-none focus:ring-2 focus:ring-pink-500" />

            <input v-model="contactForm.phone" placeholder="Phone Number"
              class="w-full p-3 border rounded-xl text-sm sm:text-base focus:outline-none focus:ring-2 focus:ring-pink-500" />

            <textarea v-model="contactForm.message" placeholder="Your Message" rows="4"
              class="w-full p-3 border rounded-xl text-sm sm:text-base focus:outline-none focus:ring-2 focus:ring-pink-500"></textarea>

            <button @click="submitContact"
              class="w-full bg-pink-600 hover:bg-pink-700 text-white py-3 rounded-xl font-semibold transition">
              Send Message
            </button>
          </div>
        </div>

        <!-- RIGHT: REACH US -->
        <div class="bg-white p-5 sm:p-6 md:p-8 rounded-2xl shadow-sm">
          <h2 class="text-2xl sm:text-3xl font-bold mb-6 text-center md:text-left">
            Reach Us
          </h2>

          <div class="space-y-4 text-sm sm:text-base">

            <div class="flex items-center gap-3">
              <span class="text-xl">📞</span>
              <span class="font-medium break-all">+63 912 345 6789</span>
            </div>

            <div class="flex items-center gap-3">
              <img src="https://cdn.jsdelivr.net/gh/simple-icons/simple-icons/icons/messenger.svg"
                class="w-5 h-5 sm:w-6 sm:h-6" />
              <span class="font-medium break-words">
                Vans Bridal Gown (Messenger)
              </span>
            </div>

            <div class="flex items-center gap-3">
              <img src="https://cdn.jsdelivr.net/gh/simple-icons/simple-icons/icons/facebook.svg"
                class="w-5 h-5 sm:w-6 sm:h-6" />
              <span class="font-medium">Facebook</span>
            </div>

            <div class="flex items-center gap-3">
              <img src="https://cdn.jsdelivr.net/gh/simple-icons/simple-icons/icons/instagram.svg"
                class="w-5 h-5 sm:w-6 sm:h-6" />
              <span class="font-medium">Instagram</span>
            </div>

            <div class="flex items-center gap-3">
              <img src="https://cdn.jsdelivr.net/gh/simple-icons/simple-icons/icons/tiktok.svg"
                class="w-5 h-5 sm:w-6 sm:h-6" />
              <span class="font-medium">TikTok</span>
            </div>

            <div class="flex items-center gap-3">
              <span class="text-xl">✉️</span>
              <span class="font-medium break-all">
                vansbridalgown@gmail.com
              </span>
            </div>

          </div>
        </div>
      </div>
    </section>


    <footer class="bg-gray-900 text-gray-300 mt-auto">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 py-10 grid md:grid-cols-3 gap-8">
        <div>
          <h3 class="text-xl sm:text-2xl font-bold text-pink-500 mb-3">Vans Bridal Gown</h3>
          <p class="text-sm leading-relaxed">
            Elegant wedding gowns for your most unforgettable day. We provide sales,
            rentals, and full wedding packages to make your dream look possible.
          </p>
        </div>

        <div>
          <h4 class="font-semibold text-white mb-3">Quick Links</h4>
          <ul class="space-y-2 text-sm">
            <li><a href="#home" class="hover:text-pink-400">Home</a></li>
            <li><a href="#about" class="hover:text-pink-400">About</a></li>
            <li><a href="#products" class="hover:text-pink-400">Products</a></li>
            <li><a href="#contact" class="hover:text-pink-400">Contact</a></li>
          </ul>
        </div>

        <div>
          <h4 class="font-semibold text-white mb-3">Contact</h4>
          <ul class="space-y-2 text-sm">
            <li>📞 +63 912 345 6789</li>
            <li>📍 Bahay Namin, Philippines</li>
            <li>💬 Vans Bridal Gown</li>
          </ul>
        </div>
      </div>

      <div class="border-t border-gray-800 text-center text-sm py-4">
        © {{ new Date().getFullYear() }} Vans Bridal Gown. All rights reserved.
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const mobileOpen = ref(false)

// carousel
const slides = [
  'https://jkreativ.jegtheme.com/wedding/wp-content/uploads/sites/3/2014/03/shutterstock_70785319_m.jpg',
  'https://images.pexels.com/photos/15970672/pexels-photo-15970672.jpeg?auto=compress&cs=tinysrgb&h=627&fit=crop&w=1200',
  'https://images.pexels.com/photos/13110257/pexels-photo-13110257.jpeg?cs=srgb&dl=pexels-jonathan-borba-13110257.jpg&fm=jpg',
  'https://static.independent.co.uk/s3fs-public/thumbnails/image/2016/09/22/15/married-couple-bouquet.jpg?quality=75&width=1250&crop=3:2%2Csmart&auto=webp',
  'https://images.pexels.com/photos/1024993/pexels-photo-1024993.jpeg',
  'https://images.pexels.com/photos/265722/pexels-photo-265722.jpeg'
]

const currentSlide = ref(0)
let intervalId

onMounted(() => {
  intervalId = setInterval(() => {
    currentSlide.value = (currentSlide.value + 1) % slides.length
  }, 4000)
})

onBeforeUnmount(() => {
  clearInterval(intervalId)
})

// testimonials
const testimonials = ref([
  { name: 'Maria', message: 'Absolutely stunning gowns and great service!', rating: 5 },
  { name: 'Angela', message: 'Beautiful designs and very accommodating staff.', rating: 4 },
  { name: 'Rose', message: 'Loved my wedding dress so much!', rating: 5 }
])

const form = ref({ name: '', message: '', rating: 0 })

function addTestimonial() {
  if (!form.value.name || !form.value.message || form.value.rating === 0) return
  testimonials.value.unshift({ ...form.value })
  form.value = { name: '', message: '', rating: 0 }
}

// products (unchanged data)
const products = ref([
  { id: 1, name: 'Elegant Lace Gown', description: 'A timeless lace wedding gown perfect for classic brides.', price: '12,500', image: 'https://tse2.mm.bing.net/th/id/OIP.OPM0zW8XoNKk-1m3hGtLawHaK0?rs=1&pid=ImgDetMain&o=7&rm=3' },
  { id: 2, name: 'Victorian White Gown', description: 'A timeless lace wedding gown perfect for classic brides.', price: '12,500', image: 'https://i.pinimg.com/736x/fe/8e/00/fe8e00038ee60d619db71f7d23bd9382.jpg' },
  { id: 3, name: 'Bridal Suit', description: 'A timeless lace wedding gown perfect for classic brides.', price: '12,500', image: 'https://tse4.mm.bing.net/th/id/OIP.Fd5ElT93wEEZ7rh-mBuSXQHaNK?w=1440&h=2560&rs=1&pid=ImgDetMain&o=7&rm=3' },
  { id: 4, name: 'Modern Filipina Wedding Gown', description: 'A timeless lace wedding gown perfect for classic brides.', price: '12,500', image: 'https://i.pinimg.com/originals/e6/09/45/e6094588ba80ae4e2f0230c9c821f139.jpg' },
  { id: 5, name: 'Modern Princess Gown', description: 'A modern princess-style gown with luxurious layers.', price: '15,800', image: 'https://tse2.mm.bing.net/th/id/OIP.Dkpyrm0_CQvPYM_MC-U13wHaL0?rs=1&pid=ImgDetMain&o=7&rm=3' },
  { id: 6, name: 'Minimalist Bridal Gown', description: 'Clean and elegant design for a minimalist wedding.', price: '9,900', image: 'https://tse2.mm.bing.net/th/id/OIP.7ZhJPZxfoiDIibU3P0_l4wAAAA?rs=1&pid=ImgDetMain&o=7&rm=3' }
])

// booking modal
const showModal = ref(false)
const selectedProduct = ref(null)
const booking = ref({ name: '', contact: '', date: '' })

function openBooking(product) {
  selectedProduct.value = product
  showModal.value = true
}

function submitBooking() {
  if (!booking.value.name || !booking.value.contact || !booking.value.date) return
  alert('Booking submitted!')
  booking.value = { name: '', contact: '', date: '' }
  showModal.value = false
}

// contact form
const contactForm = ref({ name: '', email: '', phone: '', message: '' })

function submitContact() {
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return
  alert('Message sent successfully!')
  contactForm.value = { name: '', email: '', phone: '', message: '' }
}

function goToContact() {
  const el = document.getElementById('contact')
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}


const packages = ref([
  { id: 1, name: 'Silver Wedding Package', description: 'Perfect starter package for intimate weddings.', price: '25,000', image: 'https://tse3.mm.bing.net/th/id/OIP.kKUBRrMI-hipvGs1nQqsvQHaJQ?rs=1&pid=ImgDetMain&o=7&rm=3' },
  { id: 2, name: 'Gold Wedding Package', description: 'Most popular package with complete bridal essentials.', price: '45,000', image: 'https://www.theknot.com/tk-media/images/18b39993-49ca-4f55-9cdf-9bdbe285e955' },
  { id: 3, name: 'Platinum Wedding Package', description: 'Luxury full-service wedding preparation package.', price: '75,000', image: 'https://hips.hearstapps.com/hmg-prod/images/wedding-decor-rafanelli-events-3-6402522ca9595.jpg?crop=1xw:1xh;center,top&resize=980:*' },
  { id: 4, name: 'Royal Wedding Package', description: 'Ultimate premium wedding experience for grand events.', price: '120,000', image: 'https://roowedding.com/wp-content/uploads/2017/04/15403488_105652709932599_3003916688216293376_n.jpg' }
])

function selectPackage(pkg) {
  alert(`You selected the ${pkg.name}`)
}

// IMAGE VIEWER
const showImageModal = ref(false)
const selectedImage = ref(null)

function openImageViewer(product) {
  selectedImage.value = product
  showImageModal.value = true
}
</script>

<style>
html {
  scroll-behavior: smooth;
}
</style>
