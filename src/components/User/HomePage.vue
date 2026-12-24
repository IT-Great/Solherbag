<!-- <template>
  <section class="w-full bg-white">
    <div
      class="w-full overflow-hidden cursor-pointer"
      @click="navigateToSpecificProduct('ETERNA RED')"
    >
      <img
        src="../../assets/home_firstimage.jpeg"
        alt="SolHer Product"
        class="object-cover w-full h-auto transition-transform duration-1000 hover:scale-105"
      />
    </div>

    <div class="max-w-4xl px-6 py-16 mx-auto text-center md:py-24">
      <h2
        class="mb-6 text-2xl font-medium tracking-tight text-black md:text-3xl"
      >
        Crafted from Premium Selected Leatherty
      </h2>
      <p class="text-sm font-light leading-relaxed text-gray-700 md:text-base">
        Crafted from carefully selected genuine leather, each SolHer piece
        reflects timeless elegance and refined craftsmanship — a seamless blend
        of beauty, quality, and modern sophistication.
      </p>
    </div>

    <div class="grid w-full grid-cols-1 overflow-hidden md:grid-cols-2">
      <img
        src="../../assets/DSCF5814.jpg"
        @click="navigateToSpecificProduct('IMPERIAL RED')"
        class="object-cover w-full h-full transition-transform duration-700 cursor-pointer hover:scale-105"
      />
      <img
        src="../../assets/DSCF5186.jpg"
        @click="navigateToSpecificProduct('MAN TANG HONG')"
        class="object-cover w-full h-full transition-transform duration-700 cursor-pointer hover:scale-105"
      />
    </div>

    <div class="max-w-4xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-8 text-xl font-medium leading-snug text-black md:text-2xl">
        Embrace the possibilities with <br />go everywhere bags
      </h2>

      <router-link
        to="/collections"
        class="inline-block bg-[#1A1A1A] hover:bg-black px-10 py-4 font-semibold text-white text-xs uppercase tracking-[0.2em] transition"
      >
        Shop New Arrival
      </router-link>
    </div>

    <div class="w-full px-6 py-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 1 - Goddess Of The Sun
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeOne"
            :key="p.id"
            @click="$router.push(`/products/${p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <p class="font-medium text-black">{{ formatPrice(p.price) }}</p>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 2 - The Red Chapter Collection
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeTwo"
            :key="p.id"
            @click="$router.push(`/products/${p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <p class="font-medium text-black">{{ formatPrice(p.price) }}</p>
          </div>
        </div>
      </div>
    </div>

    <div
      class="relative w-full h-[300px] md:h-[500px] overflow-hidden cursor-pointer"
      @click="navigateToSpecificProduct('RED CHARM')"
    >
      <img
        src="../../assets/home_lastimage.jpg"
        alt="Premium Materials"
        class="object-cover w-full h-full"
      />
      <div class="absolute inset-0 flex items-end p-8 bg-black/10 md:p-16">
        <h2
          class="max-w-md font-serif text-2xl font-light text-white md:text-5xl"
        >
          Premium materials and <br />hand-selected finishing touches
        </h2>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import { BASE_URL } from "../../config/api.js";
import { useProductStore } from "../../composables/useProductStore"; // Import Store

const router = useRouter();
const { state, fetchHomeData } = useProductStore();
const isLoading = ref(false);
const volumeOneProducts = ref([]);
const volumeTwoProducts = ref([]);

const initData = async () => {
  // Hanya tampilkan loading jika data belum ada di cache
  if (!state.isHomeLoaded) {
    isLoading.value = true;
    await fetchHomeData();
    isLoading.value = false;
  } else {
    // Jika sudah ada cache, pastikan fetchHomeData dipanggil (akan langsung return)
    fetchHomeData();
  }
};

// Fungsi navigasi berdasarkan pencarian Nama/Kode
const navigateToSpecificProduct = async (query) => {
  try {
    const res = await axios.get(`${BASE_URL}/home/find-product`, {
      params: { query },
    });
    router.push(`/products/${res.data.id}`);
  } catch (err) {
    console.error("Product link broken or not found");
  }
};

const fetchData = async () => {
  try {
    const [resV1, resV2] = await Promise.all([
      axios.get(`${BASE_URL}/home/category/C001`),
      axios.get(`${BASE_URL}/home/category/C002`),
    ]);
    volumeOneProducts.value = resV1.data;
    volumeTwoProducts.value = resV2.data;
  } catch (err) {
    console.error("Failed to load volume products");
  }
};

const formatPrice = (value) =>
  new Intl.NumberFormat("id-ID", {
    style: "currency",
    currency: "IDR",
    minimumFractionDigits: 2,
  }).format(value);

onMounted(initData);
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
  overscroll-behavior-x: contain;
  -webkit-overflow-scrolling: touch;
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

.contain {
  contain: layout paint;
}
</style> -->

