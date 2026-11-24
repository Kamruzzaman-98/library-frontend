<script setup>
import { ref, onMounted, watch } from "vue";
import { Heart } from "lucide-vue-next";
import apiClient from "../api/axios";
import { useAuthStore } from "../stores/auth";

import { useToastStore } from "../stores/toast";

//For image
const storageUrl =
  import.meta.env.VITE_STORAGE_BASE_URL ||
  "[http://127.0.0.1:8000](http://127.0.0.1:8000)";

const books = ref([]);
const categories = ref([]);
const search = ref("");
const selectedCategory = ref("");
const loading = ref(false);
const authStore = useAuthStore();
const requestingBookId = ref(null);

const toast = useToastStore();
const reservingBookId = ref(null);

const wishlistedBookIds = ref([]);

const fetchMyWishlistIds = async () => {
  if (!authStore.isAuthenticated) {
    wishlistedBookIds.value = [];
    return;
  }

  try {
    const res = await apiClient.get("/my-wishlist");

    wishlistedBookIds.value = res.data.data.map((item) => item.book_id);
  } catch (err) {
    console.error(err);
  }
};

const handleToggleWishlist = async (bookId) => {
  if (!authStore.isAuthenticated) {
    toast.error("পছন্দের তালিকায় বই রাখতে প্রথমে লগইন করুন।");
    return;
  }

  try {
    const res = await apiClient.post("/wishlist/toggle", {
      book_id: bookId,
    });

    if (res.data.added) {
      wishlistedBookIds.value.push(bookId);
    } else {
      wishlistedBookIds.value = wishlistedBookIds.value.filter(
        (id) => id !== bookId,
      );
    }

    toast.success(res.data.message);
  } catch (err) {
    toast.error("উইশলিস্ট আপডেট করা যায়নি!");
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

const fetchBooks = async () => {
  loading.value = true;
  try {
    const params = {};
    if (search.value) params.search = search.value;
    if (selectedCategory.value) params.category_id = selectedCategory.value;

    const res = await apiClient.get("/books", { params });
    books.value = res.data.data.data; // paginate response
  } catch (err) {
    console.error("বই লোড এরর:", err);
  } finally {
    loading.value = false;
  }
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

// সার্চ বা ক্যাটাগরি বদলালে অটো ফেচ হবে
watch([search, selectedCategory], () => {
  fetchBooks();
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
        class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden flex flex-col justify-between hover:shadow-md transition"
      >
        <div
          class="h-48 bg-slate-100 flex items-center justify-center overflow-hidden"
        >
          <img
            v-if="book.cover_image"
            :src="storageUrl + book.cover_image"
            :alt="book.title"
            class="h-full w-full object-cover"
          />
          <span v-else class="text-slate-400 font-medium">কভার ছবি নেই</span>
        </div>

        <div class="p-4 flex-grow">
          <span
            class="text-xs bg-emerald-50 text-emerald-700 font-semibold px-2 py-0.5 rounded"
          >
            {{ book.category?.name }}
          </span>

          <div class="flex items-center justify-between gap-2 mt-2">
            <!-- Book Title -->
            <h3 class="text-lg font-bold text-slate-800 line-clamp-1 flex-1">
              {{ book.title }}
            </h3>

            <button
              @click.stop="handleToggleWishlist(book.id)"
              :disabled="wishlistLoadingId === book.id"
              class="shrink-0 p-1.5 rounded-full hover:bg-red-50 transition"
              :title="
                wishlistedBookIds.includes(Number(book.id))
                  ? 'পছন্দের তালিকা থেকে সরান'
                  : 'পছন্দের তালিকায় রাখুন'
              "
            >
              <Heart
                class="w-5 h-5 transition"
                :class="
                  wishlistedBookIds.includes(Number(book.id))
                    ? 'fill-red-500 text-red-500'
                    : 'text-slate-400'
                "
              />
            </button>
          </div>
          <p class="text-sm text-slate-600">লেখক: {{ book.author }}</p>
          <button
            @click="openBookReviews(book)"
            class="mt-2 inline-flex items-center space-x-1 text-xs font-semibold text-amber-600 hover:text-amber-700 bg-amber-50 px-2 py-0.5 rounded w-fit"
            title="পাঠকদের রিভিউ পড়ুন"
          >
            <span
              >★
              {{
                book.reviews_avg_rating
                  ? Number(book.reviews_avg_rating).toFixed(1)
                  : "নতুন"
              }}</span
            >
            <span class="text-slate-400 font-normal"
              >({{ book.reviews_count || 0 }} রিভিউ)</span
            >
          </button>
          <p v-if="book.shelf_no" class="text-xs text-slate-500 mt-1">
            শেলফ নং: {{ book.shelf_no }}
          </p>
        </div>

        <div
          class="px-4 py-3 bg-slate-50 border-t border-slate-100 flex justify-between items-center text-xs"
        >
          <span
            :class="
              book.available_copies > 0
                ? 'text-emerald-600 font-semibold'
                : 'text-red-500 font-semibold'
            "
          >
            {{
              book.available_copies > 0
                ? `মজুদ: ${book.available_copies} টি`
                : "স্টক শেষ"
            }}
          </span>
          <span class="text-slate-400">মোট কপি: {{ book.total_copies }}</span>
        </div>

        <div class="p-3 bg-white border-t border-slate-100">
          <button
            v-if="book.available_copies > 0"
            @click="handleRequestBook(book.id)"
            :disabled="requestingBookId === book.id"
            class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-medium py-1.5 rounded-lg text-xs transition"
          >
            {{
              requestingBookId === book.id
                ? "আবেদন হচ্ছে..."
                : "পড়ার আবেদন করুন"
            }}
          </button>

          <button
            v-else
            @click="handleReserveBook(book.id)"
            :disabled="reservingBookId === book.id"
            class="w-full bg-amber-500 hover:bg-amber-600 text-white font-medium py-1.5 rounded-lg text-xs transition"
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
