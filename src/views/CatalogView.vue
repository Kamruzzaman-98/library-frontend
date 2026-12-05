<script setup>
import { ref, onMounted, watch, onUnmounted } from "vue";
import { Heart } from "lucide-vue-next";
import apiClient from "../api/axios";
import { useAuthStore } from "../stores/auth";
import { useToastStore } from "../stores/toast";
import Pagination from "../components/Pagination.vue";

const storageUrl =
  import.meta.env.VITE_STORAGE_BASE_URL || "http://127.0.0.1:8000";

const books = ref([]);
const categories = ref([]);
const paginationMeta = ref(null);
const search = ref("");
const selectedCategory = ref("");
const loading = ref(false);
const authStore = useAuthStore();
const requestingBookId = ref(null);

const toast = useToastStore();
const reservingBookId = ref(null);

const wishlistedBookIds = ref(new Set());
const wishlistLoadingId = ref(null);

const fetchMyWishlistIds = async () => {
  if (!authStore.isAuthenticated) {
    wishlistedBookIds.value = new Set();
    return;
  }

  try {
    const res = await apiClient.get("/my-wishlist/ids");

    wishlistedBookIds.value = new Set(res.data.data.map(Number));
  } catch (err) {
    console.error("Wishlist IDs Load Error:", err);
  }
};

const handleToggleWishlist = async (bookId) => {
  if (!authStore.isAuthenticated) {
    toast.error("পছন্দের তালিকায় বই রাখতে প্রথমে লগইন করুন।");
    return;
  }

  const id = Number(bookId);

  if (wishlistLoadingId.value === id) return;

  wishlistLoadingId.value = id;

  try {
    const res = await apiClient.post("/wishlist/toggle", {
      book_id: id,
    });

    const updatedIds = new Set(wishlistedBookIds.value);

    if (res.data.added) {
      updatedIds.add(id);
    } else {
      updatedIds.delete(id);
    }

    wishlistedBookIds.value = updatedIds;

    toast.success(res.data.message);
  } catch (err) {
    toast.error(err.response?.data?.message || "উইশলিস্ট আপডেট করা যায়নি!");
  } finally {
    wishlistLoadingId.value = null;
  }
};

const fetchCategories = async () => {
  try {
    const res = await apiClient.get("/categories");
    categories.value = res.data.data;
  } catch (err) {
    console.error("ক্যাটাগরি লোড এরর:", err);
  }
};

const fetchBooks = async (page = 1) => {
  loading.value = true;

  try {
    const params = {};

    if (search.value) params.search = search.value;
    if (selectedCategory.value) {
      params.category_id = selectedCategory.value;
    }

    params.page = page;

    const res = await apiClient.get("/books", { params });

    books.value = res.data.data.data;

    paginationMeta.value = {
      current_page: res.data.data.current_page,
      last_page: res.data.data.last_page,
      total: res.data.data.total,
      from: res.data.data.from,
      to: res.data.data.to,
    };
  } catch (err) {
    console.error("বই লোড এরর:", err);

    books.value = [];
    paginationMeta.value = null;
  } finally {
    loading.value = false;
  }
};

const handlePageChange = (page) => {
  fetchBooks(page);
};

const handleRequestBook = async (bookId) => {
  if (!authStore.isAuthenticated) {
    alert("বইয়ের জন্য আবেদন করতে প্রথমে লগইন করুন।");
    return;
  }

  requestingBookId.value = bookId;
  try {
    const res = await apiClient.post("/borrow-request", { book_id: bookId });
    alert(res.data.message);
  } catch (error) {
    alert(error.response?.data?.message || "আবেদন সম্পন্ন করা যায়নি!");
  } finally {
    requestingBookId.value = null;
  }
};

const handleReserveBook = async (bookId) => {
  if (!authStore.isAuthenticated) {
    toast.error("বই রিজার্ভ করতে প্রথমে লগইন করুন।");
    return;
  }

  reservingBookId.value = bookId;
  try {
    const res = await apiClient.post("/reservations", { book_id: bookId });
    toast.success(res.data.message);
  } catch (error) {
    toast.error(
      error.response?.data?.message || "রিজার্ভেশন সম্পন্ন করা যায়নি!",
    );
  } finally {
    reservingBookId.value = null;
  }
};

const isReviewsListOpen = ref(false);
const activeBookReviews = ref([]);
const activeBookTitle = ref("");
const loadingReviews = ref(false);