<!-- <template>
  <section class="w-full bg-white">
    <div
      class="relative w-full overflow-hidden cursor-pointer"
      @click="navigateToSpecificProduct('ETERNA RED')"
    >
      <img
        src="../../assets/home_firstimage.jpeg"
        alt="SolHer Product"
        class="object-cover w-full h-auto transition-transform duration-1000 hover:scale-105"
      />
      <div class="absolute flex items-center gap-3 px-6 py-3 -translate-x-1/2 rounded-full shadow-2xl bottom-10 left-1/2 bg-white/90 backdrop-blur-sm animate-bounce">
        <span class="relative flex w-3 h-3">
          <span class="absolute inline-flex w-full h-full bg-red-400 rounded-full opacity-75 animate-ping"></span>
          <span class="relative inline-flex w-3 h-3 bg-red-500 rounded-full"></span>
        </span>
        <p class="text-xs font-bold tracking-widest text-black uppercase">Eterna Red is selling fast!</p>
      </div>
    </div>

    <div class="max-w-4xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-6 text-2xl font-medium tracking-tight text-black md:text-3xl">
        Crafted from Premium Selected Leatherty
      </h2>
      <p class="text-sm font-light leading-relaxed text-gray-700 md:text-base">
        Crafted from carefully selected genuine leather, each SolHer piece
        reflects timeless elegance and refined craftsmanship — a seamless blend
        of beauty, quality, and modern sophistication.
      </p>
    </div>

    <div class="grid w-full grid-cols-1 overflow-hidden md:grid-cols-2">
      <div class="relative overflow-hidden cursor-pointer group" @click="navigateToSpecificProduct('IMPERIAL RED')">
        <img src="../../assets/DSCF5814.jpg" class="object-cover w-full h-full transition-transform duration-700 group-hover:scale-105" />
        <div class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100">
          <span class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full">Discover Imperial</span>
        </div>
      </div>
      <div class="relative overflow-hidden cursor-pointer group" @click="navigateToSpecificProduct('MAN TANG HONG')">
        <img src="../../assets/DSCF5186.jpg" class="object-cover w-full h-full transition-transform duration-700 group-hover:scale-105" />
        <div class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100">
          <span class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full">Shop Man Tang</span>
        </div>
      </div>
    </div>

    <div class="max-w-4xl px-6 py-16 mx-auto text-center border-b border-gray-100 md:py-24">
      <h2 class="mb-8 text-xl font-medium leading-snug text-black md:text-2xl">
        Embrace the possibilities with <br />go everywhere bags
      </h2>

      <router-link
        to="/collections"
        class="inline-block bg-[#1A1A1A] hover:bg-black px-10 py-4 font-semibold text-white text-xs uppercase tracking-[0.2em] transition"
      >
        Shop New Arrival
      </router-link>
    </div>

    <div v-if="!isLoading && state.trendingProducts?.length > 0" class="w-full px-6 py-20 border-b border-gray-200 bg-gray-50">
      <div class="mx-auto max-w-[1600px]">
        <div class="flex items-end justify-between mb-10">
          <div>
            <h3 class="font-serif text-3xl italic font-light text-red-700 md:text-4xl">
              Trending Now
            </h3>
            <p class="mt-2 text-xs font-bold tracking-widest text-gray-500 uppercase">Our most loved pieces this week</p>
          </div>
          <router-link to="/collections" class="hidden text-xs font-bold tracking-widest underline uppercase transition md:block hover:text-red-600">View All</router-link>
        </div>

        <div class="flex gap-4 pb-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.trendingProducts"
            :key="'trend-'+p.id"
            @click="$router.push(`/products/${p.id}`)"
            class="group flex-shrink-0 w-[240px] md:w-[300px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-white border border-gray-100 shadow-sm rounded-xl">
              <img
                :src="p.image"
                class="w-full h-[300px] md:h-[380px] object-cover group-hover:scale-105 transition-transform duration-700"
                loading="lazy"
              />
              <div class="absolute top-3 left-3 bg-black text-white px-3 py-1 rounded-full text-[9px] font-bold uppercase tracking-widest">
                Hot
              </div>
            </div>
            <h4 class="text-xs font-bold tracking-widest text-gray-900 uppercase truncate">
              {{ p.name }}
            </h4>
            <div class="flex items-center gap-2 mt-1">
              <p v-if="p.discount_price" class="text-sm font-bold text-red-600">{{ formatPrice(p.discount_price) }}</p>
              <p :class="p.discount_price ? 'text-[10px] text-gray-400 line-through' : 'font-bold text-sm text-gray-600'">
                {{ formatPrice(p.price) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 py-24">
      <div class="mx-auto max-w-[1600px]">
        <h3 class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl">
          Volume 1 - Goddess Of The Sun
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div v-for="n in 4" :key="n" class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse">
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeOne"
            :key="p.id"
            @click="$router.push(`/products/${p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div v-if="p.stock < 5" class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded">Only {{ p.stock }} left</div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <p class="font-medium text-black">{{ formatPrice(p.discount_price ?? p.price) }}</p>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3 class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl">
          Volume 2 - The Red Chapter Collection
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div v-for="n in 4" :key="n" class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse">
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeTwo"
            :key="p.id"
            @click="$router.push(`/products/${p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <p class="font-medium text-black">{{ formatPrice(p.discount_price ?? p.price) }}</p>
          </div>
        </div>
      </div>
    </div>

    <div
      class="relative w-full h-[300px] md:h-[500px] overflow-hidden cursor-pointer group"
      @click="navigateToSpecificProduct('RED CHARM')"
    >
      <img
        src="../../assets/home_lastimage.jpg"
        alt="Premium Materials"
        class="object-cover w-full h-full transition-transform duration-1000 group-hover:scale-105"
      />
      <div class="absolute inset-0 flex items-end p-8 bg-gradient-to-t from-black/60 to-transparent md:p-16">
        <h2 class="max-w-md font-serif text-2xl font-light text-white transition-transform duration-500 translate-y-4 md:text-5xl group-hover:translate-y-0">
          Premium materials and <br />hand-selected finishing touches
        </h2>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import { BASE_URL } from "../../config/api.js";
import { useProductStore } from "../../composables/useProductStore";

const router = useRouter();
const { state, fetchHomeData } = useProductStore();
const isLoading = ref(false);

const initData = async () => {
  if (!state.isHomeLoaded) {
    isLoading.value = true;
    await fetchHomeData();
    isLoading.value = false;
  } else {
    fetchHomeData();
  }
};

const navigateToSpecificProduct = async (query) => {
  try {
    const res = await axios.get(`${BASE_URL}/home/find-product`, {
      params: { query },
    });
    router.push(`/products/${res.data.id}`);
  } catch (err) {
    console.error("Product link broken or not found");
  }
};

const formatPrice = (value) =>
  new Intl.NumberFormat("id-ID", {
    style: "currency",
    currency: "IDR",
    minimumFractionDigits: 0, // Dibuat 0 agar tidak mengganggu layout mata (lebih clean)
  }).format(value);

onMounted(initData);
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
  overscroll-behavior-x: contain;
  -webkit-overflow-scrolling: touch;
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

.contain {
  contain: layout paint;
}
</style> -->

<!-- <template>
  <section class="w-full overflow-x-hidden bg-white">
    <div
      v-reveal
      class="relative w-full overflow-hidden cursor-pointer"
      @click="navigateToSpecificProduct('ETERNA RED')"
    >
      <img
        src="../../assets/home_firstimage.jpeg"
        alt="SolHer Product"
        class="object-cover w-full h-auto transition-transform duration-1000 hover:scale-105"
      />
      <div
        class="absolute flex items-center gap-3 px-6 py-3 -translate-x-1/2 rounded-full shadow-2xl bottom-10 left-1/2 bg-white/90 backdrop-blur-sm animate-bounce"
      >
        <span class="relative flex w-3 h-3">
          <span
            class="absolute inline-flex w-full h-full bg-red-400 rounded-full opacity-75 animate-ping"
          ></span>
          <span class="relative inline-flex w-3 h-3 bg-red-500 rounded-full"></span>
        </span>
        <p class="text-xs font-bold tracking-widest text-black uppercase">
          Eterna Red is selling fast!
        </p>
      </div>
    </div>

    <div v-reveal class="max-w-4xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-6 text-2xl font-medium tracking-tight text-black md:text-3xl">
        Crafted from Premium Selected Leatherty
      </h2>
      <p class="text-sm font-light leading-relaxed text-gray-700 md:text-base">
        Crafted from carefully selected genuine leather, each SolHer piece reflects
        timeless elegance and refined craftsmanship — a seamless blend of beauty, quality,
        and modern sophistication.
      </p>
    </div>

    <div v-reveal class="grid w-full grid-cols-1 overflow-hidden md:grid-cols-2">
      <div
        class="relative overflow-hidden cursor-pointer group"
        @click="navigateToSpecificProduct('ZAHARA')"
      >
        <img
          src="../../assets/DSCF2648.jpg"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >Discover Zahara</span
          >
        </div>
      </div>

      <div class="relative overflow-hidden group">
        <img
          src="../../assets/home_img_2.png"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >Coming Soon</span
          >
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="max-w-4xl px-6 py-16 mx-auto text-center border-b border-gray-100 md:py-24"
    >
      <h2 class="mb-8 text-xl font-medium leading-snug text-black md:text-2xl">
        Embrace the possibilities with <br />go everywhere bags
      </h2>

      <router-link
        to="/collections"
        class="inline-block bg-[#1A1A1A] hover:bg-black px-10 py-4 font-semibold text-white text-xs uppercase tracking-[0.2em] transition shadow-xl"
      >
        Shop Now
      </router-link>
    </div>

    <div
      v-if="!isLoading && state.trendingProducts?.length > 0"
      v-reveal
      class="w-full px-6 py-20 border-b border-gray-200 bg-gray-50"
    >
      <div class="mx-auto max-w-[1600px]">
        <div class="flex items-end justify-between mb-10">
          <div>
            <h3 class="font-serif text-3xl italic font-light text-red-700 md:text-4xl">
              Trending Now
            </h3>
            <p class="mt-2 text-xs font-bold tracking-widest text-gray-500 uppercase">
              Our most loved pieces this week
            </p>
          </div>
          <router-link
            to="/collections"
            class="hidden text-xs font-bold tracking-widest underline uppercase transition md:block hover:text-red-600"
            >View All</router-link
          >
        </div>

        <div class="flex gap-4 pb-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.trendingProducts"
            :key="'trend-' + p.id"
            @click="$router.push(`/products/${p.id}`)"
            class="group flex-shrink-0 w-[240px] md:w-[300px] cursor-pointer"
          >
            <div
              class="relative mb-4 overflow-hidden bg-white border border-gray-100 shadow-sm rounded-xl"
            >
              <img
                :src="p.image"
                class="w-full h-[300px] md:h-[380px] object-cover group-hover:scale-105 transition-transform duration-700"
                loading="lazy"
              />
              <div
                class="absolute top-3 left-3 bg-black text-white px-3 py-1 rounded-full text-[9px] font-bold uppercase tracking-widest shadow-md"
              >
                Hot
              </div>
            </div>
            <h4
              class="text-xs font-bold tracking-widest text-gray-900 uppercase truncate"
            >
              {{ p.name }}
            </h4>
            <div class="flex items-center gap-2 mt-1">
              <p v-if="p.discount_price" class="text-sm font-bold text-red-600">
                {{ formatPrice(p.discount_price) }}
              </p>
              <p
                :class="
                  p.discount_price
                    ? 'text-[10px] text-gray-400 line-through'
                    : 'font-bold text-sm text-gray-600'
                "
              >
                {{ formatPrice(p.price) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 py-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 1 - Goddess Of The Sun
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeOne"
            :key="p.id"
            @click="$router.push(`/products/${p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <p class="font-medium text-black">
              {{ formatPrice(p.discount_price ?? p.price) }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 2 - The Red Chapter Collection
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeTwo"
            :key="p.id"
            @click="$router.push(`/products/${p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <p class="font-medium text-black">
              {{ formatPrice(p.discount_price ?? p.price) }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 3 - The Raya Heirloom
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeThree"
            :key="p.id"
            @click="$router.push(`/products/${p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <p class="font-medium text-black">
              {{ formatPrice(p.discount_price ?? p.price) }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="relative w-full h-[300px] md:h-[500px] overflow-hidden cursor-pointer group"
      @click="navigateToSpecificProduct('RED CHARM')"
    >
      <img
        src="../../assets/home_lastimage.jpg"
        alt="Premium Materials"
        class="object-cover w-full h-full transition-transform duration-1000 group-hover:scale-105"
      />
      <div
        class="absolute inset-0 flex items-end p-8 bg-gradient-to-t from-black/60 to-transparent md:p-16"
      >
        <h2
          class="max-w-md font-serif text-2xl font-light text-white transition-transform duration-500 translate-y-4 md:text-5xl group-hover:translate-y-0"
        >
          Premium materials and <br />hand-selected finishing touches
        </h2>
      </div>
    </div>
    <Transition
      enter-active-class="transition duration-700 ease-out"
      enter-from-class="scale-95 translate-y-10 opacity-0"
      enter-to-class="scale-100 translate-y-0 opacity-100"
      leave-active-class="transition duration-500 ease-in"
      leave-from-class="scale-100 opacity-100"
      leave-to-class="scale-95 opacity-0"
    >
      <div
        v-if="showPromoPopup"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/50 backdrop-blur-sm px-4"
        @click.self="closePopup"
      >
        <div
          class="relative flex flex-col w-full max-w-3xl overflow-hidden bg-white shadow-2xl md:flex-row"
        >
          <button
            @click="closePopup"
            class="absolute z-10 text-gray-500 transition top-3 right-3 hover:text-black"
          >
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="1.5"
                d="M6 18L18 6M6 6l12 12"
              ></path>
            </svg>
          </button>

          <div class="relative hidden bg-gray-200 md:block md:w-1/2">
            <img
              src="../../assets/DSCF2551.jpg"
              alt="Solher Bags"
              class="object-cover w-full h-full"
            />
          </div>

          <div
            class="flex flex-col items-center justify-center w-full px-6 py-8 overflow-y-auto text-center md:px-8 md:py-10 md:w-1/2 custom-scrollbar"
          >
            <img
              src="../../assets/solherbrandbook.png"
              alt="Solher Logo"
              class="object-contain h-8 mb-8 md:h-10 opacity-90"
            />

            <h2
              class="text-[28px] md:text-[34px] font-serif text-[#111] mb-4 tracking-tight leading-tight"
            >
              <span class="font-bold">✨ Enjoy</span> <br />
              <span class="font-extrabold whitespace-nowrap"
                >Rp&nbsp;250.000&nbsp;OFF</span
              ><br />
              <span class="font-bold">Your First Order</span>
            </h2>

            <p class="text-[15px] md:text-[16px] text-gray-800 mb-6 font-serif">
              with minimum purchase of
              <span class="font-bold whitespace-nowrap">Rp&nbsp;499.000</span>
            </p>

            <p
              class="text-[12px] md:text-[13px] font-sans text-[#444] leading-relaxed mb-6 max-w-[280px]"
            >
              Join our inner circle and be the first to access curated drops, private
              offers, and elevated essentials made just for you.
            </p>

            <div class="w-full max-w-[320px]">
              <input
                type="email"
                v-model="promoEmail"
                placeholder="Enter your email to unlock your offer…"
                class="w-full border border-black bg-white px-4 py-[14px] mb-3 text-[13px] font-sans focus:outline-none focus:ring-1 focus:ring-black placeholder-gray-400"
              />

              <button
                @click="claimPromo"
                class="w-full bg-black text-white font-bold uppercase tracking-widest text-[13px] md:text-[14px] py-4 hover:bg-gray-800 transition-colors shadow-md"
              >
                Claim My Rp 250.000 OFF
              </button>

              <p class="text-[11px] font-sans text-gray-500 mt-3 opacity-70">
                No spam. Only the good stuff.
              </p>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </section>
</template>

<script setup>
import { ref, onMounted, nextTick } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import { BASE_URL } from "../../config/api.js";
import { useProductStore } from "../../composables/useProductStore";
import Swal from "sweetalert2";

const { state, fetchHomeData } = useProductStore();
const isLoading = ref(false);

// Tambahkan 2 state baru di bawah isLoading
const promoEmail = ref("");
const isClaimingPromo = ref(false);

// [BARU] State untuk mengontrol Pop-up
// Langsung bernilai 'true' agar tidak ada delay saat halaman dimuat (refresh).
// const showPromoPopup = ref(true);
const showPromoPopup = ref(false);

// =========================================================================
// [BARU] CUSTOM DIRECTIVE: v-reveal
// Menggunakan Intersection Observer untuk mendeteksi elemen masuk ke layar
// =========================================================================
const vReveal = {
  mounted: (el) => {
    // State Awal: Transparan dan bergeser ke bawah (4rem / 64px)
    el.classList.add(
      "opacity-0",
      "translate-y-16",
      "transition-all",
      "duration-[1200ms]",
      "ease-out"
    );

    const observer = new IntersectionObserver(
      (entries, observerInstance) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            // State Akhir: Tampil sepenuhnya dan kembali ke posisi asli
            el.classList.remove("opacity-0", "translate-y-16");
            el.classList.add("opacity-100", "translate-y-0");

            // Hentikan pantauan agar animasi hanya berjalan satu kali
            observerInstance.unobserve(el);
          }
        });
      },
      {
        // Akan memicu animasi saat 15% bagian elemen sudah masuk ke layar
        threshold: 0.15,
        rootMargin: "0px 0px -50px 0px",
      }
    );

    observer.observe(el);
  },
};

const router = useRouter();
// const { state, fetchHomeData } = useProductStore();
// const isLoading = ref(false);

const initData = async () => {
  if (!state.isHomeLoaded) {
    isLoading.value = true;
    await fetchHomeData();
    isLoading.value = false;
  } else {
    fetchHomeData();
  }
};

const navigateToSpecificProduct = async (query) => {
  try {
    const res = await axios.get(`${BASE_URL}/home/find-product`, {
      params: { query },
    });
    router.push(`/products/${res.data.id}`);
  } catch (err) {
    console.error("Product link broken or not found");
  }
};

const formatPrice = (value) =>
  new Intl.NumberFormat("id-ID", {
    style: "currency",
    currency: "IDR",
    minimumFractionDigits: 0,
  }).format(value);

// [BARU] Fungsi menutup Pop-up
const closePopup = () => {
  showPromoPopup.value = false;
};

// [BARU] Fungsi jika tombol ditekan
// const claimPromo = () => {
//   closePopup();
//   router.push("/register"); // Lempar ke halaman daftar
// };

// [BARU] Fungsi jika tombol "GET 25.000 OFF" ditekan
// const claimPromo = () => {
//   alert("Success! The promo code has been applied to your account.");
//   closePopup();
//   router.push("/register");
// };

// Ubah fungsi claimPromo Anda menjadi ini:
// const claimPromo = async () => {
//   if (!promoEmail.value) {
//     return Swal.fire({ toast: true, position: 'top-end', icon: 'warning', title: 'Please enter your email', showConfirmButton: false, timer: 3000 });
//   }

//   isClaimingPromo.value = true;
//   try {
//     const res = await axios.post(`${BASE_URL}/promo/claim`, { email: promoEmail.value });

//     Swal.fire({
//       icon: 'success',
//       title: 'Promo Claimed!',
//       text: `Your promo code is ${res.data.promo_code}. You can use it at checkout!`,
//       confirmButtonColor: '#000'
//     });

//     closePopup();

//     // Jika belum login, tawarkan untuk ke halaman register
//     const isLoggedIn = localStorage.getItem("token");
//     if (!isLoggedIn) {
//       router.push("/register");
//     }
//   } catch (error) {
//     Swal.fire({ toast: true, position: 'top-end', icon: 'error', title: error.response?.data?.message || 'Failed to claim promo', showConfirmButton: false, timer: 4000 });
//   } finally {
//     isClaimingPromo.value = false;
//   }
// };

const claimPromo = async () => {
  if (!promoEmail.value) {
    return Swal.fire({
      toast: true,
      position: "top-end",
      icon: "warning",
      title: "Please enter your email",
      showConfirmButton: false,
      timer: 3000,
    });
  }

  isClaimingPromo.value = true;
  try {
    const res = await axios.post(`${BASE_URL}/promo/claim`, {
      email: promoEmail.value,
    });

    // [PERBAIKAN] Ubah pesan untuk mengarahkan user mengecek email
    Swal.fire({
      icon: "success",
      title: "Promo Claimed!",
      text: `We've sent the exclusive promo code to ${promoEmail.value}. Check your inbox or spam folder!`,
      confirmButtonColor: "#000",
    });

    closePopup();

    // Jika belum login, tawarkan untuk ke halaman register
    const isLoggedIn = localStorage.getItem("token");
    if (!isLoggedIn) {
      router.push("/register");
    }
  } catch (error) {
    Swal.fire({
      toast: true,
      position: "top-end",
      icon: "error",
      title: error.response?.data?.message || "Failed to claim promo",
      showConfirmButton: false,
      timer: 4000,
    });
  } finally {
    isClaimingPromo.value = false;
  }
};

onMounted(() => {
  initData();

  // // [BARU] Logika kemunculan Pop-up
  // const hasSeenPromo = localStorage.getItem("solher_promo_seen");
  // const isLoggedIn = localStorage.getItem("token"); // Cek apakah sudah login

  // // Jika belum pernah lihat DAN belum login, munculkan setelah delay 2.5 detik
  // if (!hasSeenPromo && !isLoggedIn) {
  //   setTimeout(() => {
  //     showPromoPopup.value = true;
  //   }, 2500);
  // }

  // LOGIKA POP-UP DI SPA:
  // Karena 'showPromoPopup' diinisialisasi sebagai 'true', pop-up akan
  // SELALU MUNCUL SECARA INSTAN saat halaman 'Home' dimuat (termasuk saat refresh).

  // TAPI, untuk mencegah pop-up muncul lagi saat user balik dari halaman '/collections'
  // (tanpa refresh), kita bisa memanfaatkan state Pinia/Vuex jika mau.
  // Namun, untuk solusi paling cepat sesuai permintaan bos (muncul tiap refresh),
  // kode sederhana ini sudah memenuhi syarat.

  // Memicu animasi pop-up dengan sangat cepat (seakan-akan tanpa delay)
  // tapi memberikan cukup waktu bagi browser untuk memutar animasi transisi.
  nextTick(() => {
    setTimeout(() => {
      showPromoPopup.value = true;
    }, 50); // Delay 50 milidetik (0.05 detik), sangat cepat tapi animasi tetap jalan
  });
});
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
  overscroll-behavior-x: contain;
  -webkit-overflow-scrolling: touch;
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

.contain {
  contain: layout paint;
}
</style> -->

<!--
<template>
  <section class="w-full overflow-x-hidden bg-white">
    <div
      v-reveal
      class="relative w-full max-w-[1600px] mx-auto aspect-[2/1] overflow-hidden cursor-pointer bg-gray-100 mt-[20px]"
      @click="$router.push('/collections')"
    >
      <Transition name="banner-fade">
        <img
          :key="currentBanner"
          :src="currentBanner"
          alt="SolHer Product"
          class="absolute inset-0 object-cover w-full h-full transition-transform duration-1000 hover:scale-105"
        />
      </Transition>
    </div>

    <div v-reveal class="max-w-4xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-6 text-2xl font-bold tracking-tight text-black md:text-3xl">
        {{ $t("home.title_one") }}
      </h2>
      <p class="text-sm font-light leading-relaxed text-gray-700 md:text-base">
        {{ $t("home.description_one") }}
      </p>
    </div>

    <div v-reveal class="grid w-full grid-cols-1 overflow-hidden md:grid-cols-2">
      <div
        class="relative overflow-hidden cursor-pointer group"
        @click="navigateToSpecificProduct('ZAHARA MOCCA')"
      >
        <img
          src="../../assets/DSCF2648.jpg"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >{{ $t("home.discover_product_one") }}</span
          >
        </div>
      </div>

      <div class="relative overflow-hidden group">
        <img
          src="../../assets/DSCF7586.jpg"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >{{ $t("home.coming_soon") }}</span
          >
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="max-w-4xl px-6 py-16 mx-auto text-center border-b border-gray-100 md:py-24"
    >
      <h2 class="mb-8 text-xl font-medium leading-snug text-black md:text-2xl">
        {{ $t("home.title_two_first") }} <br />{{ $t("home.title_two_two") }}
      </h2>

      <router-link
        to="/collections"
        class="inline-block bg-[#1A1A1A] hover:bg-black px-10 py-4 font-semibold text-white text-xs uppercase tracking-[0.2em] transition shadow-xl"
      >
        {{ $t("home.shop_now_btn") }}
      </router-link>
    </div>

    <div
      v-if="!isLoading && state.trendingProducts?.length > 0"
      v-reveal
      class="w-full px-6 py-20 border-b border-gray-200 bg-gray-50"
    >
      <div class="mx-auto max-w-[1600px]">
        <div class="flex items-end justify-between mb-10">
          <div>
            <h3 class="font-serif text-3xl italic font-light text-red-700 md:text-4xl">
              Trending Now
            </h3>
            <p class="mt-2 text-xs font-bold tracking-widest text-gray-500 uppercase">
              Our most loved pieces this week
            </p>
          </div>
          <router-link
            to="/collections"
            class="hidden text-xs font-bold tracking-widest underline uppercase transition md:block hover:text-red-600"
            >View All</router-link
          >
        </div>

        <div class="flex gap-4 pb-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.trendingProducts"
            :key="'trend-' + p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[240px] md:w-[300px] cursor-pointer"
          >
            <div
              class="relative mb-4 overflow-hidden bg-white border border-gray-100 shadow-sm rounded-xl"
            >
              <img
                :src="p.image"
                class="w-full h-[300px] md:h-[380px] object-cover group-hover:scale-105 transition-transform duration-700"
                loading="lazy"
              />
              <div
                class="absolute top-3 left-3 bg-black text-white px-3 py-1 rounded-full text-[9px] font-bold uppercase tracking-widest shadow-md"
              >
                Hot
              </div>
            </div>
            <h4
              class="text-xs font-bold tracking-widest text-gray-900 uppercase truncate"
            >
              {{ p.name }}
            </h4>
            <div class="flex items-center gap-2 mt-1">
              <p v-if="p.discount_price" class="text-sm font-bold text-red-600">
                {{ formatPrice(p.discount_price) }}
              </p>
              <p
                :class="
                  p.discount_price
                    ? 'text-[10px] text-gray-400 line-through'
                    : 'font-bold text-sm text-gray-600'
                "
              >
                {{ formatPrice(p.price) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 py-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 1 - Goddess Of The Sun
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeOne"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <p class="font-medium text-black">
              <template v-if="getDiscountStatus(p).active">
                <p class="text-sm font-bold text-red-600 md:text-base">
                  {{ formatPrice(p.discount_price) }}
                </p>
                <p class="text-xs text-gray-400 line-through md:text-sm">
                  {{ formatPrice(p.price) }}
                </p>
              </template>
            </p>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 2 - The Red Chapter Collection
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeTwo"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <p class="font-medium text-black">
              {{ formatPrice(p.discount_price ?? p.price) }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 3 - The Raya Heirloom
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeThree"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <p class="font-medium text-black">
              {{ formatPrice(p.discount_price ?? p.price) }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 4 - In Between Us
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeFour"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <p class="font-medium text-black">
              {{ formatPrice(p.discount_price ?? p.price) }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="relative w-full h-[300px] md:h-[500px] overflow-hidden cursor-pointer group"
      @click="navigateToSpecificProduct('RED CHARM')"
    >
      <img
        src="../../assets/home_lastimage.jpg"
        alt="Premium Materials"
        class="object-cover w-full h-full transition-transform duration-1000 group-hover:scale-105"
      />
      <div
        class="absolute inset-0 flex items-end p-8 bg-gradient-to-t from-black/60 to-transparent md:p-16"
      >
        <h2
          class="max-w-md font-serif text-2xl font-light text-white transition-transform duration-500 translate-y-4 md:text-5xl group-hover:translate-y-0"
        >
          {{ $t("home.cta_section_one") }} <br />{{ $t("home.cta_section_two") }}
        </h2>
      </div>
    </div>

    <Transition
      enter-active-class="transition duration-700 ease-out"
      enter-from-class="scale-95 translate-y-10 opacity-0"
      enter-to-class="scale-100 translate-y-0 opacity-100"
      leave-active-class="transition duration-500 ease-in"
      leave-from-class="scale-100 opacity-100"
      leave-to-class="scale-95 opacity-0"
    >
      <div
        v-if="showPromoPopup"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/50 backdrop-blur-sm px-4"
        @click.self="closePopup"
      >
        <div
          class="relative flex flex-col w-full max-w-3xl overflow-hidden bg-white shadow-2xl md:flex-row"
        >
          <button
            @click="closePopup"
            class="absolute z-10 text-gray-500 transition top-3 right-3 hover:text-black"
          >
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="1.5"
                d="M6 18L18 6M6 6l12 12"
              ></path>
            </svg>
          </button>

          <div class="relative hidden bg-gray-200 md:block md:w-1/2">
            <img
              src="../../assets/DSCF2551.jpg"
              alt="Solher Bags"
              class="object-cover w-full h-full"
            />
          </div>

          <div
            class="flex flex-col items-center justify-center w-full px-6 py-8 overflow-y-auto text-center md:px-8 md:py-10 md:w-1/2 custom-scrollbar"
          >
            <img
              src="../../assets/solherbrandbook.png"
              alt="Solher Logo"
              class="object-contain h-8 mb-8 md:h-10 opacity-90"
            />

            <h2
              class="text-[28px] md:text-[34px] font-serif text-[#111] mb-4 tracking-tight leading-tight"
            >
              <span class="font-bold">{{ $t("home.popup_first_cta") }}</span> <br />
              <span class="font-extrabold whitespace-nowrap"
                >{{ $t("home.popup_price_section_one") }}&nbsp;{{
                  $t("home.popup_price_section_two")
                }}&nbsp;{{ $t("home.popup_price_section_three") }}</span
              ><br />
              <span class="font-bold">{{ $t("home.popup_second_cta") }}</span>
            </h2>

            <p class="text-[15px] md:text-[16px] text-gray-800 mb-6 font-serif">
              {{ $t("home.popup_second_cta_section_two") }}
              <span class="font-bold whitespace-nowrap"
                >{{ $t("home.popup_minimum_price_first_section") }}&nbsp;{{
                  $t("home.popup_minimum_price_second_section")
                }}</span
              >
            </p>

            <p
              class="text-[12px] md:text-[13px] font-sans text-[#444] leading-relaxed mb-6 max-w-[280px]"
            >
              {{ $t("home.popup_third_cta") }}
            </p>

            <div class="w-full max-w-[320px]">
              <input
                type="email"
                v-model="promoEmail"
                :placeholder="$t('home.popup_enter_email')"
                class="w-full border border-black bg-white px-4 py-[14px] mb-3 text-[13px] font-sans focus:outline-none focus:ring-1 focus:ring-black placeholder-gray-400"
              />

              <button
                @click="claimPromo"
                class="w-full bg-black text-white font-bold uppercase tracking-widest text-[13px] md:text-[14px] py-4 hover:bg-gray-800 transition-colors shadow-md"
              >
                {{ $t("home.popup_claim_btn") }}
              </button>

              <p class="text-[11px] font-sans text-gray-500 mt-3 opacity-70">
                {{ $t("home.popup_fourth_cta") }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed, nextTick } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import { BASE_URL } from "../../config/api.js";
import { useProductStore } from "../../composables/useProductStore";
import Swal from "sweetalert2";
import { useI18n } from "vue-i18n";

import banner1 from "../../assets/first_banner.png";
import banner2 from "../../assets/second_banner.png";

import { formatPrice } from "../../utils/currency";

// [BARU] Logika Auto-Slide Banner
const banners = [banner1, banner2];
const currentBannerIndex = ref(0);
const currentBanner = computed(() => banners[currentBannerIndex.value]);
let slideInterval = null;

const { state, fetchHomeData } = useProductStore();
const isLoading = ref(false);

// const banners = [banner1, banner2];
// const currentBanner = ref(banners[Math.floor(Math.random() * banners.length)]);

const promoEmail = ref("");
const isClaimingPromo = ref(false);

const showPromoPopup = ref(false);
const { t } = useI18n();

// =========================================================================
// CUSTOM DIRECTIVE: v-reveal
// Menggunakan Intersection Observer untuk mendeteksi elemen masuk ke layar
// =========================================================================
const vReveal = {
  mounted: (el) => {
    el.classList.add(
      "opacity-0",
      "translate-y-16",
      "transition-all",
      "duration-[1200ms]",
      "ease-out"
    );

    const observer = new IntersectionObserver(
      (entries, observerInstance) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            el.classList.remove("opacity-0", "translate-y-16");
            el.classList.add("opacity-100", "translate-y-0");

            observerInstance.unobserve(el);
          }
        });
      },
      {
        threshold: 0.15,
        rootMargin: "0px 0px -50px 0px",
      }
    );

    observer.observe(el);
  },
};

const router = useRouter();

const initData = async () => {
  if (!state.isHomeLoaded) {
    isLoading.value = true;
    await fetchHomeData();
    isLoading.value = false;
  } else {
    fetchHomeData();
  }
};

// const navigateToSpecificProduct = async (query) => {
//   try {
//     const res = await axios.get(`${BASE_URL}/home/find-product`, {
//       params: { query },
//     });
//     router.push(`/products/${res.data.id}`);
//   } catch (err) {
//     console.error("Product link broken or not found");
//   }
// };

// Helper internal untuk mengonversi waktu UTC ke WIB (UTC+7)
const convertToWIB = (dateString) => {
  if (!dateString) return null;
  // Laravel mengirim UTC dengan format '2026-06-06T00:00:00.000000Z'
  const date = new Date(dateString);
  // Tambahkan 7 jam untuk menjadi WIB (karena server menyimpan UTC murni)
  // Perhatikan: Karena Anda minta "dikurangi 7 jam", pastikan ini benar.
  // Biasanya dari UTC ke WIB justru DITAMBAH (+7 jam).
  // Jika database Anda terlanjur menyimpan waktu +7 sebagai UTC,
  // dan Anda ingin menguranginya, gunakan: date.setHours(date.getHours() - 7);
  // Di sini saya berikan contoh standar konversi UTC ke WIB (+7).
  date.setHours(date.getHours() - 7);
  return date;
};

const getDiscountStatus = (p) => {
  if (!p || !p.discount_price) return { active: false, upcoming: false, expired: false };

  // Waktu perangkat lokal pengguna saat membuka web
  const now = new Date();
  let active = true;
  let upcoming = false;
  let expired = false;

  if (p.discount_start_date) {
    const startDate = convertToWIB(p.discount_start_date);
    if (now < startDate) {
      active = false;
      upcoming = true;
    }
  }
  if (p.discount_end_date) {
    const endDate = convertToWIB(p.discount_end_date);
    if (now > endDate) {
      active = false;
      expired = true;
    }
  }

  return { active, upcoming, expired };
};

const navigateToSpecificProduct = async (query) => {
  try {
    const res = await axios.get(`${BASE_URL}/home/find-product`, {
      params: { query },
    });
    // [PERBAIKAN] Gunakan slug sebagai prioritas URL
    router.push(`/products/${res.data.slug || res.data.id}`);
  } catch (err) {
    console.error("Product link broken or not found");
  }
};

// const formatPrice = (value) =>
//   new Intl.NumberFormat("id-ID", {
//     style: "currency",
//     currency: "IDR",
//     minimumFractionDigits: 0,
//   }).format(value);

const closePopup = () => {
  showPromoPopup.value = false;
};

const claimPromo = async () => {
  if (!promoEmail.value) {
    return Swal.fire({
      toast: true,
      position: "top-end",
      icon: "warning",
      title: "Please enter your email",
      showConfirmButton: false,
      timer: 3000,
    });
  }

  isClaimingPromo.value = true;
  try {
    const res = await axios.post(`${BASE_URL}/promo/claim`, {
      email: promoEmail.value,
    });

    Swal.fire({
      icon: "success",
      title: "Promo Claimed!",
      text: `We've sent the exclusive promo code to ${promoEmail.value}. Check your inbox or spam folder!`,
      confirmButtonColor: "#000",
    });

    closePopup();

    const isLoggedIn = localStorage.getItem("token");
    if (!isLoggedIn) {
      router.push("/register");
    }
  } catch (error) {
    Swal.fire({
      toast: true,
      position: "top-end",
      icon: "error",
      title: error.response?.data?.message || "Failed to claim promo",
      showConfirmButton: false,
      timer: 4000,
    });
  } finally {
    isClaimingPromo.value = false;
  }
};

onMounted(() => {
  initData();

  // Jalankan auto-slide setiap 4000 milidetik (4 detik)
  slideInterval = setInterval(() => {
    currentBannerIndex.value = (currentBannerIndex.value + 1) % banners.length;
  }, 4000);

  nextTick(() => {
    setTimeout(() => {
      showPromoPopup.value = true;
    }, 50);
  });
});

// Bersihkan interval saat user pindah halaman agar memori browser tidak bocor (Best Practice)
onUnmounted(() => {
  if (slideInterval) clearInterval(slideInterval);
});
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
  overscroll-behavior-x: contain;
  -webkit-overflow-scrolling: touch;
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

.contain {
  contain: layout paint;
}

/* [BARU] Transisi halus untuk auto-slide banner */
.banner-fade-enter-active,
.banner-fade-leave-active {
  transition: opacity 1s ease-in-out;
}
.banner-fade-enter-from,
.banner-fade-leave-to {
  opacity: 0;
}
</style> -->

<!-- <template>
  <section class="w-full overflow-x-hidden bg-white">
    <div
      v-reveal
      class="relative w-full max-w-[1600px] mx-auto aspect-[2/1] overflow-hidden cursor-pointer bg-gray-100 mt-[20px]"
      @click="$router.push('/collections')"
    >
      <Transition name="banner-fade">
        <img
          :key="currentBanner"
          :src="currentBanner"
          alt="SolHer Product"
          class="absolute inset-0 object-cover w-full h-full transition-transform duration-1000 hover:scale-105"
        />
      </Transition>
    </div>

    <div v-reveal class="max-w-4xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-6 text-2xl font-bold tracking-tight text-black md:text-3xl">
        {{ $t("home.title_one") }}
      </h2>
      <p class="text-sm font-light leading-relaxed text-gray-700 md:text-base">
        {{ $t("home.description_one") }}
      </p>
    </div>

    <div v-reveal class="grid w-full grid-cols-1 overflow-hidden md:grid-cols-2">
      <div
        class="relative overflow-hidden cursor-pointer group"
        @click="navigateToSpecificProduct('ZAHARA MOCCA')"
      >
        <img
          src="../../assets/DSCF2648.jpg"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >{{ $t("home.discover_product_one") }}</span
          >
        </div>
      </div>

      <div class="relative overflow-hidden group">
        <img
          src="../../assets/DSCF7586.jpg"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >{{ $t("home.coming_soon") }}</span
          >
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="max-w-4xl px-6 py-16 mx-auto text-center border-b border-gray-100 md:py-24"
    >
      <h2 class="mb-8 text-xl font-medium leading-snug text-black md:text-2xl">
        {{ $t("home.title_two_first") }} <br />{{ $t("home.title_two_two") }}
      </h2>

      <router-link
        to="/collections"
        class="inline-block bg-[#1A1A1A] hover:bg-black px-10 py-4 font-semibold text-white text-xs uppercase tracking-[0.2em] transition shadow-xl"
      >
        {{ $t("home.shop_now_btn") }}
      </router-link>
    </div>

    <div
      v-if="!isLoading && state.trendingProducts?.length > 0"
      v-reveal
      class="w-full px-6 py-20 border-b border-gray-200 bg-gray-50"
    >
      <div class="mx-auto max-w-[1600px]">
        <div class="flex items-end justify-between mb-10">
          <div>
            <h3 class="font-serif text-3xl italic font-light text-red-700 md:text-4xl">
              Trending Now
            </h3>
            <p class="mt-2 text-xs font-bold tracking-widest text-gray-500 uppercase">
              Our most loved pieces this week
            </p>
          </div>
          <router-link
            to="/collections"
            class="hidden text-xs font-bold tracking-widest underline uppercase transition md:block hover:text-red-600"
            >View All</router-link
          >
        </div>

        <div class="flex gap-4 pb-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.trendingProducts"
            :key="'trend-' + p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[240px] md:w-[300px] cursor-pointer"
          >
            <div
              class="relative mb-4 overflow-hidden bg-white border border-gray-100 shadow-sm rounded-xl"
            >
              <img
                :src="p.image"
                class="w-full h-[300px] md:h-[380px] object-cover group-hover:scale-105 transition-transform duration-700"
                loading="lazy"
              />
              <div
                class="absolute top-3 left-3 bg-black text-white px-3 py-1 rounded-full text-[9px] font-bold uppercase tracking-widest shadow-md"
              >
                Hot
              </div>
            </div>
            <h4
              class="text-xs font-bold tracking-widest text-gray-900 uppercase truncate"
            >
              {{ p.name }}
            </h4>
            <div class="flex items-center gap-2 mt-1">
              <p v-if="p.discount_price" class="text-sm font-bold text-red-600">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
              <p
                :class="
                  p.discount_price
                    ? 'text-[10px] text-gray-400 line-through'
                    : 'font-bold text-sm text-gray-600'
                "
              >
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 py-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 1 - Goddess Of The Sun
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeOne"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 2 - The Red Chapter Collection
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeTwo"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 3 - The Raya Heirloom
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeThree"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 4 - In Between Us
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeFour"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Leather Belt
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.leatherBelt"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="relative w-full h-[300px] md:h-[500px] overflow-hidden cursor-pointer group"
      @click="navigateToSpecificProduct('RED CHARM')"
    >
      <img
        src="../../assets/home_lastimage.jpg"
        alt="Premium Materials"
        class="object-cover w-full h-full transition-transform duration-1000 group-hover:scale-105"
      />
      <div
        class="absolute inset-0 flex items-end p-8 bg-gradient-to-t from-black/60 to-transparent md:p-16"
      >
        <h2
          class="max-w-md font-serif text-2xl font-light text-white transition-transform duration-500 translate-y-4 md:text-5xl group-hover:translate-y-0"
        >
          {{ $t("home.cta_section_one") }} <br />{{ $t("home.cta_section_two") }}
        </h2>
      </div>
    </div>

    <Transition
      enter-active-class="transition duration-700 ease-out"
      enter-from-class="scale-95 translate-y-10 opacity-0"
      enter-to-class="scale-100 translate-y-0 opacity-100"
      leave-active-class="transition duration-500 ease-in"
      leave-from-class="scale-100 opacity-100"
      leave-to-class="scale-95 opacity-0"
    >
      <div
        v-if="showPromoPopup"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/50 backdrop-blur-sm px-4"
        @click.self="closePopup"
      >
        <div
          class="relative flex flex-col w-full max-w-3xl overflow-hidden bg-white shadow-2xl md:flex-row"
        >
          <button
            @click="closePopup"
            class="absolute z-10 text-gray-500 transition top-3 right-3 hover:text-black"
          >
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="1.5"
                d="M6 18L18 6M6 6l12 12"
              ></path>
            </svg>
          </button>

          <div class="relative hidden bg-gray-200 md:block md:w-1/2">
            <img
              src="../../assets/DSCF2551.jpg"
              alt="Solher Bags"
              class="object-cover w-full h-full"
            />
          </div>

          <div
            class="flex flex-col items-center justify-center w-full px-6 py-8 overflow-y-auto text-center md:px-8 md:py-10 md:w-1/2 custom-scrollbar"
          >
            <img
              src="../../assets/solherbrandbook.png"
              alt="Solher Logo"
              class="object-contain h-8 mb-8 md:h-10 opacity-90"
            />

            <h2
              class="text-[28px] md:text-[34px] font-serif text-[#111] mb-4 tracking-tight leading-tight"
            >
              <span class="font-bold">{{ $t("home.popup_first_cta") }}</span> <br />
              <span class="font-extrabold whitespace-nowrap"
                >{{ $t("home.popup_price_section_one") }}&nbsp;{{
                  $t("home.popup_price_section_two")
                }}&nbsp;{{ $t("home.popup_price_section_three") }}</span
              ><br />
              <span class="font-bold">{{ $t("home.popup_second_cta") }}</span>
            </h2>

            <p class="text-[15px] md:text-[16px] text-gray-800 mb-6 font-serif">
              {{ $t("home.popup_second_cta_section_two") }}
              <span class="font-bold whitespace-nowrap"
                >{{ $t("home.popup_minimum_price_first_section") }}&nbsp;{{
                  $t("home.popup_minimum_price_second_section")
                }}</span
              >
            </p>

            <p
              class="text-[12px] md:text-[13px] font-sans text-[#444] leading-relaxed mb-6 max-w-[280px]"
            >
              {{ $t("home.popup_third_cta") }}
            </p>

            <div class="w-full max-w-[320px]">
              <input
                type="email"
                v-model="promoEmail"
                :placeholder="$t('home.popup_enter_email')"
                class="w-full border border-black bg-white px-4 py-[14px] mb-3 text-[13px] font-sans focus:outline-none focus:ring-1 focus:ring-black placeholder-gray-400"
              />

              <button
                @click="claimPromo"
                class="w-full bg-black text-white font-bold uppercase tracking-widest text-[13px] md:text-[14px] py-4 hover:bg-gray-800 transition-colors shadow-md"
              >
                {{ $t("home.popup_claim_btn") }}
              </button>

              <p class="text-[11px] font-sans text-gray-500 mt-3 opacity-70">
                {{ $t("home.popup_fourth_cta") }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed, nextTick } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import { BASE_URL } from "../../config/api.js";
import { useProductStore } from "../../composables/useProductStore";
import Swal from "sweetalert2";
import { useI18n } from "vue-i18n";

import banner1 from "../../assets/first_banner.png";
import banner2 from "../../assets/second_banner.png";

import { formatPrice } from "../../utils/currency";

const banners = [banner1, banner2];
const currentBannerIndex = ref(0);
const currentBanner = computed(() => banners[currentBannerIndex.value]);
let slideInterval = null;

const { state, fetchHomeData } = useProductStore();
const isLoading = ref(false);

const promoEmail = ref("");
const isClaimingPromo = ref(false);

const showPromoPopup = ref(false);
const { t } = useI18n();

// Helper internal untuk mengonversi waktu UTC ke WIB (UTC+7)
const convertToWIB = (dateString) => {
  if (!dateString) return null;
  // Laravel mengirim UTC dengan format '2026-06-06T00:00:00.000000Z'
  const date = new Date(dateString);
  // Tambahkan 7 jam untuk menjadi WIB (karena server menyimpan UTC murni)
  // Perhatikan: Karena Anda minta "dikurangi 7 jam", pastikan ini benar.
  // Biasanya dari UTC ke WIB justru DITAMBAH (+7 jam).
  // Jika database Anda terlanjur menyimpan waktu +7 sebagai UTC,
  // dan Anda ingin menguranginya, gunakan: date.setHours(date.getHours() - 7);
  // Di sini saya berikan contoh standar konversi UTC ke WIB (+7).
  date.setHours(date.getHours() - 7);
  return date;
};

const currentCurrency = ref(localStorage.getItem("currency") || "IDR");

const updateCurrencyState = () => {
  currentCurrency.value = localStorage.getItem("currency") || "IDR";
};

// const getDiscountStatus = (p) => {
//   if (!p || !p.discount_price) return { active: false, upcoming: false, expired: false };

//   // Waktu perangkat lokal pengguna saat membuka web
//   const now = new Date();
//   let active = true;
//   let upcoming = false;
//   let expired = false;

//   if (p.discount_start_date) {
//     const startDate = convertToWIB(p.discount_start_date);
//     if (now < startDate) {
//       active = false;
//       upcoming = true;
//     }
//   }
//   if (p.discount_end_date) {
//     const endDate = convertToWIB(p.discount_end_date);
//     if (now > endDate) {
//       active = false;
//       expired = true;
//     }
//   }

//   return { active, upcoming, expired };
// };

const getDiscountStatus = (p) => {
  // 👇 PERBAIKAN 1: Gunakan helper multi-currency untuk mengecek diskon
  const discObj = getDiscountToDisplay(p);

  if (!p || !discObj || !discObj.value) {
    return { active: false, upcoming: false, expired: false };
  }

  const now = new Date();
  let active = true;
  let upcoming = false;
  let expired = false;

  // 👇 PERBAIKAN 2: Gunakan convertToWIB agar akurat
  if (p.discount_start_date) {
    const startDate = convertToWIB(p.discount_start_date);
    if (now < startDate) {
      active = false;
      upcoming = true;
    }
  }

  if (p.discount_end_date) {
    const endDate = convertToWIB(p.discount_end_date);
    if (now > endDate) {
      active = false;
      expired = true;
    }
  }

  return { active, upcoming, expired };
};

// Mengambil harga dasar sesuai mata uang
const getPriceToDisplay = (product) => {
  if (!product) return { value: 0, curr: "IDR" };
  const curr = currentCurrency.value;
  if (curr === "IDR") return { value: product.price, curr: "IDR" };

  const prices =
    typeof product.prices === "string"
      ? JSON.parse(product.prices)
      : product.prices || {};

  if (prices[curr]) {
    return { value: parseFloat(prices[curr]), curr: curr };
  }
  return { value: product.price, curr: "IDR" };
};

// Mengambil harga diskon sesuai mata uang
const getDiscountToDisplay = (product) => {
  if (!product) return null;
  const curr = currentCurrency.value;

  if (curr === "IDR") {
    return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
  }

  const discountPrices =
    typeof product.discount_prices === "string"
      ? JSON.parse(product.discount_prices)
      : product.discount_prices || {};

  if (discountPrices[curr]) {
    return { value: parseFloat(discountPrices[curr]), curr: curr };
  }
  return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
};

// Memformat angka menjadi string (Misal: 10 => $10.00)
const formatCurrencyDisplay = (priceObj) => {
  if (!priceObj) return "";
  const { value, curr } = priceObj;

  const symbols = {
    USD: "$",
    SGD: "S$",
    EUR: "€",
    AUD: "A$",
    MYR: "RM",
    IDR: "Rp ",
  };

  const formatter = new Intl.NumberFormat(curr === "IDR" ? "id-ID" : "en-US", {
    minimumFractionDigits: curr === "IDR" ? 0 : 2,
    maximumFractionDigits: curr === "IDR" ? 0 : 2,
  });

  return `${symbols[curr] || curr + " "}${formatter.format(value)}`;
};

// Menghitung persentase diskon dinamis
const calculateDynamicDiscount = (product) => {
  const priceObj = getPriceToDisplay(product);
  const discObj = getDiscountToDisplay(product);
  if (!priceObj || !discObj) return 0;

  return Math.round(((priceObj.value - discObj.value) / priceObj.value) * 100);
};

// Anda juga harus mengubah currentActivePrice agar membaca harga dinamis (penting untuk analytics)
const currentActivePrice = computed(() => {
  if (!product.value) return 0;
  if (product.value.discount_price && getDiscountStatus(product.value).active) {
    const discObj = getDiscountToDisplay(product.value);
    return discObj ? discObj.value : 0;
  }
  const priceObj = getPriceToDisplay(product.value);
  return priceObj ? priceObj.value : 0;
});

const vReveal = {
  mounted: (el) => {
    el.classList.add(
      "opacity-0",
      "translate-y-16",
      "transition-all",
      "duration-[1200ms]",
      "ease-out"
    );

    const observer = new IntersectionObserver(
      (entries, observerInstance) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            el.classList.remove("opacity-0", "translate-y-16");
            el.classList.add("opacity-100", "translate-y-0");

            observerInstance.unobserve(el);
          }
        });
      },
      {
        threshold: 0.15,
        rootMargin: "0px 0px -50px 0px",
      }
    );

    observer.observe(el);
  },
};

