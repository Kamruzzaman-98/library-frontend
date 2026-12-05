<script setup>
import { ref, onMounted, reactive } from "vue";
import apiClient from "../api/axios";
import { useToastStore } from "../stores/toast";
import Pagination from "../components/Pagination.vue";

const storageUrl =
  import.meta.env.VITE_STORAGE_BASE_URL || "http://127.0.0.1:8000";

const toast = useToastStore();

const records = ref([]);
const reservations = ref([]);
const loading = ref(false);
const reservingBookId = ref(null);
const wishlists = ref([]);
const activeTab = ref("borrows");

const pagination = reactive({
  borrows: {
    current_page: 1,
    last_page: 1,
    per_page: 10,
    total: 0,
    from: null,
    to: null,
  },

  wishlist: {
    current_page: 1,
    last_page: 1,
    per_page: 10,
    total: 0,
    from: null,
    to: null,
  },

  reservations: {
    current_page: 1,
    last_page: 1,
    per_page: 10,
    total: 0,
    from: null,
    to: null,
  },
});

const isReviewModalOpen = ref(false);
const submittingReview = ref(false);
const selectedBookForReview = ref(null);

const isReviewsListOpen = ref(false);
const activeBookReviews = ref([]);
const activeBookTitle = ref("");
const loadingReviews = ref(false);

const reviewForm = reactive({
  book_id: null,
  rating: 5,
  comment: "",
});

const openReviewModal = (book) => {
  selectedBookForReview.value = book;
  reviewForm.book_id = book.id;
  reviewForm.rating = 5;
  reviewForm.comment = "";
  isReviewModalOpen.value = true;
};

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
    toast.error("রিভিউ লোড করা যায়নি!");
  } finally {
    loadingReviews.value = false;
  }
};

const handleSubmitReview = async () => {
  submittingReview.value = true;

  try {
    const res = await apiClient.post("/reviews", reviewForm);
    toast.success(res.data.message);
    isReviewModalOpen.value = false;
  } catch (err) {
    toast.error(err.response?.data?.message || "রিভিউ জমা দেওয়া যায়নি!");
  } finally {
    submittingReview.value = false;
  }
};

const fetchData = async (tab = null) => {
  loading.value = true;

  try {
    const tabs = tab ? [tab] : ["borrows", "reservations", "wishlist"];

    await Promise.all(
      tabs.map(async (key) => {
        let res;

        if (key === "borrows") {
          res = await apiClient.get("/my-borrows", {
            params: {
              page: pagination.borrows.current_page,
              per_page: pagination.borrows.per_page,
            },
          });

          records.value = res.data.data.data;
        } else if (key === "reservations") {
          res = await apiClient.get("/my-reservations", {
            params: {
              page: pagination.reservations.current_page,
              per_page: pagination.reservations.per_page,
            },
          });

          reservations.value = res.data.data.data;
        } else if (key === "wishlist") {
          res = await apiClient.get("/my-wishlist", {
            params: {
              page: pagination.wishlist.current_page,
              per_page: pagination.wishlist.per_page,
            },
          });

          wishlists.value = res.data.data.data;
        }

        const data = res.data.data;

        pagination[key].current_page = data.current_page;
        pagination[key].last_page = data.last_page;
        pagination[key].total = data.total;
        pagination[key].from = data.from;
        pagination[key].to = data.to;
      }),
    );
  } catch (err) {
    console.error("তথ্য লোড এরর:", err);
    toast.error("তথ্য লোড করা যায়নি!");
  } finally {
    loading.value = false;
  }
};

const handlePageChange = async (tab, page) => {
  if (page < 1 || page > pagination[tab].last_page) {
    return;
  }

  pagination[tab].current_page = page;

  await fetchData(tab);
};

const handleRemoveWishlist = async (bookId) => {
  try {
    const res = await apiClient.post("/wishlist/toggle", { book_id: bookId });
    toast.success(res.data.message);
    pagination.wishlist.current_page = 1;
    await fetchData("wishlist");
  } catch (err) {
    toast.error("সরানো যায়নি!");
  }
};

const handleCancelReservation = async (id) => {
  if (!confirm("আপনি কি এই বইয়ের রিজার্ভেশন বাতিল করতে চান?")) return;
  try {
    const res = await apiClient.post(`/reservations/cancel/${id}`);
    toast.success(res.data.message);
    pagination.reservations.current_page = 1;
    await fetchData("reservations");
  } catch (err) {
    toast.error("বাতিল করা যায়নি!");
  }
};