const openBookReviews = async (book) => {
  activeBookTitle.value = book.title;
  activeBookReviews.value = [];
  isReviewsListOpen.value = true;
  loadingReviews.value = true;

  try {
    const res = await apiClient.get(`/books/${book.id}/reviews`);
    activeBookReviews.value = res.data.data.reviews;
  } catch (err) {
    console.error("রিভিউ লোড এরর:", err);
  } finally {
    loadingReviews.value = false;
  }
};

let searchTimer = null;

watch([search, selectedCategory], () => {
  clearTimeout(searchTimer);

  searchTimer = setTimeout(() => {
    fetchBooks(1);
  }, 400);
});

onUnmounted(() => {
  clearTimeout(searchTimer);
});

onMounted(() => {
  fetchCategories();
  fetchBooks();
  fetchMyWishlistIds();
});
</script>

<template>
  <div class="max-w-7xl mx-auto px-4 py-8">
    <div class="text-center mb-8">
      <h1 class="text-3xl font-extrabold text-slate-800">
        পাঠাগারের বই ক্যাটালগ
      </h1>
      <p class="text-slate-500 mt-2">
        আপনার পছন্দের বই খুঁজুন এবং সংগ্রহ করতে পাঠাগারে আসুন
      </p>
    </div>

    <!-- Search & Filter Bar -->
    <div class="flex flex-col md:flex-row gap-4 mb-8">
      <input
        v-model="search"
        type="text"
        placeholder="বইয়ের নাম বা লেখক খুঁজুন..."
        class="flex-grow border rounded-lg px-4 py-2 text-slate-700 focus:outline-none focus:ring-2 focus:ring-emerald-500 bg-white"
      />
      <select
        v-model="selectedCategory"
        class="border rounded-lg px-4 py-2 text-slate-700 focus:outline-none focus:ring-2 focus:ring-emerald-500 bg-white"
      >
        <option value="">সব ক্যাটাগরি</option>
        <option v-for="cat in categories" :key="cat.id" :value="cat.id">
          {{ cat.name }} ({{ cat.books_count }})
        </option>
      </select>
    </div>

    <!-- Loading State -->
    <div v-if="loading" class="text-center py-12 text-slate-500">
      বই লোড হচ্ছে...
    </div>

    <!-- Empty State -->
    <div
      v-else-if="books.length === 0"
      class="text-center py-12 text-slate-500"
    >
      কোনো বই খুঁজে পাওয়া যায়নি।
    </div>

    <!-- Books Grid -->

    <div
      v-else
      class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6"
    >
      <div
        v-for="book in books"
        :key="book.id"
        class="group bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300 flex flex-col"
      >
        <!-- Book Cover -->
        <div
          class="relative h-[245px] bg-[#eef1f6] flex items-center justify-center p-3 overflow-hidden"
        >
          <img
            v-if="book.cover_image"
            :src="storageUrl + book.cover_image"
            :alt="book.title"
            loading="lazy"
            class="w-full h-full object-contain"
          />

          <div v-else class="flex flex-col items-center text-slate-400">
            <span class="text-5xl">📚</span>
            <span class="text-xs mt-2">কভার ছবি নেই</span>
          </div>

          <button
            @click.stop="handleToggleWishlist(book.id)"
            :disabled="wishlistLoadingId === Number(book.id)"
            class="absolute top-3 right-3 w-9 h-9 rounded-full bg-white shadow-md flex items-center justify-center hover:bg-red-50 transition disabled:opacity-50"
            :title="
              wishlistedBookIds.has(Number(book.id))
                ? 'পছন্দের তালিকা থেকে সরান'
                : 'পছন্দের তালিকায় রাখুন'
            "
          >
            <Heart
              class="w-5 h-5 transition-colors duration-200"
              :class="
                wishlistedBookIds.has(Number(book.id))
                  ? 'fill-red-500 text-red-500'
                  : 'text-slate-400'
              "
            />
          </button>
        </div>

        <div class="book-info p-4 flex flex-col flex-1">
          <!-- Category -->
          <span
            class="inline-block w-fit px-3 py-1 bg-[#eaf1fa] text-[#286090] rounded-full text-xs font-semibold mb-2.5"
          >
            {{ book.category?.name || "অন্যান্য" }}
          </span>

          <!-- Title -->
          <h3
            class="text-[15px] leading-5 font-bold text-[#142b4a] line-clamp-2"
          >
            {{ book.title }}
          </h3>

          <!-- Author: ঠিক Title-এর নিচে -->
          <p class="text-[13px] leading-5 text-slate-500">
            লেখক: {{ book.author || "অজানা" }}
          </p>

          <!-- Rating -->
          <button
            @click="openBookReviews(book)"
            class="flex items-center gap-1 w-fit text-[13px] leading-5 text-amber-500 hover:text-amber-600 mt-1"
          >
            <span>★</span>
            <span class="font-bold">
              {{
                book.reviews_avg_rating
                  ? Number(book.reviews_avg_rating).toFixed(1)
                  : "নতুন"
              }}
            </span>
            <span class="text-xs text-slate-400">
              ({{ book.reviews_count || 0 }} রিভিউ)
            </span>
          </button>

          <!-- Shelf -->
          <p v-if="book.shelf_no" class="text-xs leading-4 text-slate-500 mt-1">
            শেলফ নং: {{ book.shelf_no }}
          </p>

          <!-- Stock Information -->
          <div class="border-t border-slate-100 pt-3 mt-auto">
            <div class="flex justify-between items-center text-xs mb-3">
              <span
                :class="
                  book.available_copies > 0
                    ? 'text-emerald-600 font-bold'
                    : 'text-red-500 font-bold'
                "
              >
                {{
                  book.available_copies > 0
                    ? `উপলব্ধ: ${book.available_copies} টি`
                    : "স্টক শেষ"
                }}
              </span>
            </div>
            <button
              v-if="book.available_copies > 0"
              @click="handleRequestBook(book.id)"
              :disabled="requestingBookId === book.id"
              class="w-full bg-[#142b4a] hover:bg-[#286090] disabled:opacity-50 text-white py-2.5 rounded-lg text-sm font-semibold transition"
            >
              {{
                requestingBookId === book.id
                  ? "আবেদন হচ্ছে..."
                  : "পড়ার আবেদন করুন"
              }}
            </button>

            <!-- Reserve Button -->
            <button
              v-else
              @click="handleReserveBook(book.id)"
              :disabled="reservingBookId === book.id"
              class="w-full bg-[#ffbd59] hover:bg-amber-500 disabled:opacity-50 text-[#142b4a] py-2.5 rounded-lg text-sm font-bold transition"
            >
              {{
                reservingBookId === book.id
                  ? "রিজার্ভ হচ্ছে..."
                  : "রিজার্ভ করুন (Waitlist)"
              }}
            </button>
          </div>
        </div>
      </div>
    </div>
    <!-- Pagination Component -->
    <Pagination
      v-if="!loading && paginationMeta"
      :meta="paginationMeta"
      @page-change="handlePageChange"
    />
  </div>
  <!-- Book Reviews Reader Modal -->
  <div
    v-if="isReviewsListOpen"
    style="
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.65);
      z-index: 60;
    "
    class="flex items-center justify-center p-4"
  >
    <div
      class="bg-white rounded-2xl max-w-lg w-full p-6 shadow-2xl space-y-4 max-h-[85vh] overflow-y-auto"
    >
      <div class="flex justify-between items-center border-b pb-3">
        <div>
          <h3 class="text-lg font-bold text-slate-800">
            পাঠকদের মতামত ও রিভিউ
          </h3>
          <p class="text-xs text-emerald-700 font-semibold">
            {{ activeBookTitle }}
          </p>
        </div>
        <button
          @click="isReviewsListOpen = false"
          class="text-slate-400 hover:text-slate-600 text-2xl leading-none"
        >
          &times;
        </button>
      </div>

      <div
        v-if="loadingReviews"
        class="text-center py-6 text-slate-400 text-sm"
      >
        রিভিউ লোড হচ্ছে...
      </div>
      <div
        v-else-if="activeBookReviews.length === 0"
        class="text-center py-8 text-slate-400 text-sm"
      >
        এই বইটিতে এখনো কোনো রিভিউ দেওয়া হয়নি।
      </div>
      <div v-else class="space-y-3">
        <div
          v-for="rev in activeBookReviews"
          :key="rev.id"
          class="p-3.5 rounded-xl bg-slate-50 border border-slate-200/80"
        >
          <div class="flex justify-between items-center">
            <span class="font-bold text-xs text-slate-800">{{
              rev.user?.name
            }}</span>
            <span class="text-amber-500 text-xs font-bold"
              >{{ "★".repeat(rev.rating)
              }}{{ "☆".repeat(5 - rev.rating) }}</span
            >
          </div>
          <p
            v-if="rev.comment"
            class="text-xs text-slate-600 mt-1.5 leading-relaxed"
          >
            {{ rev.comment }}
          </p>
          <p v-else class="text-[11px] text-slate-400 italic mt-1">
            শুধুমাত্র স্টার রেটিং দিয়েছেন
          </p>
        </div>
      </div>
    </div>
  </div>
</template>