const router = useRouter();

const initData = async () => {
  if (!state.isHomeLoaded) {
    isLoading.value = true;
    await fetchHomeData();
    isLoading.value = false;
  } else {
    fetchHomeData();
  }
};

const navigateToSpecificProduct = async (query) => {
  try {
    const res = await axios.get(`${BASE_URL}/home/find-product`, {
      params: { query },
    });
    router.push(`/products/${res.data.slug || res.data.id}`);
  } catch (err) {
    console.error("Product link broken or not found");
  }
};

const closePopup = () => {
  showPromoPopup.value = false;
};

const claimPromo = async () => {
  if (!promoEmail.value) {
    return Swal.fire({
      toast: true,
      position: "top-end",
      icon: "warning",
      title: "Please enter your email",
      showConfirmButton: false,
      timer: 3000,
    });
  }

  isClaimingPromo.value = true;
  try {
    const res = await axios.post(`${BASE_URL}/promo/claim`, {
      email: promoEmail.value,
    });

    Swal.fire({
      icon: "success",
      title: "Promo Claimed!",
      text: `We've sent the exclusive promo code to ${promoEmail.value}. Check your inbox or spam folder!`,
      confirmButtonColor: "#000",
    });

    closePopup();

    const isLoggedIn = localStorage.getItem("token");
    if (!isLoggedIn) {
      router.push("/register");
    }
  } catch (error) {
    Swal.fire({
      toast: true,
      position: "top-end",
      icon: "error",
      title: error.response?.data?.message || "Failed to claim promo",
      showConfirmButton: false,
      timer: 4000,
    });
  } finally {
    isClaimingPromo.value = false;
  }
};

onMounted(() => {
  initData();

  slideInterval = setInterval(() => {
    currentBannerIndex.value = (currentBannerIndex.value + 1) % banners.length;
  }, 4000);

  nextTick(() => {
    setTimeout(() => {
      showPromoPopup.value = true;
    }, 50);
  });

  // Dengarkan perubahan mata uang
  window.addEventListener("currency-changed", updateCurrencyState);
  window.addEventListener("storage", (e) => {
    if (e.key === "currency") updateCurrencyState();
  });
});

onUnmounted(() => {
  if (slideInterval) clearInterval(slideInterval);
  window.removeEventListener("currency-changed", updateCurrencyState);
});
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
  overscroll-behavior-x: contain;
  -webkit-overflow-scrolling: touch;
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

.contain {
  contain: layout paint;
}

.banner-fade-enter-active,
.banner-fade-leave-active {
  transition: opacity 1s ease-in-out;
}
.banner-fade-enter-from,
.banner-fade-leave-to {
  opacity: 0;
}
</style> -->

<!-- <template>
  <section class="w-full overflow-x-hidden bg-white">
    <div
      v-reveal
      class="relative w-full max-w-[1600px] mx-auto aspect-[2/1] overflow-hidden cursor-pointer bg-gray-100 mt-[20px]"
      @click="$router.push('/collections')"
    >
      <Transition name="banner-fade">
        <img
          :key="currentBanner"
          :src="currentBanner"
          alt="SolHer Product"
          class="absolute inset-0 object-cover w-full h-full transition-transform duration-1000 hover:scale-105"
        />
      </Transition>
    </div>

    <div v-reveal class="max-w-4xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-6 text-2xl font-bold tracking-tight text-black md:text-3xl">
        {{ $t("home.title_one") }}
      </h2>
      <p class="text-sm font-light leading-relaxed text-gray-700 md:text-base">
        {{ $t("home.description_one") }}
      </p>
    </div>

    <div v-reveal class="grid w-full grid-cols-1 overflow-hidden md:grid-cols-2">
      <div
        class="relative overflow-hidden cursor-pointer group"
        @click="navigateToSpecificProduct('ZAHARA MOCCA')"
      >
        <img
          src="../../assets/DSCF2648.jpg"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >{{ $t("home.discover_product_one") }}</span
          >
        </div>
      </div>

      <div class="relative overflow-hidden group">
        <img
          src="../../assets/DSCF7586.jpg"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >{{ $t("home.coming_soon") }}</span
          >
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="max-w-4xl px-6 py-16 mx-auto text-center border-b border-gray-100 md:py-24"
    >
      <h2 class="mb-8 text-xl font-medium leading-snug text-black md:text-2xl">
        {{ $t("home.title_two_first") }} <br />{{ $t("home.title_two_two") }}
      </h2>

      <router-link
        to="/collections"
        class="inline-block bg-[#1A1A1A] hover:bg-black px-10 py-4 font-semibold text-white text-xs uppercase tracking-[0.2em] transition shadow-xl"
      >
        {{ $t("home.shop_now_btn") }}
      </router-link>
    </div>

    <div
      v-if="!isLoading && state.trendingProducts?.length > 0"
      v-reveal
      class="w-full px-6 py-20 border-b border-gray-200 bg-gray-50"
    >
      <div class="mx-auto max-w-[1600px]">
        <div class="flex items-end justify-between mb-10">
          <div>
            <h3 class="font-serif text-3xl italic font-light text-red-700 md:text-4xl">
              Trending Now
            </h3>
            <p class="mt-2 text-xs font-bold tracking-widest text-gray-500 uppercase">
              Our most loved pieces this week
            </p>
          </div>
          <router-link
            to="/collections"
            class="hidden text-xs font-bold tracking-widest underline uppercase transition md:block hover:text-red-600"
            >View All</router-link
          >
        </div>

        <div class="flex gap-4 pb-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.trendingProducts"
            :key="'trend-' + p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[240px] md:w-[300px] cursor-pointer"
          >
            <div
              class="relative mb-4 overflow-hidden bg-white border border-gray-100 shadow-sm rounded-xl"
            >
              <img
                :src="p.image"
                class="w-full h-[300px] md:h-[380px] object-cover group-hover:scale-105 transition-transform duration-700"
                loading="lazy"
              />
              <div
                class="absolute top-3 left-3 bg-black text-white px-3 py-1 rounded-full text-[9px] font-bold uppercase tracking-widest shadow-md"
              >
                Hot
              </div>
            </div>
            <h4
              class="text-xs font-bold tracking-widest text-gray-900 uppercase truncate"
            >
              {{ p.name }}
            </h4>
            <div class="flex items-center gap-2 mt-1">
              <p v-if="p.discount_price" class="text-sm font-bold text-red-600">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
              <p
                :class="
                  p.discount_price
                    ? 'text-[10px] text-gray-400 line-through'
                    : 'font-bold text-sm text-gray-600'
                "
              >
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 py-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 1 - Goddess Of The Sun
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeOne"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 2 - The Red Chapter Collection
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeTwo"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 3 - The Raya Heirloom
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeThree"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 4 - In Between Us
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeFour"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Leather Belt
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.leatherBelt"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div
      v-if="publicReviews.length > 0"
      class="w-full px-6 py-24 bg-[#FAFAFA] border-t border-gray-100"
    >
      <div class="mx-auto max-w-[1600px]">
        <div v-reveal class="flex flex-col items-center justify-center mb-12 text-center">
          <h3
            class="mb-4 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
          >
            Loved By Our Clients
          </h3>
          <p class="text-xs font-bold tracking-widest text-gray-500 uppercase">
            Discover what they say about our premium pieces
          </p>
        </div>

        <div v-if="isLoadingReviews" class="flex justify-center w-full">
          <div
            class="w-8 h-8 border-4 border-gray-300 rounded-full border-t-black animate-spin"
          ></div>
        </div>

        <div
          v-else
          v-reveal
          class="flex gap-6 pb-8 overflow-x-auto snap-x snap-mandatory scrollbar-hide"
        >
          <div
            v-for="review in publicReviews"
            :key="'rev-' + review.id"
            class="flex-shrink-0 w-[300px] md:w-[380px] p-8 bg-white border border-gray-100 shadow-sm snap-center rounded-xl flex flex-col justify-between"
          >
            <div>
              <div class="flex items-center gap-1 mb-4 text-yellow-400">
                <svg
                  v-for="i in 5"
                  :key="i"
                  :class="
                    i <= review.rating ? 'fill-current' : 'text-gray-200 fill-current'
                  "
                  class="w-4 h-4"
                  viewBox="0 0 20 20"
                >
                  <path
                    d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"
                  />
                </svg>
              </div>

              <p
                class="mb-6 text-sm italic font-light leading-relaxed text-gray-700 line-clamp-4"
              >
                "{{ review.comment }}"
              </p>

              <div
                v-if="review.images && review.images.length > 0"
                class="flex gap-2 mb-6"
              >
                <img
                  v-for="(img, index) in review.images.slice(0, 3)"
                  :key="index"
                  :src="img"
                  class="object-cover w-12 h-12 border border-gray-200 rounded-md cursor-pointer hover:opacity-80"
                  alt="Review picture"
                />
              </div>
            </div>

            <div class="flex items-center gap-3 pt-4 border-t border-gray-100">
              <div
                class="flex items-center justify-center w-10 h-10 font-serif text-lg font-bold text-gray-800 bg-gray-100 rounded-full"
              >
                {{
                  review.user?.first_name ? review.user.first_name.charAt(0).toUpperCase() : "S"
                }}
              </div>
              <div class="flex-1 overflow-hidden">
                <p class="text-xs font-bold text-gray-900 uppercase truncate">
                  {{ review.user?.first_name || "Verified Buyer" }}
                </p>
                <p class="text-[10px] text-gray-500 truncate mt-0.5">
                  Purchased:
                  <span
                    class="font-medium text-gray-700 cursor-pointer hover:underline"
                    @click="$router.push(`/products/${review.product?.slug}`)"
                    >{{ review.product?.name }}</span
                  >
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="relative w-full h-[300px] md:h-[500px] overflow-hidden cursor-pointer group"
      @click="navigateToSpecificProduct('RED CHARM')"
    >
      <img
        src="../../assets/home_lastimage.jpg"
        alt="Premium Materials"
        class="object-cover w-full h-full transition-transform duration-1000 group-hover:scale-105"
      />
      <div
        class="absolute inset-0 flex items-end p-8 bg-gradient-to-t from-black/60 to-transparent md:p-16"
      >
        <h2
          class="max-w-md font-serif text-2xl font-light text-white transition-transform duration-500 translate-y-4 md:text-5xl group-hover:translate-y-0"
        >
          {{ $t("home.cta_section_one") }} <br />{{ $t("home.cta_section_two") }}
        </h2>
      </div>
    </div>

    <Transition
      enter-active-class="transition duration-700 ease-out"
      enter-from-class="scale-95 translate-y-10 opacity-0"
      enter-to-class="scale-100 translate-y-0 opacity-100"
      leave-active-class="transition duration-500 ease-in"
      leave-from-class="scale-100 opacity-100"
      leave-to-class="scale-95 opacity-0"
    >
      <div
        v-if="showPromoPopup"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/50 backdrop-blur-sm px-4"
        @click.self="closePopup"
      >
        <div
          class="relative flex flex-col w-full max-w-3xl overflow-hidden bg-white shadow-2xl md:flex-row"
        >
          <button
            @click="closePopup"
            class="absolute z-10 text-gray-500 transition top-3 right-3 hover:text-black"
          >
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="1.5"
                d="M6 18L18 6M6 6l12 12"
              ></path>
            </svg>
          </button>

          <div class="relative hidden bg-gray-200 md:block md:w-1/2">
            <img
              src="../../assets/DSCF2551.jpg"
              alt="Solher Bags"
              class="object-cover w-full h-full"
            />
          </div>

          <div
            class="flex flex-col items-center justify-center w-full px-6 py-8 overflow-y-auto text-center md:px-8 md:py-10 md:w-1/2 custom-scrollbar"
          >
            <img
              src="../../assets/solherbrandbook.png"
              alt="Solher Logo"
              class="object-contain h-8 mb-8 md:h-10 opacity-90"
            />

            <h2
              class="text-[28px] md:text-[34px] font-serif text-[#111] mb-4 tracking-tight leading-tight"
            >
              <span class="font-bold">{{ $t("home.popup_first_cta") }}</span> <br />
              <span class="font-extrabold whitespace-nowrap"
                >{{ $t("home.popup_price_section_one") }}&nbsp;{{
                  $t("home.popup_price_section_two")
                }}&nbsp;{{ $t("home.popup_price_section_three") }}</span
              ><br />
              <span class="font-bold">{{ $t("home.popup_second_cta") }}</span>
            </h2>

            <p class="text-[15px] md:text-[16px] text-gray-800 mb-6 font-serif">
              {{ $t("home.popup_second_cta_section_two") }}
              <span class="font-bold whitespace-nowrap"
                >{{ $t("home.popup_minimum_price_first_section") }}&nbsp;{{
                  $t("home.popup_minimum_price_second_section")
                }}</span
              >
            </p>

            <p
              class="text-[12px] md:text-[13px] font-sans text-[#444] leading-relaxed mb-6 max-w-[280px]"
            >
              {{ $t("home.popup_third_cta") }}
            </p>

            <div class="w-full max-w-[320px]">
              <input
                type="email"
                v-model="promoEmail"
                :placeholder="$t('home.popup_enter_email')"
                class="w-full border border-black bg-white px-4 py-[14px] mb-3 text-[13px] font-sans focus:outline-none focus:ring-1 focus:ring-black placeholder-gray-400"
              />

              <button
                @click="claimPromo"
                class="w-full bg-black text-white font-bold uppercase tracking-widest text-[13px] md:text-[14px] py-4 hover:bg-gray-800 transition-colors shadow-md"
              >
                {{ $t("home.popup_claim_btn") }}
              </button>

              <p class="text-[11px] font-sans text-gray-500 mt-3 opacity-70">
                {{ $t("home.popup_fourth_cta") }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed, nextTick } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import { BASE_URL } from "../../config/api.js";
import { useProductStore } from "../../composables/useProductStore";
import Swal from "sweetalert2";
import { useI18n } from "vue-i18n";

import banner1 from "../../assets/first_banner.png";
import banner2 from "../../assets/second_banner.png";

import { formatPrice } from "../../utils/currency";

const banners = [banner1, banner2];
const currentBannerIndex = ref(0);
const currentBanner = computed(() => banners[currentBannerIndex.value]);
let slideInterval = null;

const { state, fetchHomeData } = useProductStore();
const isLoading = ref(false);

// 👇 [BARU] STATE UNTUK REVIEWS 👇
const publicReviews = ref([]);
const isLoadingReviews = ref(false);

const promoEmail = ref("");
const isClaimingPromo = ref(false);

const showPromoPopup = ref(false);
const { t } = useI18n();

const convertToWIB = (dateString) => {
  if (!dateString) return null;
  const date = new Date(dateString);
  date.setHours(date.getHours() - 7);
  return date;
};

const currentCurrency = ref(localStorage.getItem("currency") || "IDR");

const updateCurrencyState = () => {
  currentCurrency.value = localStorage.getItem("currency") || "IDR";
};

const getDiscountStatus = (p) => {
  const discObj = getDiscountToDisplay(p);

  if (!p || !discObj || !discObj.value) {
    return { active: false, upcoming: false, expired: false };
  }

  const now = new Date();
  let active = true;
  let upcoming = false;
  let expired = false;

  if (p.discount_start_date) {
    const startDate = convertToWIB(p.discount_start_date);
    if (now < startDate) {
      active = false;
      upcoming = true;
    }
  }

  if (p.discount_end_date) {
    const endDate = convertToWIB(p.discount_end_date);
    if (now > endDate) {
      active = false;
      expired = true;
    }
  }

  return { active, upcoming, expired };
};

const getPriceToDisplay = (product) => {
  if (!product) return { value: 0, curr: "IDR" };
  const curr = currentCurrency.value;
  if (curr === "IDR") return { value: product.price, curr: "IDR" };

  const prices =
    typeof product.prices === "string"
      ? JSON.parse(product.prices)
      : product.prices || {};

  if (prices[curr]) {
    return { value: parseFloat(prices[curr]), curr: curr };
  }
  return { value: product.price, curr: "IDR" };
};

const getDiscountToDisplay = (product) => {
  if (!product) return null;
  const curr = currentCurrency.value;

  if (curr === "IDR") {
    return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
  }

  const discountPrices =
    typeof product.discount_prices === "string"
      ? JSON.parse(product.discount_prices)
      : product.discount_prices || {};

  if (discountPrices[curr]) {
    return { value: parseFloat(discountPrices[curr]), curr: curr };
  }
  return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
};