const handleClaimReservedBook = async (bookId) => {
  try {
    const res = await apiClient.post("/borrow-request", { book_id: bookId });
    toast.success(res.data.message);
    pagination.borrows.current_page = 1;
    await fetchData("borrows");
  } catch (error) {
    toast.error(error.response?.data?.message || "আবেদন সম্পন্ন করা যায়নি!");
  }
};

const handleReserveBook = async (bookId) => {
  if (reservingBookId.value === bookId) return;

  reservingBookId.value = bookId;

  try {
    const res = await apiClient.post("/reservations", {
      book_id: bookId,
    });

    toast.success(res.data.message);

    await fetchData("wishlist");
  } catch (error) {
    toast.error(
      error.response?.data?.message || "রিজার্ভেশন সম্পন্ন করা যায়নি!",
    );
  } finally {
    reservingBookId.value = null;
  }
};

onMounted(() => {
  fetchData();
});
</script>

<template>
  <div class="max-w-5xl mx-auto px-4 py-8 space-y-6">
    <div>
      <h1 class="text-2xl font-bold text-slate-800">আমার লাইব্রেরি</h1>

      <p class="text-sm text-slate-500 mt-1">
        আপনার বই সংগ্রহ, পছন্দের তালিকা এবং রিজার্ভেশন পরিচালনা করুন।
      </p>
    </div>

    <!-- ================= TAB NAVIGATION ================= -->

    <div class="bg-white border border-slate-200 rounded-xl p-2 shadow-sm">
      <div class="grid grid-cols-3 gap-2">
        <!-- TAB 1: BORROWS -->

        <button
          @click="activeTab = 'borrows'"
          :class="
            activeTab === 'borrows'
              ? 'bg-emerald-600 text-white shadow-sm'
              : 'text-slate-600 hover:bg-slate-50'
          "
          class="px-2 sm:px-4 py-3 rounded-lg text-xs sm:text-sm font-semibold transition"
        >
          <span class="block"
            >আমার বইসমূহ ({{ pagination.borrows.total }})</span
          >
        </button>

        <button
          @click="activeTab = 'wishlist'"
          :class="
            activeTab === 'wishlist'
              ? 'bg-emerald-600 text-white shadow-sm'
              : 'text-slate-600 hover:bg-slate-50'
          "
          class="px-2 sm:px-4 py-3 rounded-lg text-xs sm:text-sm font-semibold transition"
        >
          <span class="block"
            >পছন্দের তালিকা ({{ pagination.wishlist.total }})</span
          >
        </button>

        <button
          @click="activeTab = 'reservations'"
          :class="
            activeTab === 'reservations'
              ? 'bg-emerald-600 text-white shadow-sm'
              : 'text-slate-600 hover:bg-slate-50'
          "
          class="px-2 sm:px-4 py-3 rounded-lg text-xs sm:text-sm font-semibold transition"
        >
          <span class="block"
            >রিজার্ভেশন ({{ pagination.reservations.total }})</span
          >
        </button>
      </div>
    </div>

    <div
      v-if="activeTab === 'borrows'"
      class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden"
    >
      <!-- Header -->

      <div class="px-4 sm:px-6 py-4 border-b border-slate-100">
        <h2 class="text-base font-bold text-slate-800">
          আমার বই সংগ্রহের হিস্ট্রি
        </h2>

        <p class="text-xs text-slate-500 mt-1">
          আপনার ইস্যুকৃত এবং ফেরত দেওয়া বইয়ের তালিকা।
        </p>
      </div>

      <!-- Loading -->

      <div v-if="loading" class="text-center py-12 text-slate-500">
        <div
          class="animate-spin rounded-full h-8 w-8 border-b-2 border-emerald-600 mx-auto mb-3"
        ></div>

        তথ্য লোড হচ্ছে...
      </div>

      <div v-else-if="records.length === 0" class="text-center py-12 px-4">
        <div class="text-4xl mb-3">📚</div>

        <h3 class="font-semibold text-slate-700">এখনো কোনো বই সংগ্রহ করেননি</h3>

        <p class="text-sm text-slate-400 mt-1">
          আপনার বই সংগ্রহের ইতিহাস এখানে দেখা যাবে।
        </p>
      </div>

      <div v-else class="overflow-x-auto">
        <table class="w-full text-left text-sm text-slate-600">
          <thead class="bg-slate-50 text-slate-700 text-xs uppercase">
            <tr>
              <th class="py-3 px-4 whitespace-nowrap">বইয়ের নাম</th>

              <th class="py-3 px-4 whitespace-nowrap">ইস্যুর তারিখ</th>

              <th class="py-3 px-4 whitespace-nowrap">ফেরতের শেষ তারিখ</th>

              <th class="py-3 px-4 whitespace-nowrap">বকেয়া জরিমানা</th>

              <th class="py-3 px-4 whitespace-nowrap">স্ট্যাটাস</th>
            </tr>
          </thead>

          <tbody class="divide-y divide-slate-100">
            <tr
              v-for="item in records"
              :key="item.id"
              class="hover:bg-slate-50/70 transition"
            >
              <td class="py-3 px-4 min-w-[180px]">
                <div class="font-semibold text-slate-800">
                  {{ item.book?.title }}
                </div>

                <div class="text-xs text-slate-400 mt-1">
                  {{ item.book?.author }}
                </div>
              </td>

              <td class="py-3 px-4 whitespace-nowrap text-xs">
                {{ item.issue_date || "---" }}
              </td>

              <td
                class="py-3 px-4 whitespace-nowrap text-xs font-medium text-amber-700"
              >
                {{ item.due_date || "---" }}
              </td>

              <td
                class="py-3 px-4 whitespace-nowrap font-bold text-xs"
                :class="
                  item.fine_amount > 0 ? 'text-red-600' : 'text-slate-400'
                "
              >
                {{
                  item.fine_amount > 0
                    ? `${item.fine_amount} ৳ (${item.overdue_days} দিন)`
                    : "০ ৳"
                }}
              </td>

              <td class="py-3 px-4 whitespace-nowrap">
                <span
                  v-if="item.status === 'pending'"
                  class="px-2 py-1 rounded-full text-xs bg-amber-100 text-amber-800 font-medium"
                >
                  আবেদন পেন্ডিং
                </span>

                <span
                  v-else-if="item.status === 'issued'"
                  class="px-2 py-1 rounded-full text-xs bg-blue-100 text-blue-800 font-medium"
                >
                  পড়ছেন (হাতে আছে)
                </span>

                <div
                  v-else-if="item.status === 'returned'"
                  class="flex flex-col items-start gap-2"
                >
                  <span
                    class="px-2 py-1 rounded-full text-xs bg-emerald-100 text-emerald-800 font-medium"
                  >
                    ফেরত দেওয়া হয়েছে
                  </span>

                  <button
                    @click="openReviewModal(item.book)"
                    class="text-xs bg-amber-50 hover:bg-amber-100 text-amber-700 border border-amber-200 px-3 py-1.5 rounded-lg font-semibold transition"
                  >
                    ★ রিভিউ দিন
                  </button>
                </div>

                <span
                  v-else
                  class="px-2 py-1 rounded-full text-xs bg-red-100 text-red-800 font-medium"
                >
                  বাতিল
                </span>
              </td>
            </tr>
          </tbody>
        </table>
        <Pagination
          :meta="pagination.borrows"
          @page-change="handlePageChange('borrows', $event)"
        />
      </div>
    </div>

    <!-- TAB 2: WISHLIST -->

    <div
      v-if="activeTab === 'wishlist'"
      class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden"
    >
      <!-- Wishlist Header -->

      <div class="px-4 sm:px-6 py-4 border-b border-slate-100">
        <div class="flex justify-between items-center flex-wrap gap-2">
          <div>
            <h2 class="text-base font-bold text-slate-800">
              ❤️ আমার পছন্দের বই
            </h2>

            <p class="text-xs text-slate-500 mt-1">
              আপনার পছন্দের বইগুলো এখানে সংরক্ষিত রয়েছে।
            </p>
          </div>

          <span
            class="text-xs font-semibold bg-rose-50 text-rose-600 px-3 py-2 rounded-full"
          >
            {{ pagination.wishlist.total }} টি বই
          </span>
        </div>
      </div>

      <!-- Loading -->

      <div v-if="loading" class="text-center py-12 text-slate-500">
        <div
          class="animate-spin rounded-full h-8 w-8 border-b-2 border-emerald-600 mx-auto mb-3"
        ></div>

        তথ্য লোড হচ্ছে...
      </div>

      <!-- Empty State -->

      <div v-else-if="wishlists.length === 0" class="text-center py-16 px-4">
        <div class="text-5xl mb-4">❤️</div>

        <h3 class="font-semibold text-slate-700">আপনার Wishlist এখনো খালি</h3>

        <p class="text-sm text-slate-400 mt-2">
          পছন্দের বই Wishlist-এ যোগ করলে এখানে দেখতে পাবেন।
        </p>
      </div>

      <!-- Book Cards -->

      <div v-else class="p-4 sm:p-6">
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
          <div
            v-for="wish in wishlists"
            :key="wish.id"
            class="bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-lg hover:-translate-y-1 transition duration-300 flex flex-col"
          >
            <!-- Book Image -->

            <div
              class="relative bg-slate-100 h-56 flex items-center justify-center p-4"
            >
              <img
                v-if="wish.book?.cover_image"
                :src="
                  wish.book.cover_image.startsWith('http')
                    ? wish.book.cover_image
                    : storageUrl + wish.book.cover_image
                "
                :alt="wish.book?.title"
                class="w-full h-full object-contain"
                loading="lazy"
              />

              <div
                v-else
                class="flex flex-col items-center justify-center text-slate-400"
              >
                <span class="text-5xl mb-2">📚</span>
                <span class="text-xs">Book Cover</span>
              </div>

              <!-- Favorite Badge -->

              <span
                class="absolute top-3 right-3 bg-white text-rose-500 rounded-full w-9 h-9 flex items-center justify-center shadow-sm text-lg"
              >
                ♥
              </span>
            </div>

            <!-- Book Information -->

            <div class="p-4 flex flex-col flex-1">
              <!-- Category -->

              <span
                class="inline-block self-start px-3 py-1 bg-blue-50 text-blue-700 rounded-full text-xs font-semibold mb-3"
              >
                {{ wish.book?.category?.name || "Uncategorized" }}
              </span>

              <!-- Title -->

              <h3 class="text-base font-bold text-slate-800 mb-1 line-clamp-2">
                {{ wish.book?.title }}
              </h3>

              <!-- Author -->

              <p class="text-xs text-slate-500 mb-3">
                By {{ wish.book?.author || "Unknown Author" }}
              </p>

              <!-- Rating & Review -->
              <button
                v-if="wish.book"
                @click="openBookReviews(wish.book)"
                class="flex items-center gap-1 w-fit text-[13px] leading-5 text-amber-500 hover:text-amber-600 mb-3 transition"
              >
                <span>★</span>

                <span class="font-bold">
                  {{
                    wish.book.reviews_avg_rating
                      ? Number(wish.book.reviews_avg_rating).toFixed(1)
                      : "নতুন"
                  }}
                </span>

                <span class="text-xs text-slate-400">
                  ({{ wish.book.reviews_count || 0 }} রিভিউ)
                </span>
              </button>

              <!-- Availability -->

              <div class="mb-4 mt-auto">
                <span
                  v-if="wish.book?.available_copies > 0"
                  class="inline-flex items-center gap-1 text-xs text-emerald-600 font-semibold"
                >
                  <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
                  মজুদ আছে ({{ wish.book?.available_copies }} কপি)
                </span>

                <span
                  v-else
                  class="inline-flex items-center gap-1 text-xs text-red-500 font-semibold"
                >
                  <span class="w-2 h-2 rounded-full bg-red-500"></span>
                  স্টক শেষ
                </span>
              </div>

              <!-- Action Buttons -->

              <div class="flex gap-2">
                <!-- Stock Available: Borrow Request -->

                <button
                  v-if="wish.book?.available_copies > 0"
                  @click="handleClaimReservedBook(wish.book_id)"
                  class="flex-1 bg-[#142b4a] hover:bg-[#286090] text-white py-2.5 rounded-lg text-xs font-semibold transition"
                >
                  বই সংগ্রহ করুন
                </button>

                <!-- Stock Out: Reservation / Waitlist -->

                <button
                  v-else
                  @click="handleReserveBook(wish.book_id)"
                  :disabled="reservingBookId === wish.book_id"
                  class="flex-1 bg-[#ffbd59] hover:bg-amber-500 disabled:opacity-50 text-[#142b4a] py-2.5 rounded-lg text-xs font-bold transition"
                >
                  {{
                    reservingBookId === wish.book_id
                      ? "রিজার্ভ হচ্ছে..."
                      : "রিজার্ভ করুন"
                  }}
                </button>

                <!-- Remove Wishlist -->

                <button
                  @click="handleRemoveWishlist(wish.book_id)"
                  class="flex-1 bg-rose-50 hover:bg-rose-100 text-rose-600 py-2.5 rounded-lg text-xs font-semibold transition"
                >
                  ♥ সরিয়ে ফেলুন
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Pagination -->

        <div class="mt-6">
          <Pagination
            :meta="pagination.wishlist"
            @page-change="handlePageChange('wishlist', $event)"
          />
        </div>
      </div>
    </div>

    <!-- TAB 3: RESERVATIONS -->

    <div
      v-if="activeTab === 'reservations'"
      class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden"
    >
      <div class="px-4 sm:px-6 py-4 border-b border-slate-100 bg-amber-50/50">
        <h2 class="text-base font-bold text-slate-800">
          আমার রিজার্ভকৃত বইসমূহ
        </h2>

        <p class="text-xs text-slate-500 mt-1">
          আপনার অপেক্ষমান এবং সংগ্রহের জন্য প্রস্তুত বইয়ের তালিকা।
        </p>
      </div>

      <div v-if="reservations.length === 0" class="text-center py-12 px-4">
        <div class="text-4xl mb-3">🔖</div>

        <h3 class="font-semibold text-slate-700">
          বর্তমানে কোনো রিজার্ভেশন নেই
        </h3>

        <p class="text-sm text-slate-400 mt-1">
          রিজার্ভ করা বইগুলো এখানে দেখতে পাবেন।
        </p>
      </div>

      <div v-else class="overflow-x-auto">
        <table class="w-full text-left text-sm text-slate-600">
          <thead class="bg-slate-50 text-slate-700 text-xs uppercase">
            <tr>
              <th class="py-3 px-4 whitespace-nowrap">বইয়ের নাম</th>

              <th class="py-3 px-4 whitespace-nowrap">লেখক</th>

              <th class="py-3 px-4 whitespace-nowrap">স্ট্যাটাস</th>

              <th class="py-3 px-4 text-right whitespace-nowrap">অ্যাকশন</th>
            </tr>
          </thead>

          <tbody class="divide-y divide-slate-100">
            <tr
              v-for="res in reservations"
              :key="res.id"
              class="hover:bg-slate-50/70 transition"
            >
              <td class="py-3 px-4 font-semibold text-slate-800 min-w-[150px]">
                {{ res.book?.title }}
              </td>

              <td class="py-3 px-4 text-sm">
                {{ res.book?.author }}
              </td>

              <td class="py-3 px-4 whitespace-nowrap">
                <span
                  v-if="res.status === 'notified'"
                  class="px-2.5 py-1 rounded-full text-xs bg-emerald-100 text-emerald-800 font-bold"
                >
                  বইটি ফেরত এসেছে!
                </span>

                <span
                  v-else-if="res.status === 'waiting'"
                  class="px-2.5 py-1 rounded-full text-xs bg-amber-100 text-amber-800 font-medium"
                >
                  সিরিয়ালে অপেক্ষমান
                </span>

                <span
                  v-else
                  class="px-2.5 py-1 rounded-full text-xs bg-slate-100 text-slate-500"
                >
                  {{ res.status }}
                </span>
              </td>

              <td class="py-3 px-4 text-right whitespace-nowrap">
                <div class="flex justify-end items-center gap-3">
                  <button
                    v-if="res.status === 'notified'"
                    @click="handleClaimReservedBook(res.book_id)"
                    class="bg-emerald-600 hover:bg-emerald-700 text-white px-3 py-1.5 rounded-lg text-xs font-semibold transition"
                  >
                    পড়ার আবেদন
                  </button>

                  <button
                    v-if="res.status === 'waiting' || res.status === 'notified'"
                    @click="handleCancelReservation(res.id)"
                    class="text-xs text-red-500 hover:text-red-700 font-semibold transition"
                  >
                    বাতিল করুন
                  </button>

                  <span
                    v-if="res.status !== 'waiting' && res.status !== 'notified'"
                    class="text-xs text-slate-400"
                  >
                    ---
                  </span>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
        <Pagination
          :meta="pagination.reservations"
          @page-change="handlePageChange('reservations', $event)"
        />
      </div>
    </div>

    <!-- ================= BOOK REVIEWS LIST MODAL ================= -->

    <div
      v-if="isReviewsListOpen"
      class="fixed inset-0 bg-slate-900/65 z-[60] flex items-center justify-center p-4"
      @click.self="isReviewsListOpen = false"
    >
      <div
        class="bg-white rounded-2xl max-w-lg w-full p-6 shadow-2xl space-y-4 max-h-[85vh] overflow-y-auto"
      >
        <!-- Modal Header -->

        <div class="flex justify-between items-center border-b pb-3">
          <div>
            <h3 class="text-lg font-bold text-slate-800">
              পাঠকদের মতামত ও রিভিউ
            </h3>

            <p class="text-xs text-emerald-700 font-semibold mt-1">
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

        <!-- Loading -->

        <div
          v-if="loadingReviews"
          class="text-center py-6 text-slate-400 text-sm"
        >
          রিভিউ লোড হচ্ছে...
        </div>

        <!-- Empty State -->

        <div
          v-else-if="activeBookReviews.length === 0"
          class="text-center py-8 text-slate-400 text-sm"
        >
          এই বইটিতে এখনো কোনো রিভিউ দেওয়া হয়নি।
        </div>

        <!-- Reviews List -->

        <div v-else class="space-y-3">
          <div
            v-for="rev in activeBookReviews"
            :key="rev.id"
            class="p-3.5 rounded-xl bg-slate-50 border border-slate-200/80"
          >
            <div class="flex justify-between items-center">
              <span class="font-bold text-xs text-slate-800">
                {{ rev.user?.name }}
              </span>

              <span class="text-amber-500 text-xs font-bold">
                {{ "★".repeat(rev.rating) }}{{ "☆".repeat(5 - rev.rating) }}
              </span>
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

    <!-- REVIEW MODAL (OUTSIDE ALL TABS) -->

    <div
      v-if="isReviewModalOpen"
      class="fixed inset-0 bg-slate-900/65 z-[60] flex items-center justify-center p-4"
      @click.self="isReviewModalOpen = false"
    >
      <div
        class="bg-white rounded-2xl max-w-md w-full p-5 sm:p-6 shadow-2xl space-y-4 max-h-[90vh] overflow-y-auto"
      >
        <!-- Modal Header -->

        <div
          class="flex justify-between items-center border-b border-slate-100 pb-3"
        >
          <div>
            <h3 class="text-lg font-bold text-slate-800">
              বইটি সম্পর্কে আপনার মতামত
            </h3>

            <p class="text-xs text-emerald-700 font-semibold mt-1">
              {{ selectedBookForReview?.title }}
            </p>
          </div>

          <button
            @click="isReviewModalOpen = false"
            class="text-slate-400 hover:text-slate-600 text-2xl"
          >
            &times;
          </button>
        </div>

        <form @submit.prevent="handleSubmitReview" class="space-y-4">
          <div>
            <label class="block text-sm font-semibold text-slate-700 mb-2">
              রেটিং নির্বাচন করুন *
            </label>

            <div class="flex flex-wrap items-center gap-2">
              <button
                v-for="star in 5"
                :key="star"
                type="button"
                @click="reviewForm.rating = star"
                class="text-3xl transition transform hover:scale-110"
                :class="
                  star <= reviewForm.rating
                    ? 'text-amber-400'
                    : 'text-slate-300'
                "
              >
                ★
              </button>

              <span class="text-xs font-semibold text-slate-500">
                ({{ reviewForm.rating }} / ৫ স্টার)
              </span>
            </div>
          </div>

          <div>
            <label class="block text-sm font-semibold text-slate-700">
              সংক্ষিপ্ত রিভিউ (ঐচ্ছিক)
            </label>

            <textarea
              v-model="reviewForm.comment"
              rows="4"
              placeholder="বইটি পড়ে কেমন লাগল? অন্য পাঠকদের জন্য লিখুন..."
              class="mt-2 w-full border border-slate-300 rounded-lg p-3 text-sm outline-none focus:ring-2 focus:ring-emerald-500 resize-none"
            ></textarea>
          </div>

          <div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
            <button
              type="button"
              @click="isReviewModalOpen = false"
              class="px-4 py-2 text-sm bg-slate-100 hover:bg-slate-200 text-slate-700 rounded-lg font-medium transition"
            >
              বাতিল
            </button>

            <button
              type="submit"
              :disabled="submittingReview"
              class="px-5 py-2 text-sm bg-emerald-600 text-white font-semibold rounded-lg hover:bg-emerald-700 transition disabled:opacity-50"
            >
              {{ submittingReview ? "সেভ হচ্ছে..." : "রিভিউ জমা দিন" }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>