const formatCurrencyDisplay = (priceObj) => {
  if (!priceObj) return "";
  const { value, curr } = priceObj;

  const symbols = {
    USD: "$",
    SGD: "S$",
    EUR: "€",
    AUD: "A$",
    MYR: "RM",
    IDR: "Rp ",
  };

  const formatter = new Intl.NumberFormat(curr === "IDR" ? "id-ID" : "en-US", {
    minimumFractionDigits: curr === "IDR" ? 0 : 2,
    maximumFractionDigits: curr === "IDR" ? 0 : 2,
  });

  return `${symbols[curr] || curr + " "}${formatter.format(value)}`;
};

const calculateDynamicDiscount = (product) => {
  const priceObj = getPriceToDisplay(product);
  const discObj = getDiscountToDisplay(product);
  if (!priceObj || !discObj) return 0;

  return Math.round(((priceObj.value - discObj.value) / priceObj.value) * 100);
};

const currentActivePrice = computed(() => {
  if (!product.value) return 0;
  if (product.value.discount_price && getDiscountStatus(product.value).active) {
    const discObj = getDiscountToDisplay(product.value);
    return discObj ? discObj.value : 0;
  }
  const priceObj = getPriceToDisplay(product.value);
  return priceObj ? priceObj.value : 0;
});

const vReveal = {
  mounted: (el) => {
    el.classList.add(
      "opacity-0",
      "translate-y-16",
      "transition-all",
      "duration-[1200ms]",
      "ease-out"
    );

    const observer = new IntersectionObserver(
      (entries, observerInstance) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            el.classList.remove("opacity-0", "translate-y-16");
            el.classList.add("opacity-100", "translate-y-0");
            observerInstance.unobserve(el);
          }
        });
      },
      {
        threshold: 0.15,
        rootMargin: "0px 0px -50px 0px",
      }
    );

    observer.observe(el);
  },
};

const router = useRouter();

// 👇 [BARU] FUNGSI FETCH REVIEWS 👇
const fetchLatestReviews = async () => {
  isLoadingReviews.value = true;
  try {
    const res = await axios.get(`${BASE_URL}/home/reviews`);
    publicReviews.value = res.data;
  } catch (error) {
    console.error("Gagal mengambil data review:", error);
  } finally {
    isLoadingReviews.value = false;
  }
};

const initData = async () => {
  if (!state.isHomeLoaded) {
    isLoading.value = true;
    await fetchHomeData();
    isLoading.value = false;
  } else {
    fetchHomeData();
  }

  // Panggil fetch review saat inisialisasi halaman
  fetchLatestReviews();
};

const navigateToSpecificProduct = async (query) => {
  try {
    const res = await axios.get(`${BASE_URL}/home/find-product`, {
      params: { query },
    });
    router.push(`/products/${res.data.slug || res.data.id}`);
  } catch (err) {
    console.error("Product link broken or not found");
  }
};

const closePopup = () => {
  showPromoPopup.value = false;
};

const claimPromo = async () => {
  if (!promoEmail.value) {
    return Swal.fire({
      toast: true,
      position: "top-end",
      icon: "warning",
      title: "Please enter your email",
      showConfirmButton: false,
      timer: 3000,
    });
  }

  isClaimingPromo.value = true;
  try {
    const res = await axios.post(`${BASE_URL}/promo/claim`, {
      email: promoEmail.value,
    });

    Swal.fire({
      icon: "success",
      title: "Promo Claimed!",
      text: `We've sent the exclusive promo code to ${promoEmail.value}. Check your inbox or spam folder!`,
      confirmButtonColor: "#000",
    });

    closePopup();

    const isLoggedIn = localStorage.getItem("token");
    if (!isLoggedIn) {
      router.push("/register");
    }
  } catch (error) {
    Swal.fire({
      toast: true,
      position: "top-end",
      icon: "error",
      title: error.response?.data?.message || "Failed to claim promo",
      showConfirmButton: false,
      timer: 4000,
    });
  } finally {
    isClaimingPromo.value = false;
  }
};

onMounted(() => {
  initData();

  slideInterval = setInterval(() => {
    currentBannerIndex.value = (currentBannerIndex.value + 1) % banners.length;
  }, 4000);

  nextTick(() => {
    setTimeout(() => {
      showPromoPopup.value = true;
    }, 50);
  });

  window.addEventListener("currency-changed", updateCurrencyState);
  window.addEventListener("storage", (e) => {
    if (e.key === "currency") updateCurrencyState();
  });
});

onUnmounted(() => {
  if (slideInterval) clearInterval(slideInterval);
  window.removeEventListener("currency-changed", updateCurrencyState);
});
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
  overscroll-behavior-x: contain;
  -webkit-overflow-scrolling: touch;
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

.contain {
  contain: layout paint;
}

.banner-fade-enter-active,
.banner-fade-leave-active {
  transition: opacity 1s ease-in-out;
}
.banner-fade-enter-from,
.banner-fade-leave-to {
  opacity: 0;
}
</style> -->

<!-- <template>
  <section class="w-full overflow-x-hidden bg-white">
    <div
      v-reveal
      class="relative w-full max-w-[1600px] mx-auto aspect-[2/1] overflow-hidden cursor-pointer bg-gray-100 mt-[20px]"
      @click="$router.push('/collections')"
    >
      <Transition name="banner-fade">
        <img
          :key="currentBanner"
          :src="currentBanner"
          alt="SolHer Product"
          class="absolute inset-0 object-cover w-full h-full transition-transform duration-1000 hover:scale-105"
        />
      </Transition>
    </div>

    <div v-reveal class="max-w-4xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-6 text-2xl font-bold tracking-tight text-black md:text-3xl">
        {{ $t("home.title_one") }}
      </h2>
      <p class="text-sm font-light leading-relaxed text-gray-700 md:text-base">
        {{ $t("home.description_one") }}
      </p>
    </div>

    <div v-reveal class="grid w-full grid-cols-1 overflow-hidden md:grid-cols-2">
      <div
        class="relative overflow-hidden cursor-pointer group"
        @click="navigateToSpecificProduct('ZAHARA MOCCA')"
      >
        <img
          src="../../assets/DSCF2648.jpg"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >{{ $t("home.discover_product_one") }}</span
          >
        </div>
      </div>

      <div
        class="relative overflow-hidden cursor-pointer group"
        @click="navigateToSpecificProduct('AUREVE CLUTCH ESPRESSO BROWN')"
      >
        <img
          src="../../assets/DSCF7586.jpg"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >{{ $t("home.discover_product_two") }}</span
          >
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="max-w-4xl px-6 py-16 mx-auto text-center border-b border-gray-100 md:py-24"
    >
      <h2 class="mb-8 text-xl font-medium leading-snug text-black md:text-2xl">
        {{ $t("home.title_two_first") }} <br />{{ $t("home.title_two_two") }}
      </h2>

      <router-link
        to="/collections"
        class="inline-block bg-[#1A1A1A] hover:bg-black px-10 py-4 font-semibold text-white text-xs uppercase tracking-[0.2em] transition shadow-xl"
      >
        {{ $t("home.shop_now_btn") }}
      </router-link>
    </div>

    <div
      v-if="!isLoading && state.trendingProducts?.length > 0"
      v-reveal
      class="w-full px-6 py-20 border-b border-gray-200 bg-gray-50"
    >
      <div class="mx-auto max-w-[1600px]">
        <div class="flex items-end justify-between mb-10">
          <div>
            <h3 class="font-serif text-3xl italic font-light text-red-700 md:text-4xl">
              Trending Now
            </h3>
            <p class="mt-2 text-xs font-bold tracking-widest text-gray-500 uppercase">
              Our most loved pieces this week
            </p>
          </div>
          <router-link
            to="/collections"
            class="hidden text-xs font-bold tracking-widest underline uppercase transition md:block hover:text-red-600"
            >View All</router-link
          >
        </div>

        <div class="flex gap-4 pb-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.trendingProducts"
            :key="'trend-' + p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[240px] md:w-[300px] cursor-pointer"
          >
            <div
              class="relative mb-4 overflow-hidden bg-white border border-gray-100 shadow-sm rounded-xl"
            >
              <img
                :src="p.image"
                class="w-full h-[300px] md:h-[380px] object-cover group-hover:scale-105 transition-transform duration-700"
                loading="lazy"
              />
              <div
                class="absolute top-3 left-3 bg-black text-white px-3 py-1 rounded-full text-[9px] font-bold uppercase tracking-widest shadow-md"
              >
                Hot
              </div>
            </div>
            <h4
              class="text-xs font-bold tracking-widest text-gray-900 uppercase truncate"
            >
              {{ p.name }}
            </h4>
            <div class="flex items-center gap-2 mt-1">
              <p v-if="p.discount_price" class="text-sm font-bold text-red-600">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
              <p
                :class="
                  p.discount_price
                    ? 'text-[10px] text-gray-400 line-through'
                    : 'font-bold text-sm text-gray-600'
                "
              >
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 py-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 1 - Goddess Of The Sun
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeOne"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 2 - The Red Chapter Collection
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeTwo"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 3 - The Raya Heirloom
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeThree"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 4 - In Between Us
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeFour"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Leather Belt
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.leatherBelt"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full py-24 bg-white border-t border-gray-100">
      <div class="px-6 mx-auto max-w-[1600px]">
        <div v-reveal class="mb-16 text-center">
          <h3
            class="mb-4 font-serif text-3xl italic font-light text-gray-900 md:text-4xl"
          >
            {{ $t("home.difference_title") }}
          </h3>
          <p class="text-xs font-bold tracking-widest text-gray-500 uppercase">
            {{ $t("home.difference_subtitle") }}
          </p>
        </div>

        <div
          v-reveal
          class="grid grid-cols-1 gap-12 md:grid-cols-2 lg:grid-cols-4 md:gap-8"
        >
          <div class="flex flex-col items-center text-center group">
            <div
              class="flex items-center justify-center w-20 h-20 mb-6 text-gray-900 transition-transform duration-500 rounded-full bg-gray-50 group-hover:scale-110 group-hover:bg-black group-hover:text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M14.121 14.121L19 19m-7-7l7-7m-7 7l-2.879 2.879M12 12L9.121 9.121m0 5.758a3 3 0 10-4.243 4.243 3 3 0 004.243-4.243zm0-5.758a3 3 0 10-4.243-4.243 3 3 0 004.243 4.243z"
                />
              </svg>
            </div>
            <h4 class="mb-3 text-sm font-bold tracking-widest text-gray-900 uppercase">
              {{ $t("home.value_1_title") }}
            </h4>
            <p class="text-sm font-light leading-relaxed text-gray-600">
              {{ $t("home.value_1_desc") }}
            </p>
          </div>

          <div class="flex flex-col items-center text-center group">
            <div
              class="flex items-center justify-center w-20 h-20 mb-6 text-gray-900 transition-transform duration-500 rounded-full bg-gray-50 group-hover:scale-110 group-hover:bg-black group-hover:text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z"
                />
              </svg>
            </div>
            <h4 class="mb-3 text-sm font-bold tracking-widest text-gray-900 uppercase">
              {{ $t("home.value_2_title") }}
            </h4>
            <p class="text-sm font-light leading-relaxed text-gray-600">
              {{ $t("home.value_2_desc") }}
            </p>
          </div>

          <div class="flex flex-col items-center text-center group">
            <div
              class="flex items-center justify-center w-20 h-20 mb-6 text-gray-900 transition-transform duration-500 rounded-full bg-gray-50 group-hover:scale-110 group-hover:bg-black group-hover:text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"
                />
              </svg>
            </div>
            <h4 class="mb-3 text-sm font-bold tracking-widest text-gray-900 uppercase">
              {{ $t("home.value_3_title") }}
            </h4>
            <p class="text-sm font-light leading-relaxed text-gray-600">
              {{ $t("home.value_3_desc") }}
            </p>
          </div>

          <div class="flex flex-col items-center text-center group">
            <div
              class="flex items-center justify-center w-20 h-20 mb-6 text-gray-900 transition-transform duration-500 rounded-full bg-gray-50 group-hover:scale-110 group-hover:bg-black group-hover:text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"
                />
              </svg>
            </div>
            <h4 class="mb-3 text-sm font-bold tracking-widest text-gray-900 uppercase">
              {{ $t("home.value_4_title") }}
            </h4>
            <p class="text-sm font-light leading-relaxed text-gray-600">
              {{ $t("home.value_4_desc") }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <div
      v-if="publicReviews.length > 0"
      class="w-full px-6 py-24 bg-[#FAFAFA] border-t border-gray-100"
    >
      <div class="mx-auto max-w-[1600px]">
        <div v-reveal class="flex flex-col items-center justify-center mb-12 text-center">
          <h3
            class="mb-4 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
          >
            Loved By Our Clients
          </h3>
          <p class="text-xs font-bold tracking-widest text-gray-500 uppercase">
            Discover what they say about our premium pieces
          </p>
        </div>

        <div v-if="isLoadingReviews" class="flex justify-center w-full">
          <div
            class="w-8 h-8 border-4 border-gray-300 rounded-full border-t-black animate-spin"
          ></div>
        </div>

        <div
          v-else
          v-reveal
          class="flex gap-6 pb-8 overflow-x-auto snap-x snap-mandatory scrollbar-hide"
        >
          <div
            v-for="review in publicReviews"
            :key="'rev-' + review.id"
            class="flex-shrink-0 w-[300px] md:w-[380px] p-8 bg-white border border-gray-100 shadow-sm snap-center rounded-xl flex flex-col justify-between"
          >
            <div>
              <div class="flex items-center gap-1 mb-4 text-yellow-400">
                <svg
                  v-for="i in 5"
                  :key="i"
                  :class="
                    i <= review.rating ? 'fill-current' : 'text-gray-200 fill-current'
                  "
                  class="w-4 h-4"
                  viewBox="0 0 20 20"
                >
                  <path
                    d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"
                  />
                </svg>
              </div>

              <p
                class="mb-6 text-sm italic font-light leading-relaxed text-gray-700 line-clamp-4"
              >
                "{{ review.comment }}"
              </p>

              <div
                v-if="review.images && review.images.length > 0"
                class="flex gap-2 mb-6"
              >
                <img
                  v-for="(img, index) in review.images.slice(0, 3)"
                  :key="index"
                  :src="img"
                  class="object-cover w-12 h-12 border border-gray-200 rounded-md cursor-pointer hover:opacity-80"
                  alt="Review picture"
                />
              </div>
            </div>

            <div class="flex items-center gap-3 pt-4 border-t border-gray-100">
              <div
                class="flex items-center justify-center w-10 h-10 font-serif text-lg font-bold text-gray-800 bg-gray-100 rounded-full"
              >
                {{
                  review.user?.first_name
                    ? review.user.first_name.charAt(0).toUpperCase()
                    : "S"
                }}
              </div>
              <div class="flex-1 overflow-hidden">
                <p class="text-xs font-bold text-gray-900 uppercase truncate">
                  {{ review.user?.first_name || "Verified Buyer" }}
                </p>
                <p class="text-[10px] text-gray-500 truncate mt-0.5">
                  Purchased:
                  <span
                    class="font-medium text-gray-700 cursor-pointer hover:underline"
                    @click="$router.push(`/products/${review.product?.slug}`)"
                    >{{ review.product?.name }}</span
                  >
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="relative w-full h-[300px] md:h-[500px] overflow-hidden cursor-pointer group"
      @click="navigateToSpecificProduct('RED CHARM')"
    >
      <img
        src="../../assets/home_lastimage.jpg"
        alt="Premium Materials"
        class="object-cover w-full h-full transition-transform duration-1000 group-hover:scale-105"
      />
      <div
        class="absolute inset-0 flex items-end p-8 bg-gradient-to-t from-black/60 to-transparent md:p-16"
      >
        <h2
          class="max-w-md font-serif text-2xl font-light text-white transition-transform duration-500 translate-y-4 md:text-5xl group-hover:translate-y-0"
        >
          {{ $t("home.cta_section_one") }} <br />{{ $t("home.cta_section_two") }}
        </h2>
      </div>
    </div>

    <Transition
      enter-active-class="transition duration-700 ease-out"
      enter-from-class="scale-95 translate-y-10 opacity-0"
      enter-to-class="scale-100 translate-y-0 opacity-100"
      leave-active-class="transition duration-500 ease-in"
      leave-from-class="scale-100 opacity-100"
      leave-to-class="scale-95 opacity-0"
    >
      <div
        v-if="showPromoPopup"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/50 backdrop-blur-sm px-4"
        @click.self="closePopup"
      >
        <div
          class="relative flex flex-col w-full max-w-3xl overflow-hidden bg-white shadow-2xl md:flex-row"
        >
          <button
            @click="closePopup"
            class="absolute z-10 text-gray-500 transition top-3 right-3 hover:text-black"
          >
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="1.5"
                d="M6 18L18 6M6 6l12 12"
              ></path>
            </svg>
          </button>

          <div class="relative hidden bg-gray-200 md:block md:w-1/2">
            <img
              src="../../assets/DSCF2551.jpg"
              alt="Solher Bags"
              class="object-cover w-full h-full"
            />
          </div>

          <div
            class="flex flex-col items-center justify-center w-full px-6 py-8 overflow-y-auto text-center md:px-8 md:py-10 md:w-1/2 custom-scrollbar"
          >
            <img
              src="../../assets/solherbrandbook.png"
              alt="Solher Logo"
              class="object-contain h-8 mb-8 md:h-10 opacity-90"
            />

            <h2
              class="text-[28px] md:text-[34px] font-serif text-[#111] mb-4 tracking-tight leading-tight"
            >
              <span class="font-bold">{{ $t("home.popup_first_cta") }}</span> <br />
              <span class="font-extrabold whitespace-nowrap"
                >{{ $t("home.popup_price_section_one") }}&nbsp;{{
                  $t("home.popup_price_section_two")
                }}&nbsp;{{ $t("home.popup_price_section_three") }}</span
              ><br />
              <span class="font-bold">{{ $t("home.popup_second_cta") }}</span>
            </h2>

            <p class="text-[15px] md:text-[16px] text-gray-800 mb-6 font-serif">
              {{ $t("home.popup_second_cta_section_two") }}
              <span class="font-bold whitespace-nowrap"
                >{{ $t("home.popup_minimum_price_first_section") }}&nbsp;{{
                  $t("home.popup_minimum_price_second_section")
                }}</span
              >
            </p>

            <p
              class="text-[12px] md:text-[13px] font-sans text-[#444] leading-relaxed mb-6 max-w-[280px]"
            >
              {{ $t("home.popup_third_cta") }}
            </p>

            <div class="w-full max-w-[320px]">
              <input
                type="email"
                v-model="promoEmail"
                :placeholder="$t('home.popup_enter_email')"
                class="w-full border border-black bg-white px-4 py-[14px] mb-3 text-[13px] font-sans focus:outline-none focus:ring-1 focus:ring-black placeholder-gray-400"
              />

              <button
                @click="claimPromo"
                class="w-full bg-black text-white font-bold uppercase tracking-widest text-[13px] md:text-[14px] py-4 hover:bg-gray-800 transition-colors shadow-md"
              >
                {{ $t("home.popup_claim_btn") }}
              </button>

              <p class="text-[11px] font-sans text-gray-500 mt-3 opacity-70">
                {{ $t("home.popup_fourth_cta") }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed, nextTick } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import { BASE_URL } from "../../config/api.js";
import { useProductStore } from "../../composables/useProductStore";
import Swal from "sweetalert2";
import { useI18n } from "vue-i18n";

import banner1 from "../../assets/first_banner.png";
import banner2 from "../../assets/second_banner.png";

const banners = [banner1, banner2];
const currentBannerIndex = ref(0);
const currentBanner = computed(() => banners[currentBannerIndex.value]);
let slideInterval = null;

const { state, fetchHomeData } = useProductStore();
const isLoading = ref(false);

const publicReviews = ref([]);
const isLoadingReviews = ref(false);

const promoEmail = ref("");
const isClaimingPromo = ref(false);

const showPromoPopup = ref(false);
const { t } = useI18n();

const convertToWIB = (dateString) => {
  if (!dateString) return null;
  const date = new Date(dateString);
  date.setHours(date.getHours() - 7);
  return date;
};

const currentCurrency = ref(localStorage.getItem("currency") || "IDR");

const updateCurrencyState = () => {
  currentCurrency.value = localStorage.getItem("currency") || "IDR";
};

const getDiscountStatus = (p) => {
  const discObj = getDiscountToDisplay(p);

  if (!p || !discObj || !discObj.value) {
    return { active: false, upcoming: false, expired: false };
  }

  const now = new Date();
  let active = true;
  let upcoming = false;
  let expired = false;

  if (p.discount_start_date) {
    const startDate = convertToWIB(p.discount_start_date);
    if (now < startDate) {
      active = false;
      upcoming = true;
    }
  }

  if (p.discount_end_date) {
    const endDate = convertToWIB(p.discount_end_date);
    if (now > endDate) {
      active = false;
      expired = true;
    }
  }

  return { active, upcoming, expired };
};

const getPriceToDisplay = (product) => {
  if (!product) return { value: 0, curr: "IDR" };
  const curr = currentCurrency.value;
  if (curr === "IDR") return { value: product.price, curr: "IDR" };

  const prices =
    typeof product.prices === "string"
      ? JSON.parse(product.prices)
      : product.prices || {};

  if (prices[curr]) {
    return { value: parseFloat(prices[curr]), curr: curr };
  }
  return { value: product.price, curr: "IDR" };
};

const getDiscountToDisplay = (product) => {
  if (!product) return null;
  const curr = currentCurrency.value;

  if (curr === "IDR") {
    return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
  }

  const discountPrices =
    typeof product.discount_prices === "string"
      ? JSON.parse(product.discount_prices)
      : product.discount_prices || {};

  if (discountPrices[curr]) {
    return { value: parseFloat(discountPrices[curr]), curr: curr };
  }
  return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
};

const formatCurrencyDisplay = (priceObj) => {
  if (!priceObj) return "";
  const { value, curr } = priceObj;

  const symbols = {
    USD: "$",
    SGD: "S$",
    EUR: "€",
    AUD: "A$",
    MYR: "RM",
    IDR: "Rp ",
  };

  const formatter = new Intl.NumberFormat(curr === "IDR" ? "id-ID" : "en-US", {
    minimumFractionDigits: curr === "IDR" ? 0 : 2,
    maximumFractionDigits: curr === "IDR" ? 0 : 2,
  });

  return `${symbols[curr] || curr + " "}${formatter.format(value)}`;
};

const calculateDynamicDiscount = (product) => {
  const priceObj = getPriceToDisplay(product);
  const discObj = getDiscountToDisplay(product);
  if (!priceObj || !discObj) return 0;

  return Math.round(((priceObj.value - discObj.value) / priceObj.value) * 100);
};

const vReveal = {
  mounted: (el) => {
    el.classList.add(
      "opacity-0",
      "translate-y-16",
      "transition-all",
      "duration-[1200ms]",
      "ease-out"
    );

    const observer = new IntersectionObserver(
      (entries, observerInstance) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            el.classList.remove("opacity-0", "translate-y-16");
            el.classList.add("opacity-100", "translate-y-0");
            observerInstance.unobserve(el);
          }
        });
      },
      {
        threshold: 0.15,
        rootMargin: "0px 0px -50px 0px",
      }
    );

    observer.observe(el);
  },
};

const router = useRouter();

const fetchLatestReviews = async () => {
  isLoadingReviews.value = true;
  try {
    const res = await axios.get(`${BASE_URL}/home/reviews`);
    publicReviews.value = res.data;
  } catch (error) {
    console.error("Gagal mengambil data review:", error);
  } finally {
    isLoadingReviews.value = false;
  }
};

const initData = async () => {
  if (!state.isHomeLoaded) {
    isLoading.value = true;
    await fetchHomeData();
    isLoading.value = false;
  } else {
    fetchHomeData();
  }

  fetchLatestReviews();
};

const navigateToSpecificProduct = async (query) => {
  try {
    const res = await axios.get(`${BASE_URL}/home/find-product`, {
      params: { query },
    });
    router.push(`/products/${res.data.slug || res.data.id}`);
  } catch (err) {
    console.error("Product link broken or not found");
  }
};

const closePopup = () => {
  showPromoPopup.value = false;
};

const claimPromo = async () => {
  if (!promoEmail.value) {
    return Swal.fire({
      toast: true,
      position: "top-end",
      icon: "warning",
      title: "Please enter your email",
      showConfirmButton: false,
      timer: 3000,
    });
  }

  isClaimingPromo.value = true;
  try {
    const res = await axios.post(`${BASE_URL}/promo/claim`, {
      email: promoEmail.value,
    });

    Swal.fire({
      icon: "success",
      title: "Promo Claimed!",
      text: `We've sent the exclusive promo code to ${promoEmail.value}. Check your inbox or spam folder!`,
      confirmButtonColor: "#000",
    });

    closePopup();

    const isLoggedIn = localStorage.getItem("token");
    if (!isLoggedIn) {
      router.push("/register");
    }
  } catch (error) {
    Swal.fire({
      toast: true,
      position: "top-end",
      icon: "error",
      title: error.response?.data?.message || "Failed to claim promo",
      showConfirmButton: false,
      timer: 4000,
    });
  } finally {
    isClaimingPromo.value = false;
  }
};

onMounted(() => {
  initData();

  slideInterval = setInterval(() => {
    currentBannerIndex.value = (currentBannerIndex.value + 1) % banners.length;
  }, 4000);

  nextTick(() => {
    setTimeout(() => {
      showPromoPopup.value = true;
    }, 50);
  });

  window.addEventListener("currency-changed", updateCurrencyState);
  window.addEventListener("storage", (e) => {
    if (e.key === "currency") updateCurrencyState();
  });
});

onUnmounted(() => {
  if (slideInterval) clearInterval(slideInterval);
  window.removeEventListener("currency-changed", updateCurrencyState);
});
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
  overscroll-behavior-x: contain;
  -webkit-overflow-scrolling: touch;
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

.contain {
  contain: layout paint;
}

.banner-fade-enter-active,
.banner-fade-leave-active {
  transition: opacity 1s ease-in-out;
}
.banner-fade-enter-from,
.banner-fade-leave-to {
  opacity: 0;
}
</style>
-->

<!-- <template>
  <section class="w-full overflow-x-hidden bg-white">
    <div
      v-reveal
      class="relative w-full max-w-[1600px] mx-auto aspect-[2/1] overflow-hidden cursor-pointer bg-gray-100 mt-[20px]"
      @click="$router.push('/collections')"
    >
      <Transition name="banner-fade">
        <img
          :key="currentBanner"
          :src="currentBanner"
          alt="SolHer Product"
          class="absolute inset-0 object-cover w-full h-full transition-transform duration-1000 hover:scale-105"
        />
      </Transition>
    </div>

    <div v-reveal class="max-w-4xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-6 text-2xl font-bold tracking-tight text-black md:text-3xl">
        {{ $t("home.title_one") }}
      </h2>
      <p class="text-sm font-light leading-relaxed text-gray-700 md:text-base">
        {{ $t("home.description_one") }}
      </p>
    </div>

    <div v-reveal class="grid w-full grid-cols-1 overflow-hidden md:grid-cols-2">
      <div
        class="relative overflow-hidden cursor-pointer group"
        @click="navigateToSpecificProduct('ZAHARA MOCCA')"
      >
        <img
          src="../../assets/DSCF2648.jpg"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >{{ $t("home.discover_product_one") }}</span
          >
        </div>
      </div>

      <div
        class="relative overflow-hidden cursor-pointer group"
        @click="navigateToSpecificProduct('AC001')"
      >
        <img
          src="../../assets/DSCF7586.jpg"
          class="w-full h-[400px] md:h-full object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-opacity opacity-0 bg-black/20 group-hover:opacity-100"
        >
          <span
            class="px-6 py-3 text-xs font-bold tracking-widest text-black uppercase bg-white rounded-full shadow-lg"
            >AUREVE</span
          >
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="max-w-4xl px-6 py-16 mx-auto text-center border-b border-gray-100 md:py-24"
    >
      <h2 class="mb-8 text-xl font-medium leading-snug text-black md:text-2xl">
        {{ $t("home.title_two_first") }} <br />{{ $t("home.title_two_two") }}
      </h2>

      <router-link
        to="/collections"
        class="inline-block bg-[#1A1A1A] hover:bg-black px-10 py-4 font-semibold text-white text-xs uppercase tracking-[0.2em] transition shadow-xl"
      >
        {{ $t("home.shop_now_btn") }}
      </router-link>
    </div>

    <div
      v-if="!isLoading && state.trendingProducts?.length > 0"
      v-reveal
      class="w-full px-6 py-20 border-b border-gray-200 bg-gray-50"
    >
      <div class="mx-auto max-w-[1600px]">
        <div class="flex items-end justify-between mb-10">
          <div>
            <h3 class="font-serif text-3xl italic font-light text-red-700 md:text-4xl">
              Trending Now
            </h3>
            <p class="mt-2 text-xs font-bold tracking-widest text-gray-500 uppercase">
              Our most loved pieces this week
            </p>
          </div>
          <router-link
            to="/collections"
            class="hidden text-xs font-bold tracking-widest underline uppercase transition md:block hover:text-red-600"
            >View All</router-link
          >
        </div>

        <div class="flex gap-4 pb-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.trendingProducts"
            :key="'trend-' + p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[240px] md:w-[300px] cursor-pointer"
          >
            <div
              class="relative mb-4 overflow-hidden bg-white border border-gray-100 shadow-sm rounded-xl"
            >
              <img
                :src="p.image"
                class="w-full h-[300px] md:h-[380px] object-cover group-hover:scale-105 transition-transform duration-700"
                loading="lazy"
              />
              <div
                class="absolute top-3 left-3 bg-black text-white px-3 py-1 rounded-full text-[9px] font-bold uppercase tracking-widest shadow-md"
              >
                Hot
              </div>
            </div>
            <h4
              class="text-xs font-bold tracking-widest text-gray-900 uppercase truncate"
            >
              {{ p.name }}
            </h4>
            <div class="flex items-center gap-2 mt-1">
              <p v-if="p.discount_price" class="text-sm font-bold text-red-600">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
              <p
                :class="
                  p.discount_price
                    ? 'text-[10px] text-gray-400 line-through'
                    : 'font-bold text-sm text-gray-600'
                "
              >
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 py-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 1 - Goddess Of The Sun
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeOne"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 2 - The Red Chapter Collection
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeTwo"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 3 - The Raya Heirloom
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeThree"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Volume 4 - In Between Us
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.volumeFour"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 pb-24">
      <div class="mx-auto max-w-[1600px]">
        <h3
          v-reveal
          class="mb-10 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
        >
          Leather Belt
        </h3>

        <div v-if="isLoading" class="flex gap-4 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[300px] md:w-[380px] animate-pulse"
          >
            <div class="bg-gray-200 mb-4 w-full h-[350px] md:h-[450px]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200"></div>
            <div class="w-1/4 h-3 bg-gray-200"></div>
          </div>
        </div>

        <div v-else v-reveal class="flex gap-4 overflow-x-auto scrollbar-hide">
          <div
            v-for="p in state.leatherBelt"
            :key="p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[300px] md:w-[380px] cursor-pointer"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-100">
              <img
                :src="p.image"
                class="w-full h-[350px] md:h-[450px] object-cover group-hover:scale-110 transition-transform duration-700"
                loading="lazy"
              />
              <div
                v-if="p.stock < 5"
                class="absolute bottom-3 left-3 bg-amber-100 text-amber-800 px-2 py-1 text-[9px] font-bold uppercase tracking-widest rounded shadow-sm"
              >
                Only {{ p.stock }} left
              </div>
            </div>
            <h4 class="text-[10px] text-gray-500 uppercase tracking-widest">
              {{ p.name }}
            </h4>
            <div v-if="getDiscountStatus(p).active">
              <p class="text-sm font-bold text-red-600 md:text-base">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
            </div>
            <div v-else>
              <p class="font-medium text-black">
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full py-24 bg-white border-t border-gray-100">
      <div class="px-6 mx-auto max-w-[1600px]">
        <div v-reveal class="mb-16 text-center">
          <h3
            class="mb-4 font-serif text-3xl italic font-light text-gray-900 md:text-4xl"
          >
            {{ $t("home.difference_title") }}
          </h3>
          <p class="text-xs font-bold tracking-widest text-gray-500 uppercase">
            {{ $t("home.difference_subtitle") }}
          </p>
        </div>

        <div
          v-reveal
          class="grid grid-cols-1 gap-12 md:grid-cols-2 lg:grid-cols-4 md:gap-8"
        >
          <div class="flex flex-col items-center text-center group">
            <div
              class="flex items-center justify-center w-20 h-20 mb-6 text-gray-900 transition-transform duration-500 rounded-full bg-gray-50 group-hover:scale-110 group-hover:bg-black group-hover:text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M14.121 14.121L19 19m-7-7l7-7m-7 7l-2.879 2.879M12 12L9.121 9.121m0 5.758a3 3 0 10-4.243 4.243 3 3 0 004.243-4.243zm0-5.758a3 3 0 10-4.243-4.243 3 3 0 004.243 4.243z"
                />
              </svg>
            </div>
            <h4 class="mb-3 text-sm font-bold tracking-widest text-gray-900 uppercase">
              {{ $t("home.value_1_title") }}
            </h4>
            <p class="text-sm font-light leading-relaxed text-gray-600">
              {{ $t("home.value_1_desc") }}
            </p>
          </div>

          <div class="flex flex-col items-center text-center group">
            <div
              class="flex items-center justify-center w-20 h-20 mb-6 text-gray-900 transition-transform duration-500 rounded-full bg-gray-50 group-hover:scale-110 group-hover:bg-black group-hover:text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z"
                />
              </svg>
            </div>
            <h4 class="mb-3 text-sm font-bold tracking-widest text-gray-900 uppercase">
              {{ $t("home.value_2_title") }}
            </h4>
            <p class="text-sm font-light leading-relaxed text-gray-600">
              {{ $t("home.value_2_desc") }}
            </p>
          </div>

          <div class="flex flex-col items-center text-center group">
            <div
              class="flex items-center justify-center w-20 h-20 mb-6 text-gray-900 transition-transform duration-500 rounded-full bg-gray-50 group-hover:scale-110 group-hover:bg-black group-hover:text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"
                />
              </svg>
            </div>
            <h4 class="mb-3 text-sm font-bold tracking-widest text-gray-900 uppercase">
              {{ $t("home.value_3_title") }}
            </h4>
            <p class="text-sm font-light leading-relaxed text-gray-600">
              {{ $t("home.value_3_desc") }}
            </p>
          </div>

          <div class="flex flex-col items-center text-center group">
            <div
              class="flex items-center justify-center w-20 h-20 mb-6 text-gray-900 transition-transform duration-500 rounded-full bg-gray-50 group-hover:scale-110 group-hover:bg-black group-hover:text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"
                />
              </svg>
            </div>
            <h4 class="mb-3 text-sm font-bold tracking-widest text-gray-900 uppercase">
              {{ $t("home.value_4_title") }}
            </h4>
            <p class="text-sm font-light leading-relaxed text-gray-600">
              {{ $t("home.value_4_desc") }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <div
      v-if="publicReviews.length > 0"
      class="w-full px-6 py-24 bg-[#FAFAFA] border-t border-gray-100"
    >
      <div class="mx-auto max-w-[1600px]">
        <div v-reveal class="flex flex-col items-center justify-center mb-12 text-center">
          <h3
            class="mb-4 font-serif text-3xl italic font-light text-gray-800 md:text-4xl"
          >
            {{ $t("home.loved_by_our_clients") }}
          </h3>
          <p class="text-xs font-bold tracking-widest text-gray-500 uppercase">
            {{ $t("home.discover_what_they_say_about_our_premium_pieces") }}
          </p>
        </div>

        <div v-if="isLoadingReviews" class="flex justify-center w-full">
          <div
            class="w-8 h-8 border-4 border-gray-300 rounded-full border-t-black animate-spin"
          ></div>
        </div>

        <div
          v-else
          v-reveal
          class="flex gap-6 pb-8 overflow-x-auto snap-x snap-mandatory scrollbar-hide"
        >
          <div
            v-for="review in publicReviews"
            :key="'rev-' + review.id"
            class="flex-shrink-0 w-[300px] md:w-[380px] p-8 bg-white border border-gray-100 shadow-sm snap-center rounded-xl flex flex-col justify-between"
          >
            <div>
              <div class="flex items-center gap-1 mb-4 text-yellow-400">
                <svg
                  v-for="i in 5"
                  :key="i"
                  :class="
                    i <= review.rating ? 'fill-current' : 'text-gray-200 fill-current'
                  "
                  class="w-4 h-4"
                  viewBox="0 0 20 20"
                >
                  <path
                    d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"
                  />
                </svg>
              </div>

              <p
                class="mb-6 text-sm italic font-light leading-relaxed text-gray-700 line-clamp-4"
              >
                "{{ review.comment }}"
              </p>

              <div
                v-if="review.images && review.images.length > 0"
                class="flex gap-2 mb-6"
              >
                <img
                  v-for="(img, index) in review.images.slice(0, 3)"
                  :key="index"
                  :src="img"
                  class="object-cover w-12 h-12 border border-gray-200 rounded-md cursor-pointer hover:opacity-80"
                  alt="Review picture"
                />
              </div>
            </div>

            <div class="flex items-center gap-3 pt-4 border-t border-gray-100">
              <div
                class="flex items-center justify-center w-10 h-10 font-serif text-lg font-bold text-gray-800 bg-gray-100 rounded-full"
              >
                {{
                  review.user?.first_name
                    ? review.user.first_name.charAt(0).toUpperCase()
                    : "S"
                }}
              </div>
              <div class="flex-1 overflow-hidden">
                <p class="text-xs font-bold text-gray-900 uppercase truncate">
                  {{ review.user?.first_name || "Verified Buyer" }}
                </p>
                <p class="text-[10px] text-gray-500 truncate mt-0.5">
                  Purchased:
                  <span
                    class="font-medium text-gray-700 cursor-pointer hover:underline"
                    @click="$router.push(`/products/${review.product?.slug}`)"
                    >{{ review.product?.name }}</span
                  >
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="relative w-full h-[300px] md:h-[500px] overflow-hidden cursor-pointer group"
      @click="navigateToSpecificProduct('RED CHARM')"
    >
      <img
        src="../../assets/home_lastimage.jpg"
        alt="Premium Materials"
        class="object-cover w-full h-full transition-transform duration-1000 group-hover:scale-105"
      />
      <div
        class="absolute inset-0 flex items-end p-8 bg-gradient-to-t from-black/60 to-transparent md:p-16"
      >
        <h2
          class="max-w-md font-serif text-2xl font-light text-white transition-transform duration-500 translate-y-4 md:text-5xl group-hover:translate-y-0"
        >
          {{ $t("home.cta_section_one") }} <br />{{ $t("home.cta_section_two") }}
        </h2>
      </div>
    </div>

    <Transition
      enter-active-class="transition duration-700 ease-out"
      enter-from-class="scale-95 translate-y-10 opacity-0"
      enter-to-class="scale-100 translate-y-0 opacity-100"
      leave-active-class="transition duration-500 ease-in"
      leave-from-class="scale-100 opacity-100"
      leave-to-class="scale-95 opacity-0"
    >
      <div
        v-if="showPromoPopup"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/50 backdrop-blur-sm px-4"
        @click.self="closePopup"
      >
        <div
          v-if="ACTIVE_POPUP === 'merdeka'"
          class="relative flex flex-col w-full max-w-[850px] max-h-[100vh] overflow-hidden bg-white shadow-2xl md:flex-row rounded-xl md:rounded-none"
        >
          <button
            @click="closePopup"
            class="absolute z-20 text-gray-400 transition top-4 right-4 hover:text-black"
          >
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="1.5"
                d="M6 18L18 6M6 6l12 12"
              ></path>
            </svg>
          </button>

          <div class="relative hidden bg-gray-100 md:block md:w-1/2">
            <img
              src="../../assets/DSCF2474.jpg"
              alt="Merdeka Campaign"
              class="object-cover w-full h-full"
            />
          </div>

          <div
            class="flex flex-col items-center justify-center w-full px-8 py-12 text-center bg-white md:px-12 md:py-16 md:w-1/2"
          >
            <img
              src="../../assets/solherbrandbook.png"
              alt="Solher Logo"
              class="object-contain h-8 mb-6 md:h-10 opacity-90"
            />

            <h2
              class="text-3xl md:text-[38px] font-serif text-[#111] mb-5 tracking-tight leading-[1.15] font-black"
            >
              <div class="flex items-center justify-center gap-3 mb-1">
                <svg viewBox="0 0 36 30" class="w-8 h-auto drop-shadow-sm opacity-90">
                  <path
                    d="M 0 3 C 12 0, 24 6, 36 3 L 36 15 C 24 18, 12 12, 0 15 Z"
                    fill="#ed2939"
                  />

                  <path
                    d="M 0 15 C 12 12, 24 18, 36 15 L 36 27 C 24 30, 12 24, 0 27 Z"
                    fill="#ffffff"
                  />
                </svg>
                <span>Celebrate</span>
              </div>
              Independence<br />With 17% Off
            </h2>

            <p
              class="text-[14px] md:text-[15px] text-gray-900 font-medium mb-6 leading-snug"
            >
              Up to
              <strong class="font-black text-black">Rp500,000</strong> off, with
              minimum<br />
              purchase of Rp699,000
            </p>

            <p
              class="text-[13px] text-gray-800 leading-[1.6] mb-8 w-full max-w-[340px] mx-auto"
            >
              This Independence Day, we're celebrating<br />
              the women who carry their own kind of<br />
              freedom — quietly, gracefully, every day.<br />
              Enjoy 17% off sitewide, today only.
            </p>

            <div class="w-full max-w-[320px] mx-auto">
              <input
                type="email"
                v-model="promoEmail"
                placeholder="Enter your email to unlock your offer..."
                class="w-full border border-black bg-white px-4 py-3.5 mb-4 text-[13px] font-sans focus:outline-none focus:ring-1 focus:ring-black placeholder-gray-400 transition-all text-left"
              />
              <button
                @click="claimPromo"
                class="w-full bg-black text-white font-black uppercase tracking-widest text-[12px] md:text-[13px] py-4 hover:bg-gray-800 transition-colors shadow-lg"
              >
                CLAIM MY INDEPENDENCE DISCOUNT
              </button>
              <p class="text-[10px] font-sans text-gray-400 mt-4 tracking-wide">
                No spam. Only the good stuff.
              </p>
            </div>
          </div>
        </div>

        <div
          v-else-if="ACTIVE_POPUP === 'default'"
          class="relative flex flex-col w-full max-w-3xl overflow-hidden bg-white shadow-2xl md:flex-row"
        >
          <button
            @click="closePopup"
            class="absolute z-10 text-gray-500 transition top-3 right-3 hover:text-black"
          >
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="1.5"
                d="M6 18L18 6M6 6l12 12"
              ></path>
            </svg>
          </button>

          <div class="relative hidden bg-gray-200 md:block md:w-1/2">
            <img
              src="../../assets/DSCF2551.jpg"
              alt="Solher Bags"
              class="object-cover w-full h-full"
            />
          </div>

          <div
            class="flex flex-col items-center justify-center w-full px-6 py-8 overflow-y-auto text-center md:px-8 md:py-10 md:w-1/2 custom-scrollbar"
          >
            <img
              src="../../assets/solherbrandbook.png"
              alt="Solher Logo"
              class="object-contain h-8 mb-8 md:h-10 opacity-90"
            />

            <h2
              class="text-[28px] md:text-[34px] font-serif text-[#111] mb-4 tracking-tight leading-tight"
            >
              <span class="font-bold">{{ $t("home.popup_first_cta") }}</span>
              <br />
              <span class="font-extrabold whitespace-nowrap"
                >{{ $t("home.popup_price_section_one") }}&nbsp;{{
                  $t("home.popup_price_section_two")
                }}&nbsp;{{ $t("home.popup_price_section_three") }}</span
              ><br />
              <span class="font-bold">{{ $t("home.popup_second_cta") }}</span>
            </h2>

            <p class="text-[15px] md:text-[16px] text-gray-800 mb-6 font-serif">
              {{ $t("home.popup_second_cta_section_two") }}
              <span class="font-bold whitespace-nowrap"
                >{{ $t("home.popup_minimum_price_first_section") }}&nbsp;{{
                  $t("home.popup_minimum_price_second_section")
                }}</span
              >
            </p>

            <p
              class="text-[12px] md:text-[13px] font-sans text-[#444] leading-relaxed mb-6 max-w-[280px]"
            >
              {{ $t("home.popup_third_cta") }}
            </p>

            <div class="w-full max-w-[320px]">
              <input
                type="email"
                v-model="promoEmail"
                :placeholder="$t('home.popup_enter_email')"
                class="w-full border border-black bg-white px-4 py-[14px] mb-3 text-[13px] font-sans focus:outline-none focus:ring-1 focus:ring-black placeholder-gray-400"
              />

              <button
                @click="claimPromo"
                class="w-full bg-black text-white font-bold uppercase tracking-widest text-[13px] md:text-[14px] py-4 hover:bg-gray-800 transition-colors shadow-md"
              >
                {{ $t("home.popup_claim_btn") }}
              </button>

              <p class="text-[11px] font-sans text-gray-500 mt-3 opacity-70">
                {{ $t("home.popup_fourth_cta") }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed, nextTick } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import { BASE_URL } from "../../config/api.js";
import { useProductStore } from "../../composables/useProductStore";
import Swal from "sweetalert2";
import { useI18n } from "vue-i18n";

import banner1 from "../../assets/first_banner.png";
import banner2 from "../../assets/second_banner.png";
// import banner3 from "../../assets/third_banner.jpg";

// 👇 KONFIGURASI TIPE POPUP (Ganti 'merdeka' ke 'dfault' untuk mengembalikan ke popup awal) 👇
const ACTIVE_POPUP = ref("default");
const banners = [banner1, banner2];
const currentBannerIndex = ref(0);
const currentBanner = computed(() => banners[currentBannerIndex.value]);
let slideInterval = null;

const { state, fetchHomeData } = useProductStore();
const isLoading = ref(false);

const publicReviews = ref([]);
const isLoadingReviews = ref(false);

const promoEmail = ref("");
const isClaimingPromo = ref(false);

const showPromoPopup = ref(false);
const { t } = useI18n();

const convertToWIB = (dateString) => {
  if (!dateString) return null;
  const date = new Date(dateString);
  date.setHours(date.getHours() - 7);
  return date;
};

const currentCurrency = ref(localStorage.getItem("currency") || "IDR");

const updateCurrencyState = () => {
  currentCurrency.value = localStorage.getItem("currency") || "IDR";
};

const getDiscountStatus = (p) => {
  const discObj = getDiscountToDisplay(p);

  if (!p || !discObj || !discObj.value) {
    return { active: false, upcoming: false, expired: false };
  }

  const now = new Date();
  let active = true;
  let upcoming = false;
  let expired = false;

  if (p.discount_start_date) {
    const startDate = convertToWIB(p.discount_start_date);
    if (now < startDate) {
      active = false;
      upcoming = true;
    }
  }

  if (p.discount_end_date) {
    const endDate = convertToWIB(p.discount_end_date);
    if (now > endDate) {
      active = false;
      expired = true;
    }
  }

  return { active, upcoming, expired };
};

const getPriceToDisplay = (product) => {
  if (!product) return { value: 0, curr: "IDR" };
  const curr = currentCurrency.value;
  if (curr === "IDR") return { value: product.price, curr: "IDR" };

  const prices =
    typeof product.prices === "string"
      ? JSON.parse(product.prices)
      : product.prices || {};

  if (prices[curr]) {
    return { value: parseFloat(prices[curr]), curr: curr };
  }
  return { value: product.price, curr: "IDR" };
};

const getDiscountToDisplay = (product) => {
  if (!product) return null;
  const curr = currentCurrency.value;

  if (curr === "IDR") {
    return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
  }

  const discountPrices =
    typeof product.discount_prices === "string"
      ? JSON.parse(product.discount_prices)
      : product.discount_prices || {};

  if (discountPrices[curr]) {
    return { value: parseFloat(discountPrices[curr]), curr: curr };
  }
  return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
};

const formatCurrencyDisplay = (priceObj) => {
  if (!priceObj) return "";
  const { value, curr } = priceObj;

  const symbols = {
    USD: "$",
    SGD: "S$",
    EUR: "€",
    AUD: "A$",
    MYR: "RM",
    IDR: "Rp ",
  };

  const formatter = new Intl.NumberFormat(curr === "IDR" ? "id-ID" : "en-US", {
    minimumFractionDigits: curr === "IDR" ? 0 : 2,
    maximumFractionDigits: curr === "IDR" ? 0 : 2,
  });

  return `${symbols[curr] || curr + " "}${formatter.format(value)}`;
};

const calculateDynamicDiscount = (product) => {
  const priceObj = getPriceToDisplay(product);
  const discObj = getDiscountToDisplay(product);
  if (!priceObj || !discObj) return 0;

  return Math.round(((priceObj.value - discObj.value) / priceObj.value) * 100);
};

const vReveal = {
  mounted: (el) => {
    el.classList.add(
      "opacity-0",
      "translate-y-16",
      "transition-all",
      "duration-[1200ms]",
      "ease-out"
    );

    const observer = new IntersectionObserver(
      (entries, observerInstance) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            el.classList.remove("opacity-0", "translate-y-16");
            el.classList.add("opacity-100", "translate-y-0");
            observerInstance.unobserve(el);
          }
        });
      },
      {
        threshold: 0.15,
        rootMargin: "0px 0px -50px 0px",
      }
    );

    observer.observe(el);
  },
};

const router = useRouter();

const fetchLatestReviews = async () => {
  isLoadingReviews.value = true;
  try {
    const res = await axios.get(`${BASE_URL}/home/reviews`);
    publicReviews.value = res.data;
  } catch (error) {
    console.error("Gagal mengambil data review:", error);
  } finally {
    isLoadingReviews.value = false;
  }
};

const initData = async () => {
  if (!state.isHomeLoaded) {
    isLoading.value = true;
    await fetchHomeData();
    isLoading.value = false;
  } else {
    fetchHomeData();
  }

  fetchLatestReviews();
};

const navigateToSpecificProduct = async (query) => {
  try {
    const res = await axios.get(`${BASE_URL}/home/find-product`, {
      params: { query },
    });
    router.push(`/products/${res.data.slug || res.data.id}`);
  } catch (err) {
    console.error("Product link broken or not found");
  }
};

const closePopup = () => {
  showPromoPopup.value = false;
};

const claimPromo = async () => {
  if (!promoEmail.value) {
    return Swal.fire({
      toast: true,
      position: "top-end",
      icon: "warning",
      title: "Please enter your email",
      showConfirmButton: false,
      timer: 3000,
    });
  }

  isClaimingPromo.value = true;
  try {
    const payload = { email: promoEmail.value };

    // Mengirim nama campaign agar backend tahu promo mana yang harus diberikan
    if (ACTIVE_POPUP.value === "merdeka") {
      payload.campaign = "SOLHER17";
    }

    const res = await axios.post(`${BASE_URL}/promo/claim`, payload);

    Swal.fire({
      icon: "success",
      title: "Promo Claimed!",
      text: `We've sent the exclusive promo code to ${promoEmail.value}. Check your inbox or spam folder!`,
      confirmButtonColor: "#000",
    });

    closePopup();

    const isLoggedIn = localStorage.getItem("token");
    if (!isLoggedIn) {
      router.push("/register");
    }
  } catch (error) {
    Swal.fire({
      toast: true,
      position: "top-end",
      icon: "error",
      title: error.response?.data?.message || "Failed to claim promo",
      showConfirmButton: false,
      timer: 4000,
    });
  } finally {
    isClaimingPromo.value = false;
  }
};

onMounted(() => {
  initData();

  slideInterval = setInterval(() => {
    currentBannerIndex.value = (currentBannerIndex.value + 1) % banners.length;
  }, 4000);

  nextTick(() => {
    setTimeout(() => {
      showPromoPopup.value = true;
    }, 50);
  });

  window.addEventListener("currency-changed", updateCurrencyState);
  window.addEventListener("storage", (e) => {
    if (e.key === "currency") updateCurrencyState();
  });
});

onUnmounted(() => {
  if (slideInterval) clearInterval(slideInterval);
  window.removeEventListener("currency-changed", updateCurrencyState);
});
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
  overscroll-behavior-x: contain;
  -webkit-overflow-scrolling: touch;
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

.contain {
  contain: layout paint;
}

.banner-fade-enter-active,
.banner-fade-leave-active {
  transition: opacity 1s ease-in-out;
}
.banner-fade-enter-from,
.banner-fade-leave-to {
  opacity: 0;
}
</style> -->

<!-- <template>
  <section class="relative w-full overflow-x-hidden bg-white">
    <div
      v-reveal
      @click="$router.push('/collections')"
      class="relative w-full max-w-[1600px] mx-auto aspect-[2/1] overflow-hidden cursor-pointer bg-black mt-[20px] group"
    >
      <video
        :src="heroVideo"
        autoplay
        loop
        muted
        playsinline
        preload="auto"
        class="absolute inset-0 object-cover w-full h-full transition-transform duration-1000 group-hover:scale-105"
      ></video>
    </div>

    <div v-reveal class="max-w-3xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-6 font-serif text-3xl font-light tracking-tight text-black md:text-4xl">
        {{ $t("home.title_one") }}
      </h2>
      <p class="text-sm font-light leading-relaxed text-gray-600 md:text-base">
        {{ $t("home.description_one") }}
      </p>
    </div>

    <div v-reveal class="grid w-full grid-cols-1 gap-2 px-2 overflow-hidden md:grid-cols-2 md:px-6 max-w-[1600px] mx-auto">
      <div
        class="relative overflow-hidden cursor-pointer group rounded-xl"
        @click="navigateToSpecificProduct('ZAHARA MOCCA')"
      >
        <img
          src="../../assets/DSCF2648.jpg"
          class="w-full h-[450px] md:h-[600px] object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div class="absolute inset-0 flex items-center justify-center transition-all duration-500 opacity-0 bg-black/30 group-hover:opacity-100">
          <span class="px-8 py-3.5 text-xs font-bold tracking-[0.2em] text-black uppercase bg-white shadow-2xl backdrop-blur-sm">
            {{ $t("home.discover_product_one") }}
          </span>
        </div>
      </div>

      <div
        class="relative overflow-hidden cursor-pointer group rounded-xl"
        @click="navigateToSpecificProduct('Altheara')"
      >
        <img
          src="../../assets/Altheara.png"
          class="w-full h-[450px] md:h-[600px] object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div class="absolute inset-0 flex items-center justify-center transition-all duration-500 opacity-0 bg-black/30 group-hover:opacity-100">
          <span class="px-8 py-3.5 text-xs font-bold tracking-[0.2em] text-black uppercase bg-white shadow-2xl backdrop-blur-sm">
            ALTHEARA
          </span>
        </div>
      </div>
    </div>

    <div v-reveal class="max-w-4xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-8 font-serif text-2xl font-medium leading-snug text-black md:text-3xl">
        {{ $t("home.title_two_first") }} <br />{{ $t("home.title_two_two") }}
      </h2>
      <router-link
        to="/collections"
        class="inline-block bg-black hover:bg-gray-800 px-10 py-4 font-bold text-white text-xs uppercase tracking-[0.2em] transition-colors shadow-lg hover:shadow-xl"
      >
        {{ $t("home.shop_now_btn") }}
      </router-link>
    </div>

    <div
      v-if="!isLoading && state.trendingProducts?.length > 0"
      v-reveal
      class="w-full px-6 py-20 border-t border-b border-gray-100 bg-[#FAF9F8]"
    >
      <div class="mx-auto max-w-[1600px]">
        <div class="flex items-end justify-between mb-10">
          <div>
            <h3 class="font-serif text-3xl italic font-light text-red-800 md:text-4xl">
              Trending Now
            </h3>
            <p class="mt-2 text-xs font-bold tracking-widest text-gray-500 uppercase">
              Our most loved pieces this week
            </p>
          </div>
          <router-link
            to="/collections"
            class="hidden text-xs font-bold tracking-widest text-black underline uppercase transition md:block hover:text-red-700"
          >
            View All
          </router-link>
        </div>

        <div class="flex gap-5 pb-6 overflow-x-auto scrollbar-hide snap-x">
          <div
            v-for="p in state.trendingProducts"
            :key="'trend-' + p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[260px] md:w-[320px] cursor-pointer snap-start"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-200 shadow-sm rounded-2xl aspect-[4/5]">
              <img
                :src="p.image"
                class="object-cover w-full h-full transition-transform duration-700 group-hover:scale-110"
                loading="lazy"
              />
              <div class="absolute top-3 left-3 bg-red-600 text-white px-3 py-1 rounded-sm text-[9px] font-black uppercase tracking-widest shadow-md">
                HOT
              </div>
            </div>
            <h4 class="text-xs font-bold tracking-widest text-gray-900 uppercase truncate group-hover:text-red-700 transition-colors">
              {{ p.name }}
            </h4>
            <div class="flex items-center gap-2 mt-1">
              <p v-if="p.discount_price" class="text-sm font-bold text-red-600">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
              <p
                :class="p.discount_price ? 'text-[10px] text-gray-400 line-through' : 'font-bold text-sm text-gray-900'"
              >
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full px-6 py-24 bg-white">
      <div class="mx-auto max-w-[1600px]">
        <div class="flex flex-col items-center mb-12 md:flex-row md:justify-between">
          <div>
            <h3 v-reveal class="font-serif text-3xl italic font-light text-gray-900 md:text-4xl">
              Curated Collections
            </h3>
            <p class="mt-2 text-xs font-bold tracking-widest text-gray-500 uppercase">
              Explore our signatures
            </p>
          </div>
          
          <div class="flex gap-6 mt-8 overflow-x-auto border-b border-gray-200 md:mt-0 max-w-[100vw] scrollbar-hide px-2">
            <button
              v-for="tab in collectionTabs"
              :key="tab.id"
              @click="activeCollection = tab.id"
              :class="[
                'pb-3 font-bold text-[10px] md:text-xs uppercase tracking-widest transition-all whitespace-nowrap border-b-2',
                activeCollection === tab.id
                  ? 'border-black text-black'
                  : 'border-transparent text-gray-400 hover:text-gray-700'
              ]"
            >
              {{ tab.label }}
            </button>
          </div>
        </div>

        <div v-if="isLoading" class="flex gap-5 overflow-hidden">
          <div v-for="n in 4" :key="n" class="flex-shrink-0 w-[260px] md:w-[320px] animate-pulse">
            <div class="bg-gray-100 rounded-2xl mb-4 w-full aspect-[4/5]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200 rounded"></div>
            <div class="w-1/4 h-3 bg-gray-100 rounded"></div>
          </div>
        </div>

        <Transition name="fade" mode="out-in">
          <div :key="activeCollection" class="flex gap-5 pb-6 overflow-x-auto scrollbar-hide snap-x">
            <div
              v-for="p in activeCollectionData"
              :key="p.id"
              @click="$router.push(`/products/${p.slug || p.id}`)"
              class="group flex-shrink-0 w-[260px] md:w-[320px] cursor-pointer snap-start"
            >
              <div class="relative mb-4 overflow-hidden bg-gray-100 rounded-2xl aspect-[4/5]">
                <img
                  :src="p.image"
                  class="object-cover w-full h-full transition-transform duration-700 group-hover:scale-110"
                  loading="lazy"
                />
                
                <div
                  v-if="p.stock <= 0"
                  class="absolute inset-0 flex items-center justify-center z-10 bg-white/60 backdrop-blur-[1px]"
                >
                  <span class="px-5 py-2 text-[10px] font-black tracking-[0.3em] text-gray-900 uppercase bg-white border border-gray-200">
                    Sold Out
                  </span>
                </div>
                <div
                  v-else-if="p.stock < 5"
                  class="absolute bottom-3 left-3 z-10 bg-white/90 backdrop-blur text-red-600 px-3 py-1.5 text-[9px] font-black uppercase tracking-widest rounded shadow-sm"
                >
                  Only {{ p.stock }} left
                </div>
              </div>
              <h4 class="text-[11px] font-bold text-gray-900 uppercase tracking-widest truncate group-hover:text-[#8c3b4a] transition-colors">
                {{ p.name }}
              </h4>
              <div class="flex items-center gap-2 mt-1">
                <template v-if="getDiscountStatus(p).active">
                  <p class="text-sm font-bold text-red-600 md:text-base">
                    {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
                  </p>
                  <p class="text-[10px] text-gray-400 line-through">
                    {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
                  </p>
                </template>
                <template v-else>
                  <p class="text-sm font-medium text-black">
                    {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
                  </p>
                </template>
              </div>
            </div>
            
            <div v-if="activeCollectionData.length === 0" class="flex items-center justify-center w-full py-20 text-gray-400 italic font-serif">
              New pieces arriving soon...
            </div>
          </div>
        </Transition>
      </div>
    </div>

    <div class="w-full py-24 bg-[#FAF9F8] border-t border-gray-100">
      <div class="px-6 mx-auto max-w-[1600px]">
        <div v-reveal class="mb-16 text-center">
          <h3 class="mb-4 font-serif text-3xl italic font-light text-gray-900 md:text-4xl">
            {{ $t("home.difference_title") }}
          </h3>
          <p class="text-xs font-bold tracking-widest text-gray-500 uppercase">
            {{ $t("home.difference_subtitle") }}
          </p>
        </div>

        <div v-reveal class="grid grid-cols-1 gap-12 md:grid-cols-2 lg:grid-cols-4 md:gap-8">
          <div v-for="i in 4" :key="i" class="flex flex-col items-center text-center group">
            <div class="flex items-center justify-center w-20 h-20 mb-6 text-gray-900 transition-all duration-500 border border-gray-200 rounded-full bg-white group-hover:-translate-y-2 group-hover:shadow-xl group-hover:border-black">
              <svg v-if="i===1" xmlns="http://www.w3.org/2000/svg" class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.2"><path stroke-linecap="round" stroke-linejoin="round" d="M14.121 14.121L19 19m-7-7l7-7m-7 7l-2.879 2.879M12 12L9.121 9.121m0 5.758a3 3 0 10-4.243 4.243 3 3 0 004.243-4.243zm0-5.758a3 3 0 10-4.243-4.243 3 3 0 004.243 4.243z" /></svg>
              <svg v-if="i===2" xmlns="http://www.w3.org/2000/svg" class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.2"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z" /></svg>
              <svg v-if="i===3" xmlns="http://www.w3.org/2000/svg" class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
              <svg v-if="i===4" xmlns="http://www.w3.org/2000/svg" class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.2"><path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9" /></svg>
            </div>
            <h4 class="mb-3 text-sm font-bold tracking-widest text-gray-900 uppercase">
              {{ $t(`home.value_${i}_title`) }}
            </h4>
            <p class="text-[13px] font-light leading-relaxed text-gray-600 max-w-[250px]">
              {{ $t(`home.value_${i}_desc`) }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <div v-reveal class="w-full px-6 py-16 text-white bg-black">
      <div class="max-w-[1600px] mx-auto flex flex-col md:flex-row items-center justify-between gap-8 text-center md:text-left">
        <div>
          <h3 class="mb-2 font-serif text-3xl font-light italic md:text-4xl text-[#D4AF37]">
            {{ $t("home.affiliate_banner_title") }}
          </h3>
          <p class="max-w-lg text-sm font-light text-gray-300">
            {{ $t("home.affiliate_banner_desc") }}
          </p>
        </div>
        <router-link 
          to="/affiliate" 
          class="px-8 py-4 text-xs font-bold tracking-widest text-black uppercase transition bg-white hover:bg-gray-200 whitespace-nowrap shadow-[0_0_20px_rgba(255,255,255,0.2)] hover:shadow-[0_0_30px_rgba(255,255,255,0.4)]"
        >
          {{ $t("home.affiliate_banner_btn") }}
        </router-link>
      </div>
    </div>

    <div v-if="publicReviews.length > 0" class="w-full px-6 py-24 bg-white border-t border-gray-100">
      <div class="mx-auto max-w-[1600px]">
        <div v-reveal class="flex flex-col items-center justify-center mb-16 text-center">
          <h3 class="mb-4 font-serif text-3xl italic font-light text-gray-900 md:text-4xl">
            {{ $t("home.loved_by_our_clients") }}
          </h3>
          <p class="text-xs font-bold tracking-widest text-gray-500 uppercase">
            {{ $t("home.discover_what_they_say_about_our_premium_pieces") }}
          </p>
        </div>

        <div v-if="isLoadingReviews" class="flex justify-center w-full">
          <div class="w-8 h-8 border-4 border-gray-200 rounded-full border-t-black animate-spin"></div>
        </div>

        <div v-else v-reveal class="flex gap-6 pb-8 overflow-x-auto snap-x snap-mandatory scrollbar-hide px-2">
          <div
            v-for="review in publicReviews"
            :key="'rev-' + review.id"
            class="flex-shrink-0 w-[320px] md:w-[400px] p-8 bg-[#FAF9F8] shadow-sm snap-center rounded-2xl flex flex-col justify-between relative group"
          >
            <div class="absolute top-4 right-6 text-8xl text-gray-200/50 font-serif leading-none select-none z-0">
              "
            </div>
            
            <div class="relative z-10">
              <div class="flex items-center gap-1 mb-6 text-[#D4AF37]">
                <svg v-for="i in 5" :key="i" :class="i <= review.rating ? 'fill-current' : 'text-gray-300 fill-current'" class="w-4 h-4" viewBox="0 0 20 20">
                  <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z" />
                </svg>
              </div>

              <p class="mb-8 text-[14px] italic font-light leading-relaxed text-gray-700 line-clamp-4">
                "{{ review.comment }}"
              </p>

              <div v-if="review.images && review.images.length > 0" class="flex gap-3 mb-8">
                <img
                  v-for="(img, index) in review.images.slice(0, 3)"
                  :key="index"
                  :src="img"
                  class="object-cover w-14 h-14 border border-gray-200 rounded-lg cursor-pointer hover:opacity-80 shadow-sm"
                />
              </div>
            </div>

            <div class="flex items-center gap-4 pt-6 border-t border-gray-200 relative z-10">
              <div class="flex items-center justify-center w-12 h-12 font-serif text-xl font-bold text-white bg-black rounded-full">
                {{ review.user?.first_name ? review.user.first_name.charAt(0).toUpperCase() : "S" }}
              </div>
              <div class="flex-1 overflow-hidden">
                <p class="text-xs font-bold text-gray-900 uppercase truncate">
                  {{ review.user?.first_name || "Verified Buyer" }}
                </p>
                <p class="text-[11px] text-gray-500 truncate mt-1">
                  Purchased:
                  <span
                    class="font-medium text-[#8c3b4a] cursor-pointer hover:underline"
                    @click="$router.push(`/products/${review.product?.slug}`)"
                  >{{ review.product?.name }}</span>
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div
      v-reveal
      class="relative w-full h-[400px] md:h-[600px] overflow-hidden cursor-pointer group"
      @click="navigateToSpecificProduct('LAYTHEN BLACK')"
    >
      <img
        src="../../assets/DSCF2048.jpg"
        alt="Premium Materials"
        class="object-cover w-full h-full transition-transform duration-[2000ms] group-hover:scale-110"
      />
      <div class="absolute inset-0 flex items-center justify-center bg-black/40 group-hover:bg-black/50 transition-colors duration-700">
        <div class="text-center p-6">
            <h2 class="max-w-xl font-serif text-3xl font-light text-white md:text-5xl leading-tight mb-6">
                {{ $t("home.cta_section_one") }} <br />{{ $t("home.cta_section_two") }}
            </h2>
            <span class="inline-block border-b-2 border-white text-white font-bold uppercase tracking-widest text-[10px] pb-1 hover:text-gray-300 hover:border-gray-300 transition-colors">
                Discover The Collection
            </span>
        </div>
      </div>
    </div>

    <Transition
      enter-active-class="transition duration-700 ease-out"
      enter-from-class="scale-95 translate-y-10 opacity-0"
      enter-to-class="scale-100 translate-y-0 opacity-100"
      leave-active-class="transition duration-500 ease-in"
      leave-from-class="scale-100 opacity-100"
      leave-to-class="scale-95 opacity-0"
    >
      <div
        v-if="showPromoPopup"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/60 backdrop-blur-sm px-4"
        @click.self="closePopup"
      >
        <div
          v-if="ACTIVE_POPUP === 'default'"
          class="relative flex flex-col w-full max-w-4xl overflow-hidden bg-white shadow-2xl md:flex-row rounded-2xl md:rounded-none"
        >
          <button @click="closePopup" class="absolute z-20 text-gray-500 transition top-4 right-4 hover:text-black bg-white rounded-full p-1 shadow-sm">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
          </button>

          

          <div class="relative hidden bg-gray-200 md:block md:w-[45%]">
            <img 
              v-if="!isAuthenticated" 
              src="../../assets/DSCF2551.jpg" 
              alt="Solher Bags" 
              class="object-cover w-full h-full" 
            />
            <img 
              v-else 
              src="../../assets/DSCF5186.jpg" 
              alt="Solher Bags Premium" 
              class="object-cover w-full h-full" 
            />
          </div>

          <div class="flex flex-col justify-center w-full px-8 py-10 md:px-12 md:py-12 md:w-[55%] overflow-y-auto custom-scrollbar">
            
            <template v-if="!isAuthenticated">
              <img src="../../assets/solherbrandbook.png" alt="Solher Logo" class="object-contain h-6 mb-6 md:h-8 opacity-90" />
              
              <p class="text-[10px] font-bold tracking-widest text-[#8c3b4a] uppercase mb-2">A Gift, With Love ❤️</p>
              <h2 class="text-[32px] md:text-[42px] font-serif text-[#111] mb-2 tracking-tight leading-[1.1]">
                <span class="font-extrabold text-[#8c3b4a]">{{ formattedWelcomeDiscount }}</span><br />
                <span class="text-[26px] md:text-[32px] font-light">is waiting for you.</span>
              </h2>
              <p class="text-[13px] text-gray-600 mb-6 leading-relaxed">
                Join Solhér today and enjoy your welcome gift instantly credited as <strong class="text-black">250 Points</strong>.
              </p>

              <form @submit.prevent="registerFromPopup" class="space-y-3 w-full">
                <div class="grid grid-cols-2 gap-3">
                  <input type="text" v-model="regForm.first_name" placeholder="First Name *" class="w-full border border-gray-300 bg-[#FAF9F8] px-4 py-3 text-[13px] focus:border-black outline-none rounded-lg" required />
                  <input type="text" v-model="regForm.last_name" placeholder="Last Name *" class="w-full border border-gray-300 bg-[#FAF9F8] px-4 py-3 text-[13px] focus:border-black outline-none rounded-lg" required />
                </div>
                <input type="email" v-model="regForm.email" placeholder="Email Address *" class="w-full border border-gray-300 bg-[#FAF9F8] px-4 py-3 text-[13px] focus:border-black outline-none rounded-lg" required />
                <input type="password" v-model="regForm.password" placeholder="Password (Min. 8 chars) *" minlength="8" class="w-full border border-gray-300 bg-[#FAF9F8] px-4 py-3 text-[13px] focus:border-black outline-none rounded-lg" required />
                <input type="date" v-model="regForm.birthday_date" class="w-full border border-gray-300 bg-[#FAF9F8] px-4 py-3 text-[13px] text-gray-500 focus:border-black outline-none rounded-lg" required />
                
                

                

                <label
                  for="popupSubscribe"
                  class="flex items-start gap-2 mt-2 mb-3 cursor-pointer select-none"
                >
                  <input
                    id="popupSubscribe"
                    type="checkbox"
                    v-model="regForm.is_subscribed"
                    class="mt-0.5 border-gray-300 text-[#8c3b4a] focus:ring-[#8c3b4a] rounded-sm cursor-pointer shrink-0"
                  />
                  <span class="text-[11px] text-gray-500 leading-tight">
                     Yes, unlock my
                    <strong class="text-black">{{ formattedWelcomeDiscount }}</strong> gift
                    instantly! By checking this box, you create your account, automatically
                    subscribe to our newsletter, and receive exclusive perks, styling tips,
                    and new arrivals via email.
                  </span>
                </label>

                <button type="submit" :disabled="isRegistering" class="w-full bg-[#8c3b4a] text-white font-bold uppercase tracking-widest text-[13px] py-4 rounded-lg hover:bg-[#6b2b37] transition-colors shadow-lg mt-2">
                  <span v-if="!isRegistering">CLAIM MY {{ formattedWelcomeDiscount }}</span>
                  <div v-else class="w-4 h-4 mx-auto border-2 rounded-full border-white/30 border-t-white animate-spin"></div>
                </button>
                
                <p class="text-[11px] text-center text-gray-500 mt-4">
                  Already have an account? <router-link to="/login" class="underline text-black font-bold hover:text-[#8c3b4a]">Log in here</router-link>
                </p>
              </form>
            </template>

            <template v-else>
              <div class="text-center my-auto py-8">
                <img src="../../assets/solherbrandbook.png" alt="Solher Logo" class="object-contain h-6 mb-8 md:h-8 opacity-90 mx-auto" />

                <p class="text-[10px] font-bold tracking-widest text-[#8c3b4a] uppercase mb-4">Welcome Back ✨</p>
                <h2 class="text-[32px] md:text-[40px] font-serif text-[#111] mb-4 tracking-tight leading-[1.1]">
                  <span class="font-light">Hello,</span><br/>
                  <span class="font-extrabold text-[#8c3b4a]">{{ userData?.first_name || 'Gorgeous' }}</span>
                </h2>
                <p class="text-[13px] text-gray-600 mb-8 leading-relaxed max-w-[280px] mx-auto">
                  You're already part of the Solhér family. Don't forget to use your <strong class="text-black">Circle Privileges</strong> and collected points on your next checkout!
                </p>

                <button @click="router.push('/collections'); closePopup()" class="w-full bg-[#8c3b4a] text-white font-bold uppercase tracking-widest text-[13px] py-4 rounded-lg hover:bg-[#6b2b37] transition-colors shadow-lg mb-5">
                  SHOP NEW ARRIVALS
                </button>
                
                <p class="text-[11px] text-center text-gray-500">
                  Share the love & earn rewards? <br/>
                  <router-link to="/affiliate" @click="closePopup" class="underline text-black font-bold mt-1.5 inline-block hover:text-[#8c3b4a]">Invite a friend here</router-link>
                </p>
              </div>
            </template>

          </div>
        </div>
      </div>
    </Transition>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed, nextTick } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import { BASE_URL } from "../../config/api.js";
import { useProductStore } from "../../composables/useProductStore";
import Swal from "sweetalert2";
import { useI18n } from "vue-i18n";

// import banner1 from "../../assets/Banner_aaaaa.png";
// import banner2 from "../../assets/Banner_bbbbb.png";
import banner1 from "../../assets/Banner-Oktober-01.jpg";
import banner2 from "../../assets/Banner-Oktober-02.jpg";
import christmasBanner from "../../assets/christmas-banner.jpeg";
// import banner3 from "../../assets/11.11_banner.jpg";

import heroVideo from "../../assets/biggest_sale_of_the_year.mp4";

const isAuthenticated = computed(() => !!localStorage.getItem("token"));
const userData = ref(null);

const ACTIVE_POPUP = ref("default");
const banners = [christmasBanner, banner1, banner2];
const currentBannerIndex = ref(0);
const currentBanner = computed(() => banners[currentBannerIndex.value]);
let slideInterval = null;

const { state, fetchHomeData } = useProductStore();
const isLoading = ref(false);

const publicReviews = ref([]);
const isLoadingReviews = ref(false);

const promoEmail = ref("");
const isClaimingPromo = ref(false);

const regForm = ref({
  first_name: "", last_name: "", email: "", password: "", birthday_date: "", is_subscribed: false,
});
const isRegistering = ref(false);

const registerFromPopup = async () => {
  isRegistering.value = true;
  try {
    const res = await axios.post(`${BASE_URL}/register`, regForm.value);
    if (res.data.access_token) {
      localStorage.setItem("token", res.data.access_token);
      localStorage.setItem("user", JSON.stringify(res.data.user));
      window.dispatchEvent(new Event("storage"));
    }
    
    closePopup();
    Swal.fire({
      icon: "success",
      title: "A Gift, With Love ❤️",
      text: "Rp 250.000 (250 Points) has been credited to your account!",
      confirmButtonColor: "#8c3b4a"
    });
    router.push("/collections");
  } catch (error) {
    Swal.fire({ toast: true, position: "top-end", icon: "error", title: error.response?.data?.message || "Registration failed", showConfirmButton: false, timer: 3000 });
  } finally {
    isRegistering.value = false;
  }
};

const showPromoPopup = ref(false);
const { t } = useI18n();

const convertToWIB = (dateString) => {
  if (!dateString) return null;
  const date = new Date(dateString);
  date.setHours(date.getHours() - 7);
  return date;
};

const currentCurrency = ref(localStorage.getItem("currency") || "IDR");

const updateCurrencyState = () => {
  currentCurrency.value = localStorage.getItem("currency") || "IDR";
};

const welcomeGiftValues = {
  IDR: { value: 250000, symbol: "Rp " },
  USD: { value: 15.63, symbol: "$" },
  SGD: { value: 20.83, symbol: "S$" },
  EUR: { value: 14.28, symbol: "€" },
  AUD: { value: 23.8, symbol: "A$" },
  MYR: { value: 74, symbol: "RM " },
};

const minPurchaseValues = {
  IDR: { value: 1500000, symbol: "Rp " },
  USD: { value: 93.78, symbol: "$" },
  SGD: { value: 124.98, symbol: "S$" },
  EUR: { value: 85.68, symbol: "€" },
  AUD: { value: 142.8, symbol: "A$" },
  MYR: { value: 444, symbol: "RM " },
};

const formattedWelcomeDiscount = computed(() => {
  const activeCurrency = currentCurrency.value || "IDR";
  const gift = welcomeGiftValues[activeCurrency] || welcomeGiftValues["IDR"];
  
  let formattedValue = '';
  if (activeCurrency === 'IDR') {
    formattedValue = new Intl.NumberFormat('id-ID').format(gift.value);
  } else {
    formattedValue = Number.isInteger(gift.value) 
        ? gift.value 
        : gift.value.toFixed(2);
  }
  return `${gift.symbol}${formattedValue}`;
});

const formattedMinPurchase = computed(() => {
  const activeCurrency = currentCurrency.value || "IDR";
  const minPurch = minPurchaseValues[activeCurrency] || minPurchaseValues["IDR"];
  
  let formattedValue = '';
  if (activeCurrency === 'IDR') {
    formattedValue = new Intl.NumberFormat('id-ID').format(minPurch.value);
  } else {
    formattedValue = Number.isInteger(minPurch.value) 
        ? minPurch.value 
        : minPurch.value.toFixed(2);
  }
  return `${minPurch.symbol}${formattedValue}`;
});

// 👇 UPGRADE: Konfigurasi Tabs Koleksi 👇
const activeCollection = ref("volumeOne");

const collectionTabs = [
  { id: 'volumeOne', label: 'Vol 1: Goddess Of The Sun' },
  { id: 'volumeTwo', label: 'Vol 2: Red Chapter' },
  { id: 'volumeThree', label: 'Vol 3: Raya Heirloom' },
  { id: 'volumeFour', label: 'Vol 4: In Between Us' },
  { id: 'leatherBelt', label: 'Leather Belt' },
  { id: 'kovari', label: 'Kovari' },
];

const activeCollectionData = computed(() => {
  return state[activeCollection.value] || [];
});
// 👆 ================================== 👆

const getDiscountStatus = (p) => {
  const discObj = getDiscountToDisplay(p);
  if (!p || !discObj || !discObj.value) {
    return { active: false, upcoming: false, expired: false };
  }
  const now = new Date();
  let active = true, upcoming = false, expired = false;
  if (p.discount_start_date) {
    const startDate = convertToWIB(p.discount_start_date);
    if (now < startDate) { active = false; upcoming = true; }
  }
  if (p.discount_end_date) {
    const endDate = convertToWIB(p.discount_end_date);
    if (now > endDate) { active = false; expired = true; }
  }
  return { active, upcoming, expired };
};

const getPriceToDisplay = (product) => {
  if (!product) return { value: 0, curr: "IDR" };
  const curr = currentCurrency.value;
  if (curr === "IDR") return { value: product.price, curr: "IDR" };
  const prices = typeof product.prices === "string" ? JSON.parse(product.prices) : product.prices || {};
  if (prices[curr]) {
    return { value: parseFloat(prices[curr]), curr: curr };
  }
  return { value: product.price, curr: "IDR" };
};

const getDiscountToDisplay = (product) => {
  if (!product) return null;
  const curr = currentCurrency.value;
  if (curr === "IDR") return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
  const discountPrices = typeof product.discount_prices === "string" ? JSON.parse(product.discount_prices) : product.discount_prices || {};
  if (discountPrices[curr]) {
    return { value: parseFloat(discountPrices[curr]), curr: curr };
  }
  return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
};

const formatCurrencyDisplay = (priceObj) => {
  if (!priceObj) return "";
  const { value, curr } = priceObj;
  const symbols = { USD: "$", SGD: "S$", EUR: "€", AUD: "A$", MYR: "RM", IDR: "Rp " };
  const formatter = new Intl.NumberFormat(curr === "IDR" ? "id-ID" : "en-US", {
    minimumFractionDigits: curr === "IDR" ? 0 : 2,
    maximumFractionDigits: curr === "IDR" ? 0 : 2,
  });
  return `${symbols[curr] || curr + " "}${formatter.format(value)}`;
};

const vReveal = {
  mounted: (el) => {
    el.classList.add("opacity-0", "translate-y-12", "transition-all", "duration-[1000ms]", "ease-out");
    const observer = new IntersectionObserver(
      (entries, observerInstance) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            el.classList.remove("opacity-0", "translate-y-12");
            el.classList.add("opacity-100", "translate-y-0");
            observerInstance.unobserve(el);
          }
        });
      },
      { threshold: 0.1, rootMargin: "0px 0px -50px 0px" }
    );
    observer.observe(el);
  },
};

const router = useRouter();

const fetchLatestReviews = async () => {
  isLoadingReviews.value = true;
  try {
    const res = await axios.get(`${BASE_URL}/home/reviews`);
    publicReviews.value = res.data;
  } catch (error) {
    console.error("Gagal mengambil data review:", error);
  } finally {
    isLoadingReviews.value = false;
  }
};

const initData = async () => {
  if (!state.isHomeLoaded) {
    isLoading.value = true;
    await fetchHomeData();
    isLoading.value = false;
  } else {
    fetchHomeData();
  }
  fetchLatestReviews();
};

const navigateToSpecificProduct = async (query) => {
  try {
    const res = await axios.get(`${BASE_URL}/home/find-product`, { params: { query } });
    router.push(`/products/${res.data.slug || res.data.id}`);
  } catch (err) {
    console.error("Product link broken or not found");
  }
};

const closePopup = () => {
  showPromoPopup.value = false;
};

const claimPromo = async () => {
  if (!promoEmail.value) {
    return Swal.fire({ toast: true, position: "top-end", icon: "warning", title: "Please enter your email", showConfirmButton: false, timer: 3000 });
  }
  isClaimingPromo.value = true;
  try {
    const payload = { email: promoEmail.value, currency: currentCurrency.value };
    if (ACTIVE_POPUP.value === "merdeka") payload.campaign = "SOLHER17";
    const res = await axios.post(`${BASE_URL}/promo/claim`, payload);
    Swal.fire({ icon: "success", title: "Promo Claimed!", text: `We've sent the exclusive promo code to ${promoEmail.value}. Check your inbox or spam folder!`, confirmButtonColor: "#000" });
    closePopup();
    if (!localStorage.getItem("token")) router.push("/register");
  } catch (error) {
    Swal.fire({ toast: true, position: "top-end", icon: "error", title: error.response?.data?.message || "Failed to claim promo", showConfirmButton: false, timer: 4000 });
  } finally {
    isClaimingPromo.value = false;
  }
};

// onMounted(() => {
//   initData();
//   const userStr = localStorage.getItem("user");
//   if (userStr) {
//     try { userData.value = JSON.parse(userStr); } catch (e) {}
//   }
//   slideInterval = setInterval(() => {
//     currentBannerIndex.value = (currentBannerIndex.value + 1) % banners.length;
//   }, 5000);
//   nextTick(() => {
//     setTimeout(() => { showPromoPopup.value = true; }, 100);
//   });
//   window.addEventListener("currency-changed", updateCurrencyState);
//   window.addEventListener("storage", (e) => { if (e.key === "currency") updateCurrencyState(); });
// });

// onUnmounted(() => {
//   if (slideInterval) clearInterval(slideInterval);
//   window.removeEventListener("currency-changed", updateCurrencyState);
// });

onMounted(() => {
  initData();
  const userStr = localStorage.getItem("user");
  if (userStr && userStr !== "undefined") {
    try { userData.value = JSON.parse(userStr); } catch (e) {}
  }
  nextTick(() => {
    setTimeout(() => { showPromoPopup.value = true; }, 100);
  });
  window.addEventListener("currency-changed", updateCurrencyState);
  window.addEventListener("storage", (e) => { if (e.key === "currency") updateCurrencyState(); });
});

onUnmounted(() => {
  window.removeEventListener("currency-changed", updateCurrencyState);
});
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
  overscroll-behavior-x: contain;
  -webkit-overflow-scrolling: touch;
}
.scrollbar-hide::-webkit-scrollbar {
  display: none;
}
.contain {
  contain: layout paint;
}
.banner-fade-enter-active,
.banner-fade-leave-active {
  transition: opacity 1.5s ease-in-out;
}
.banner-fade-enter-from,
.banner-fade-leave-to {
  opacity: 0;
}
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.4s ease, transform 0.4s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}
</style> -->

<template>
  <section class="relative w-full overflow-x-hidden bg-white">
    <!-- Banner Utama Gambar dengan Indikator Dots -->
    <div
      v-reveal
      class="relative w-full max-w-[1600px] mx-auto aspect-[2/1] overflow-hidden cursor-pointer bg-gray-100 mt-[20px] group"
    >
      <Transition name="banner-fade">
        <img
          :key="currentBannerIndex"
          :src="currentBanner"
          alt="SolHer Product"
          @click="$router.push('/collections')"
          class="absolute inset-0 object-cover w-full h-full transition-transform duration-1000 group-hover:scale-105"
        />
      </Transition>

      <!-- Banner Navigation Dots -->
      <div class="absolute z-10 flex gap-2 -translate-x-1/2 bottom-6 left-1/2">
        <button
          v-for="(banner, idx) in banners"
          :key="idx"
          type="button"
          @click="goToBanner(idx)"
          :class="
            idx === currentBannerIndex
              ? 'w-8 bg-white'
              : 'w-2 bg-white/50 hover:bg-white/80'
          "
          class="h-2 transition-all duration-300 rounded-full"
        ></button>
      </div>
    </div>

    <!-- Title & Description -->
    <div v-reveal class="max-w-3xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-6 font-serif text-3xl font-light tracking-tight text-black md:text-4xl">
        {{ $t("home.title_one") }}
      </h2>
      <p class="text-sm font-light leading-relaxed text-gray-600 md:text-base">
        {{ $t("home.description_one") }}
      </p>
    </div>

    <!-- 2 Featured Split Banners (Editorial Style) -->
    <div
      v-reveal
      class="grid w-full grid-cols-1 gap-2 px-2 overflow-hidden md:grid-cols-2 md:px-6 max-w-[1600px] mx-auto"
    >
      <div
        class="relative overflow-hidden cursor-pointer group rounded-xl"
        @click="navigateToSpecificProduct('ZAHARA MOCCA')"
      >
        <img
          src="../../assets/DSCF2648.jpg"
          class="w-full h-[450px] md:h-[600px] object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-all duration-500 opacity-0 bg-black/30 group-hover:opacity-100"
        >
          <span
            class="px-8 py-3.5 text-xs font-bold tracking-[0.2em] text-black uppercase bg-white shadow-2xl backdrop-blur-sm"
          >
            {{ $t("home.discover_product_one") }}
          </span>
        </div>
      </div>

      <div
        class="relative overflow-hidden cursor-pointer group rounded-xl"
        @click="navigateToSpecificProduct('Altheara')"
      >
        <img
          src="../../assets/Altheara.png"
          class="w-full h-[450px] md:h-[600px] object-cover group-hover:scale-105 transition-transform duration-700"
        />
        <div
          class="absolute inset-0 flex items-center justify-center transition-all duration-500 opacity-0 bg-black/30 group-hover:opacity-100"
        >
          <span
            class="px-8 py-3.5 text-xs font-bold tracking-[0.2em] text-black uppercase bg-white shadow-2xl backdrop-blur-sm"
          >
            ALTHEARA
          </span>
        </div>
      </div>
    </div>

    <div v-reveal class="max-w-4xl px-6 py-16 mx-auto text-center md:py-24">
      <h2 class="mb-8 font-serif text-2xl font-medium leading-snug text-black md:text-3xl">
        {{ $t("home.title_two_first") }} <br />{{ $t("home.title_two_two") }}
      </h2>
      <router-link
        to="/collections"
        class="inline-block bg-black hover:bg-gray-800 px-10 py-4 font-bold text-white text-xs uppercase tracking-[0.2em] transition-colors shadow-lg hover:shadow-xl"
      >
        {{ $t("home.shop_now_btn") }}
      </router-link>
    </div>

    <!-- Trending Products dengan Background Kontras Halus -->
    <div
      v-if="!isLoading && state.trendingProducts?.length > 0"
      v-reveal
      class="w-full px-6 py-20 border-t border-b border-gray-100 bg-[#FAF9F8]"
    >
      <div class="mx-auto max-w-[1600px]">
        <div class="flex items-end justify-between mb-10">
          <div>
            <h3 class="font-serif text-3xl italic font-light text-red-800 md:text-4xl">
              Trending Now
            </h3>
            <p class="mt-2 text-xs font-bold tracking-widest text-gray-500 uppercase">
              Our most loved pieces this week
            </p>
          </div>
          <router-link
            to="/collections"
            class="hidden text-xs font-bold tracking-widest text-black underline uppercase transition md:block hover:text-red-700"
          >
            View All
          </router-link>
        </div>

        <div class="flex gap-5 pb-6 overflow-x-auto scrollbar-hide snap-x">
          <div
            v-for="p in state.trendingProducts"
            :key="'trend-' + p.id"
            @click="$router.push(`/products/${p.slug || p.id}`)"
            class="group flex-shrink-0 w-[260px] md:w-[320px] cursor-pointer snap-start"
          >
            <div class="relative mb-4 overflow-hidden bg-gray-200 shadow-sm rounded-2xl aspect-[4/5]">
              <img
                :src="p.image"
                class="object-cover w-full h-full transition-transform duration-700 group-hover:scale-110"
                loading="lazy"
              />
              <div
                class="absolute top-3 left-3 bg-red-600 text-white px-3 py-1 rounded-sm text-[9px] font-black uppercase tracking-widest shadow-md"
              >
                HOT
              </div>
            </div>
            <h4
              class="text-xs font-bold tracking-widest text-gray-900 uppercase truncate transition-colors group-hover:text-red-700"
            >
              {{ p.name }}
            </h4>
            <div class="flex items-center gap-2 mt-1">
              <p v-if="p.discount_price" class="text-sm font-bold text-red-600">
                {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
              </p>
              <p
                :class="
                  p.discount_price
                    ? 'text-[10px] text-gray-400 line-through'
                    : 'font-bold text-sm text-gray-900'
                "
              >
                {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Interactive Tabbed Collections -->
    <div class="w-full px-6 py-24 bg-white">
      <div class="mx-auto max-w-[1600px]">
        <div class="flex flex-col items-center mb-12 md:flex-row md:justify-between">
          <div>
            <h3 v-reveal class="font-serif text-3xl italic font-light text-gray-900 md:text-4xl">
              Curated Collections
            </h3>
            <p class="mt-2 text-xs font-bold tracking-widest text-gray-500 uppercase">
              Explore our signatures
            </p>
          </div>

          <!-- TABS -->
          <div
            class="flex gap-6 mt-8 overflow-x-auto border-b border-gray-200 md:mt-0 max-w-[100vw] scrollbar-hide px-2"
          >
            <button
              v-for="tab in collectionTabs"
              :key="tab.id"
              @click="activeCollection = tab.id"
              :class="[
                'pb-3 font-bold text-[10px] md:text-xs uppercase tracking-widest transition-all whitespace-nowrap border-b-2',
                activeCollection === tab.id
                  ? 'border-black text-black'
                  : 'border-transparent text-gray-400 hover:text-gray-700',
              ]"
            >
              {{ tab.label }}
            </button>
          </div>
        </div>

        <!-- SKELETON LOADER -->
        <div v-if="isLoading" class="flex gap-5 overflow-hidden">
          <div
            v-for="n in 4"
            :key="n"
            class="flex-shrink-0 w-[260px] md:w-[320px] animate-pulse"
          >
            <div class="bg-gray-100 rounded-2xl mb-4 w-full aspect-[4/5]"></div>
            <div class="w-1/2 h-3 mb-2 bg-gray-200 rounded"></div>
            <div class="w-1/4 h-3 bg-gray-100 rounded"></div>
          </div>
        </div>

        <!-- PRODUCTS CAROUSEL -->
        <Transition name="fade" mode="out-in">
          <div :key="activeCollection" class="flex gap-5 pb-6 overflow-x-auto scrollbar-hide snap-x">
            <div
              v-for="p in activeCollectionData"
              :key="p.id"
              @click="$router.push(`/products/${p.slug || p.id}`)"
              class="group flex-shrink-0 w-[260px] md:w-[320px] cursor-pointer snap-start"
            >
              <div class="relative mb-4 overflow-hidden bg-gray-100 rounded-2xl aspect-[4/5]">
                <img
                  :src="p.image"
                  class="object-cover w-full h-full transition-transform duration-700 group-hover:scale-110"
                  loading="lazy"
                />

                <!-- Logika Sold Out & Low Stock -->
                <div
                  v-if="p.stock <= 0"
                  class="absolute inset-0 flex items-center justify-center z-10 bg-white/60 backdrop-blur-[1px]"
                >
                  <span
                    class="px-5 py-2 text-[10px] font-black tracking-[0.3em] text-gray-900 uppercase bg-white border border-gray-200"
                  >
                    Sold Out
                  </span>
                </div>
                <div
                  v-else-if="p.stock < 5"
                  class="absolute bottom-3 left-3 z-10 bg-white/90 backdrop-blur text-red-600 px-3 py-1.5 text-[9px] font-black uppercase tracking-widest rounded shadow-sm"
                >
                  Only {{ p.stock }} left
                </div>
              </div>
              <h4
                class="text-[11px] font-bold text-gray-900 uppercase tracking-widest truncate group-hover:text-[#8c3b4a] transition-colors"
              >
                {{ p.name }}
              </h4>
              <div class="flex items-center gap-2 mt-1">
                <template v-if="getDiscountStatus(p).active">
                  <p class="text-sm font-bold text-red-600 md:text-base">
                    {{ formatCurrencyDisplay(getDiscountToDisplay(p)) }}
                  </p>
                  <p class="text-[10px] text-gray-400 line-through">
                    {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
                  </p>
                </template>
                <template v-else>
                  <p class="text-sm font-medium text-black">
                    {{ formatCurrencyDisplay(getPriceToDisplay(p)) }}
                  </p>
                </template>
              </div>
            </div>

            <!-- Fallback if empty -->
            <div
              v-if="activeCollectionData.length === 0"
              class="flex items-center justify-center w-full py-20 font-serif italic text-gray-400"
            >
              New pieces arriving soon...
            </div>
          </div>
        </Transition>
      </div>
    </div>

    <!-- WHY CHOOSE US / VALUE PROPOSITION SECTION -->
    <div class="w-full py-24 bg-[#FAF9F8] border-t border-gray-100">
      <div class="px-6 mx-auto max-w-[1600px]">
        <div v-reveal class="mb-16 text-center">
          <h3 class="mb-4 font-serif text-3xl italic font-light text-gray-900 md:text-4xl">
            {{ $t("home.difference_title") }}
          </h3>
          <p class="text-xs font-bold tracking-widest text-gray-500 uppercase">
            {{ $t("home.difference_subtitle") }}
          </p>
        </div>

        <div v-reveal class="grid grid-cols-1 gap-12 md:grid-cols-2 lg:grid-cols-4 md:gap-8">
          <div v-for="i in 4" :key="i" class="flex flex-col items-center text-center group">
            <div
              class="flex items-center justify-center w-20 h-20 mb-6 text-gray-900 transition-all duration-500 bg-white border border-gray-200 rounded-full group-hover:-translate-y-2 group-hover:shadow-xl group-hover:border-black"
            >
              <svg
                v-if="i === 1"
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.2"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M14.121 14.121L19 19m-7-7l7-7m-7 7l-2.879 2.879M12 12L9.121 9.121m0 5.758a3 3 0 10-4.243 4.243 3 3 0 004.243-4.243zm0-5.758a3 3 0 10-4.243-4.243 3 3 0 004.243 4.243z"
                />
              </svg>
              <svg
                v-if="i === 2"
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.2"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z"
                />
              </svg>
              <svg
                v-if="i === 3"
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.2"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"
                />
              </svg>
              <svg
                v-if="i === 4"
                xmlns="http://www.w3.org/2000/svg"
                class="w-8 h-8"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.2"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"
                />
              </svg>
            </div>
            <h4 class="mb-3 text-sm font-bold tracking-widest text-gray-900 uppercase">
              {{ $t(`home.value_${i}_title`) }}
            </h4>
            <p class="text-[13px] font-light leading-relaxed text-gray-600 max-w-[250px]">
              {{ $t(`home.value_${i}_desc`) }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <!-- AFFILIATE BANNER -->
    <div v-reveal class="w-full px-6 py-16 text-white bg-black">
      <div
        class="max-w-[1600px] mx-auto flex flex-col md:flex-row items-center justify-between gap-8 text-center md:text-left"
      >
        <div>
          <h3 class="mb-2 font-serif text-3xl italic font-light md:text-4xl text-[#D4AF37]">
            {{ $t("home.affiliate_banner_title") }}
          </h3>
          <p class="max-w-lg text-sm font-light text-gray-300">
            {{ $t("home.affiliate_banner_desc") }}
          </p>
        </div>
        <router-link
          to="/affiliate"
          class="px-8 py-4 text-xs font-bold tracking-widest text-black uppercase transition bg-white hover:bg-gray-200 whitespace-nowrap shadow-[0_0_20px_rgba(255,255,255,0.2)] hover:shadow-[0_0_30px_rgba(255,255,255,0.4)]"
        >
          {{ $t("home.affiliate_banner_btn") }}
        </router-link>
      </div>
    </div>

    <!-- CUSTOMER REVIEWS SECTION -->
    <div v-if="publicReviews.length > 0" class="w-full px-6 py-24 bg-white border-t border-gray-100">
      <div class="mx-auto max-w-[1600px]">
        <div v-reveal class="flex flex-col items-center justify-center mb-16 text-center">
          <h3 class="mb-4 font-serif text-3xl italic font-light text-gray-900 md:text-4xl">
            {{ $t("home.loved_by_our_clients") }}
          </h3>
          <p class="text-xs font-bold tracking-widest text-gray-500 uppercase">
            {{ $t("home.discover_what_they_say_about_our_premium_pieces") }}
          </p>
        </div>

        <div v-if="isLoadingReviews" class="flex justify-center w-full">
          <div class="w-8 h-8 border-4 border-gray-200 rounded-full border-t-black animate-spin"></div>
        </div>

        <div
          v-else
          v-reveal
          class="flex gap-6 px-2 pb-8 overflow-x-auto snap-x snap-mandatory scrollbar-hide"
        >
          <!-- Review Card -->
          <div
            v-for="review in publicReviews"
            :key="'rev-' + review.id"
            class="flex-shrink-0 w-[320px] md:w-[400px] p-8 bg-[#FAF9F8] shadow-sm snap-center rounded-2xl flex flex-col justify-between relative group"
          >
            <!-- Watermark Quote -->
            <div
              class="absolute z-0 font-serif leading-none select-none top-4 right-6 text-8xl text-gray-200/50"
            >
              "
            </div>

            <div class="relative z-10">
              <!-- Bintang -->
              <div class="flex items-center gap-1 mb-6 text-[#D4AF37]">
                <svg
                  v-for="i in 5"
                  :key="i"
                  :class="i <= review.rating ? 'fill-current' : 'text-gray-300 fill-current'"
                  class="w-4 h-4"
                  viewBox="0 0 20 20"
                >
                  <path
                    d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"
                  />
                </svg>
              </div>

              <!-- Komentar -->
              <p class="mb-8 text-[14px] italic font-light leading-relaxed text-gray-700 line-clamp-4">
                "{{ review.comment }}"
              </p>

              <!-- Bukti Foto -->
              <div v-if="review.images && review.images.length > 0" class="flex gap-3 mb-8">
                <img
                  v-for="(img, index) in review.images.slice(0, 3)"
                  :key="index"
                  :src="img"
                  class="object-cover border border-gray-200 rounded-lg shadow-sm cursor-pointer w-14 h-14 hover:opacity-80"
                />
              </div>
            </div>

            <!-- Identitas User & Produk -->
            <div class="relative z-10 flex items-center gap-4 pt-6 border-t border-gray-200">
              <div
                class="flex items-center justify-center w-12 h-12 font-serif text-xl font-bold text-white bg-black rounded-full"
              >
                {{ review.user?.first_name ? review.user.first_name.charAt(0).toUpperCase() : "S" }}
              </div>
              <div class="flex-1 overflow-hidden">
                <p class="text-xs font-bold text-gray-900 uppercase truncate">
                  {{ review.user?.first_name || "Verified Buyer" }}
                </p>
                <p class="text-[11px] text-gray-500 truncate mt-1">
                  Purchased:
                  <span
                    class="font-medium text-[#8c3b4a] cursor-pointer hover:underline"
                    @click="$router.push(`/products/${review.product?.slug}`)"
                    >{{ review.product?.name }}</span
                  >
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Final CTA Banner -->
    <div
      v-reveal
      class="relative w-full h-[400px] md:h-[600px] overflow-hidden cursor-pointer group"
      @click="navigateToSpecificProduct('LAYTHEN BLACK')"
    >
      <img
        src="../../assets/DSCF2048.jpg"
        alt="Premium Materials"
        class="object-cover w-full h-full transition-transform duration-[2000ms] group-hover:scale-110"
      />
      <div
        class="absolute inset-0 flex items-center justify-center transition-colors duration-700 bg-black/40 group-hover:bg-black/50"
      >
        <div class="p-6 text-center">
          <h2
            class="max-w-xl mb-6 font-serif text-3xl font-light leading-tight text-white md:text-5xl"
          >
            {{ $t("home.cta_section_one") }} <br />{{ $t("home.cta_section_two") }}
          </h2>
          <span
            class="inline-block border-b-2 border-white text-white font-bold uppercase tracking-widest text-[10px] pb-1 hover:text-gray-300 hover:border-gray-300 transition-colors"
          >
            Discover The Collection
          </span>
        </div>
      </div>
    </div>

    <!-- Promo Popup -->
    <Transition
      enter-active-class="transition duration-700 ease-out"
      enter-from-class="scale-95 translate-y-10 opacity-0"
      enter-to-class="scale-100 translate-y-0 opacity-100"
      leave-active-class="transition duration-500 ease-in"
      leave-from-class="scale-100 opacity-100"
      leave-to-class="scale-95 opacity-0"
    >
      <div
        v-if="showPromoPopup"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/60 backdrop-blur-sm px-4"
        @click.self="closePopup"
      >
        <div
          v-if="ACTIVE_POPUP === 'default'"
          class="relative flex flex-col w-full max-w-4xl overflow-hidden bg-white shadow-2xl md:flex-row rounded-2xl md:rounded-none"
        >
          <button
            @click="closePopup"
            class="absolute z-20 p-1 text-gray-500 transition bg-white rounded-full shadow-sm top-4 right-4 hover:text-black"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M6 18L18 6M6 6l12 12"
              ></path>
            </svg>
          </button>

          <div class="relative hidden bg-gray-200 md:block md:w-[45%]">
            <img
              v-if="!isAuthenticated"
              src="../../assets/DSCF2551.jpg"
              alt="Solher Bags"
              class="object-cover w-full h-full"
            />
            <img
              v-else
              src="../../assets/DSCF5186.jpg"
              alt="Solher Bags Premium"
              class="object-cover w-full h-full"
            />
          </div>

          <div
            class="flex flex-col justify-center w-full px-8 py-10 md:px-12 md:py-12 md:w-[55%] overflow-y-auto custom-scrollbar"
          >
            <template v-if="!isAuthenticated">
              <img
                src="../../assets/solherbrandbook.png"
                alt="Solher Logo"
                class="object-contain h-6 mb-6 md:h-8 opacity-90"
              />

              <p class="text-[10px] font-bold tracking-widest text-[#8c3b4a] uppercase mb-2">
                A Gift, With Love ❤️
              </p>
              <h2
                class="text-[32px] md:text-[42px] font-serif text-[#111] mb-2 tracking-tight leading-[1.1]"
              >
                <span class="font-extrabold text-[#8c3b4a]">{{ formattedWelcomeDiscount }}</span>
                <br />
                <span class="text-[26px] md:text-[32px] font-light">is waiting for you.</span>
              </h2>
              <p class="text-[13px] text-gray-600 mb-6 leading-relaxed">
                Join Solhér today and enjoy your welcome gift instantly credited as
                <strong class="text-black">250 Points</strong>.
              </p>

              <form @submit.prevent="registerFromPopup" class="w-full space-y-3">
                <div class="grid grid-cols-2 gap-3">
                  <input
                    type="text"
                    v-model="regForm.first_name"
                    placeholder="First Name *"
                    class="w-full border border-gray-300 bg-[#FAF9F8] px-4 py-3 text-[13px] focus:border-black outline-none rounded-lg"
                    required
                  />
                  <input
                    type="text"
                    v-model="regForm.last_name"
                    placeholder="Last Name *"
                    class="w-full border border-gray-300 bg-[#FAF9F8] px-4 py-3 text-[13px] focus:border-black outline-none rounded-lg"
                    required
                  />
                </div>
                <input
                  type="email"
                  v-model="regForm.email"
                  placeholder="Email Address *"
                  class="w-full border border-gray-300 bg-[#FAF9F8] px-4 py-3 text-[13px] focus:border-black outline-none rounded-lg"
                  required
                />
                <input
                  type="password"
                  v-model="regForm.password"
                  placeholder="Password (Min. 8 chars) *"
                  minlength="8"
                  class="w-full border border-gray-300 bg-[#FAF9F8] px-4 py-3 text-[13px] focus:border-black outline-none rounded-lg"
                  required
                />
                <input
                  type="date"
                  v-model="regForm.birthday_date"
                  class="w-full border border-gray-300 bg-[#FAF9F8] px-4 py-3 text-[13px] text-gray-500 focus:border-black outline-none rounded-lg"
                  required
                />

                <!-- Checkbox Auto-Subscribe Terhubung ke API -->
                <label
                  for="popupSubscribe"
                  class="flex items-start gap-2 mt-2 mb-3 cursor-pointer select-none"
                >
                  <input
                    id="popupSubscribe"
                    type="checkbox"
                    v-model="regForm.is_subscribed"
                    class="mt-0.5 border-gray-300 text-[#8c3b4a] focus:ring-[#8c3b4a] rounded-sm cursor-pointer shrink-0"
                  />
                  <span class="text-[11px] text-gray-500 leading-tight">
                    Yes, unlock my
                    <strong class="text-black">{{ formattedWelcomeDiscount }}</strong> gift
                    instantly! By checking this box, you create your account, automatically
                    subscribe to our newsletter, and receive exclusive perks, styling tips, and new
                    arrivals via email.
                  </span>
                </label>

                <button
                  type="submit"
                  :disabled="isRegistering"
                  class="w-full bg-[#8c3b4a] text-white font-bold uppercase tracking-widest text-[13px] py-4 rounded-lg hover:bg-[#6b2b37] transition-colors shadow-lg mt-2"
                >
                  <span v-if="!isRegistering">CLAIM MY {{ formattedWelcomeDiscount }}</span>
                  <div
                    v-else
                    class="w-4 h-4 mx-auto border-2 rounded-full border-white/30 border-t-white animate-spin"
                  ></div>
                </button>

                <p class="text-[11px] text-center text-gray-500 mt-4">
                  Already have an account?
                  <router-link
                    to="/login"
                    class="underline text-black font-bold hover:text-[#8c3b4a]"
                    >Log in here</router-link
                  >
                </p>
              </form>
            </template>

            <template v-else>
              <div class="py-8 my-auto text-center">
                <img
                  src="../../assets/solherbrandbook.png"
                  alt="Solher Logo"
                  class="object-contain h-6 mx-auto mb-8 md:h-8 opacity-90"
                />

                <p class="text-[10px] font-bold tracking-widest text-[#8c3b4a] uppercase mb-4">
                  Welcome Back ✨
                </p>
                <h2
                  class="text-[32px] md:text-[40px] font-serif text-[#111] mb-4 tracking-tight leading-[1.1]"
                >
                  <span class="font-light">Hello,</span>
                  <br />
                  <span class="font-extrabold text-[#8c3b4a]">
                    {{ userData?.first_name || "Gorgeous" }}
                  </span>
                </h2>
                <p class="text-[13px] text-gray-600 mb-8 leading-relaxed max-w-[280px] mx-auto">
                  You're already part of the Solhér family. Don't forget to use your
                  <strong class="text-black">Circle Privileges</strong> and collected points on
                  your next checkout!
                </p>

                <button
                  @click="
                    router.push('/collections');
                    closePopup();
                  "
                  class="w-full bg-[#8c3b4a] text-white font-bold uppercase tracking-widest text-[13px] py-4 rounded-lg hover:bg-[#6b2b37] transition-colors shadow-lg mb-5"
                >
                  SHOP NEW ARRIVALS
                </button>

                <p class="text-[11px] text-center text-gray-500">
                  Share the love & earn rewards? <br />
                  <router-link
                    to="/affiliate"
                    @click="closePopup"
                    class="underline text-black font-bold mt-1.5 inline-block hover:text-[#8c3b4a]"
                    >Invite a friend here</router-link
                  >
                </p>
              </div>
            </template>
          </div>
        </div>
      </div>
    </Transition>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed, nextTick } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import { BASE_URL } from "../../config/api.js";
import { useProductStore } from "../../composables/useProductStore";
import Swal from "sweetalert2";
import { useI18n } from "vue-i18n";

import banner1 from "../../assets/Banner-Oktober-01.jpg";
import banner2 from "../../assets/Banner-Oktober-02.jpg";
import christmasBanner from "../../assets/christmas-banner.jpeg";

const isAuthenticated = computed(() => !!localStorage.getItem("token"));
const userData = ref(null);

const ACTIVE_POPUP = ref("default");
const banners = [christmasBanner, banner1, banner2];
const currentBannerIndex = ref(0);
const currentBanner = computed(() => banners[currentBannerIndex.value]);
let slideInterval = null;

const startSlider = () => {
  if (slideInterval) clearInterval(slideInterval);
  slideInterval = setInterval(() => {
    currentBannerIndex.value = (currentBannerIndex.value + 1) % banners.length;
  }, 5000);
};

const goToBanner = (idx) => {
  currentBannerIndex.value = idx;
  startSlider();
};

const { state, fetchHomeData } = useProductStore();
const isLoading = ref(false);

const publicReviews = ref([]);
const isLoadingReviews = ref(false);

const promoEmail = ref("");
const isClaimingPromo = ref(false);

const regForm = ref({
  first_name: "",
  last_name: "",
  email: "",
  password: "",
  birthday_date: "",
  is_subscribed: false,
});
const isRegistering = ref(false);

const registerFromPopup = async () => {
  isRegistering.value = true;
  try {
    const res = await axios.post(`${BASE_URL}/register`, regForm.value);
    if (res.data.access_token) {
      localStorage.setItem("token", res.data.access_token);
      localStorage.setItem("user", JSON.stringify(res.data.user));
      window.dispatchEvent(new Event("storage"));
    }

    closePopup();
    Swal.fire({
      icon: "success",
      title: "A Gift, With Love ❤️",
      text: "Rp 250.000 (250 Points) has been credited to your account!",
      confirmButtonColor: "#8c3b4a",
    });
    router.push("/collections");
  } catch (error) {
    Swal.fire({
      toast: true,
      position: "top-end",
      icon: "error",
      title: error.response?.data?.message || "Registration failed",
      showConfirmButton: false,
      timer: 3000,
    });
  } finally {
    isRegistering.value = false;
  }
};

const showPromoPopup = ref(false);
const { t } = useI18n();

const convertToWIB = (dateString) => {
  if (!dateString) return null;
  const date = new Date(dateString);
  date.setHours(date.getHours() - 7);
  return date;
};

const currentCurrency = ref(localStorage.getItem("currency") || "IDR");

const updateCurrencyState = () => {
  currentCurrency.value = localStorage.getItem("currency") || "IDR";
};

const welcomeGiftValues = {
  IDR: { value: 250000, symbol: "Rp " },
  USD: { value: 15.63, symbol: "$" },
  SGD: { value: 20.83, symbol: "S$" },
  EUR: { value: 14.28, symbol: "€" },
  AUD: { value: 23.8, symbol: "A$" },
  MYR: { value: 74, symbol: "RM " },
};

const minPurchaseValues = {
  IDR: { value: 1500000, symbol: "Rp " },
  USD: { value: 93.78, symbol: "$" },
  SGD: { value: 124.98, symbol: "S$" },
  EUR: { value: 85.68, symbol: "€" },
  AUD: { value: 142.8, symbol: "A$" },
  MYR: { value: 444, symbol: "RM " },
};

const formattedWelcomeDiscount = computed(() => {
  const activeCurrency = currentCurrency.value || "IDR";
  const gift = welcomeGiftValues[activeCurrency] || welcomeGiftValues["IDR"];

  let formattedValue = "";
  if (activeCurrency === "IDR") {
    formattedValue = new Intl.NumberFormat("id-ID").format(gift.value);
  } else {
    formattedValue = Number.isInteger(gift.value) ? gift.value : gift.value.toFixed(2);
  }
  return `${gift.symbol}${formattedValue}`;
});

const formattedMinPurchase = computed(() => {
  const activeCurrency = currentCurrency.value || "IDR";
  const minPurch = minPurchaseValues[activeCurrency] || minPurchaseValues["IDR"];

  let formattedValue = "";
  if (activeCurrency === "IDR") {
    formattedValue = new Intl.NumberFormat("id-ID").format(minPurch.value);
  } else {
    formattedValue = Number.isInteger(minPurch.value)
      ? minPurch.value
      : minPurch.value.toFixed(2);
  }
  return `${minPurch.symbol}${formattedValue}`;
});

// Konfigurasi Tabs Koleksi
const activeCollection = ref("volumeOne");

const collectionTabs = [
  { id: "volumeOne", label: "Vol 1: Goddess Of The Sun" },
  { id: "volumeTwo", label: "Vol 2: Red Chapter" },
  { id: "volumeThree", label: "Vol 3: Raya Heirloom" },
  { id: "volumeFour", label: "Vol 4: In Between Us" },
  { id: "leatherBelt", label: "Leather Belt" },
  { id: "kovari", label: "Kovari" },
];

const activeCollectionData = computed(() => {
  return state[activeCollection.value] || [];
});

const getDiscountStatus = (p) => {
  const discObj = getDiscountToDisplay(p);
  if (!p || !discObj || !discObj.value) {
    return { active: false, upcoming: false, expired: false };
  }
  const now = new Date();
  let active = true,
    upcoming = false,
    expired = false;
  if (p.discount_start_date) {
    const startDate = convertToWIB(p.discount_start_date);
    if (now < startDate) {
      active = false;
      upcoming = true;
    }
  }
  if (p.discount_end_date) {
    const endDate = convertToWIB(p.discount_end_date);
    if (now > endDate) {
      active = false;
      expired = true;
    }
  }
  return { active, upcoming, expired };
};

const getPriceToDisplay = (product) => {
  if (!product) return { value: 0, curr: "IDR" };
  const curr = currentCurrency.value;
  if (curr === "IDR") return { value: product.price, curr: "IDR" };
  const prices =
    typeof product.prices === "string" ? JSON.parse(product.prices) : product.prices || {};
  if (prices[curr]) {
    return { value: parseFloat(prices[curr]), curr: curr };
  }
  return { value: product.price, curr: "IDR" };
};

const getDiscountToDisplay = (product) => {
  if (!product) return null;
  const curr = currentCurrency.value;
  if (curr === "IDR")
    return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
  const discountPrices =
    typeof product.discount_prices === "string"
      ? JSON.parse(product.discount_prices)
      : product.discount_prices || {};
  if (discountPrices[curr]) {
    return { value: parseFloat(discountPrices[curr]), curr: curr };
  }
  return product.discount_price ? { value: product.discount_price, curr: "IDR" } : null;
};

const formatCurrencyDisplay = (priceObj) => {
  if (!priceObj) return "";
  const { value, curr } = priceObj;
  const symbols = { USD: "$", SGD: "S$", EUR: "€", AUD: "A$", MYR: "RM", IDR: "Rp " };
  const formatter = new Intl.NumberFormat(curr === "IDR" ? "id-ID" : "en-US", {
    minimumFractionDigits: curr === "IDR" ? 0 : 2,
    maximumFractionDigits: curr === "IDR" ? 0 : 2,
  });
  return `${symbols[curr] || curr + " "}${formatter.format(value)}`;
};

const vReveal = {
  mounted: (el) => {
    el.classList.add(
      "opacity-0",
      "translate-y-12",
      "transition-all",
      "duration-[1000ms]",
      "ease-out"
    );
    const observer = new IntersectionObserver(
      (entries, observerInstance) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            el.classList.remove("opacity-0", "translate-y-12");
            el.classList.add("opacity-100", "translate-y-0");
            observerInstance.unobserve(el);
          }
        });
      },
      { threshold: 0.1, rootMargin: "0px 0px -50px 0px" }
    );
    observer.observe(el);
  },
};

const router = useRouter();

const fetchLatestReviews = async () => {
  isLoadingReviews.value = true;
  try {
    const res = await axios.get(`${BASE_URL}/home/reviews`);
    publicReviews.value = res.data;
  } catch (error) {
    console.error("Gagal mengambil data review:", error);
  } finally {
    isLoadingReviews.value = false;
  }
};

const initData = async () => {
  if (!state.isHomeLoaded) {
    isLoading.value = true;
    await fetchHomeData();
    isLoading.value = false;
  } else {
    fetchHomeData();
  }
  fetchLatestReviews();
};

const navigateToSpecificProduct = async (query) => {
  try {
    const res = await axios.get(`${BASE_URL}/home/find-product`, { params: { query } });
    router.push(`/products/${res.data.slug || res.data.id}`);
  } catch (err) {
    console.error("Product link broken or not found");
  }
};

const closePopup = () => {
  showPromoPopup.value = false;
};

const claimPromo = async () => {
  if (!promoEmail.value) {
    return Swal.fire({
      toast: true,
      position: "top-end",
      icon: "warning",
      title: "Please enter your email",
      showConfirmButton: false,
      timer: 3000,
    });
  }
  isClaimingPromo.value = true;
  try {
    const payload = { email: promoEmail.value, currency: currentCurrency.value };
    if (ACTIVE_POPUP.value === "merdeka") payload.campaign = "SOLHER17";
    await axios.post(`${BASE_URL}/promo/claim`, payload);
    Swal.fire({
      icon: "success",
      title: "Promo Claimed!",
      text: `We've sent the exclusive promo code to ${promoEmail.value}. Check your inbox or spam folder!`,
      confirmButtonColor: "#000",
    });
    closePopup();
    if (!localStorage.getItem("token")) router.push("/register");
  } catch (error) {
    Swal.fire({
      toast: true,
      position: "top-end",
      icon: "error",
      title: error.response?.data?.message || "Failed to claim promo",
      showConfirmButton: false,
      timer: 4000,
    });
  } finally {
    isClaimingPromo.value = false;
  }
};

const handleStorageChange = (e) => {
  if (e.key === "currency") updateCurrencyState();
};

onMounted(() => {
  initData();
  const userStr = localStorage.getItem("user");
  if (userStr && userStr !== "undefined") {
    try {
      userData.value = JSON.parse(userStr);
    } catch (e) {}
  }
  startSlider();
  nextTick(() => {
    setTimeout(() => {
      showPromoPopup.value = true;
    }, 100);
  });
  window.addEventListener("currency-changed", updateCurrencyState);
  window.addEventListener("storage", handleStorageChange);
});

onUnmounted(() => {
  if (slideInterval) clearInterval(slideInterval);
  window.removeEventListener("currency-changed", updateCurrencyState);
  window.removeEventListener("storage", handleStorageChange);
});
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
  overscroll-behavior-x: contain;
  -webkit-overflow-scrolling: touch;
}
.scrollbar-hide::-webkit-scrollbar {
  display: none;
}
.contain {
  contain: layout paint;
}
.banner-fade-enter-active,
.banner-fade-leave-active {
  transition: opacity 1.5s ease-in-out;
}
.banner-fade-enter-from,
.banner-fade-leave-to {
  opacity: 0;
}
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.4s ease, transform 0.4s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}
</style>