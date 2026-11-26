<script setup>
import { ref, computed, onMounted, reactive } from "vue";
import QrcodeVue from "qrcode.vue";
import apiClient from "../api/axios";
import { useAuthStore } from "../stores/auth";
import { useSettingStore } from "../stores/setting";
import { useToastStore } from "../stores/toast";

const authStore = useAuthStore();
const settingStore = useSettingStore();
const toast = useToastStore();

const records = ref([]);
const reservations = ref([]);
const loading = ref(false);

const wishlists = ref([]);

// ================= PROFILE & PASSWORD SETTINGS START =================

const isProfileModalOpen = ref(false);
const profileTab = ref("info");
const updatingProfile = ref(false);

const profileForm = reactive({
  name: "",
  phone: "",
  address: "",
});

const passwordForm = reactive({
  current_password: "",
  new_password: "",
  new_password_confirmation: "",
});

// ================= PROFILE & PASSWORD SETTINGS END =================

// ================= REVIEW FUNCTIONALITY START =================

const isReviewModalOpen = ref(false);
const submittingReview = ref(false);
const selectedBookForReview = ref(null);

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

// ================= PROFILE SETTINGS FUNCTIONS START =================

const openProfileSettings = () => {
  profileForm.name = authStore.user?.name || "";
  profileForm.phone = authStore.user?.phone || "";
  profileForm.address = authStore.user?.address || "";

  passwordForm.current_password = "";
  passwordForm.new_password = "";
  passwordForm.new_password_confirmation = "";

  profileTab.value = "info";
  isProfileModalOpen.value = true;
};

const handleUpdateProfile = async () => {
  updatingProfile.value = true;

  try {
    const res = await apiClient.put("/profile", profileForm);

    if (authStore.setUser) {
      authStore.setUser(res.data.user);
    } else {
      authStore.user = res.data.user;
    }

    toast.success(res.data.message);
    isProfileModalOpen.value = false;
  } catch (err) {
    toast.error(err.response?.data?.message || "প্রোফাইল আপডেট ব্যর্থ হয়েছে!");
  } finally {
    updatingProfile.value = false;
  }
};

const handleChangePassword = async () => {
  if (passwordForm.new_password !== passwordForm.new_password_confirmation) {
    toast.error("নতুন পাসওয়ার্ড এবং কনফার্ম পাসওয়ার্ড মিলছে না!");
    return;
  }

  updatingProfile.value = true;

  try {
    const res = await apiClient.put("/change-password", passwordForm);

    toast.success(res.data.message);
    isProfileModalOpen.value = false;
  } catch (err) {
    toast.error(err.response?.data?.message || "পাসওয়ার্ড পরিবর্তন করা যায়নি!");
  } finally {
    updatingProfile.value = false;
  }
};

// ================= PROFILE SETTINGS FUNCTIONS END =================

const completedBooksCount = computed(() => {
  return records.value.filter((r) => r.status === "returned").length;
});

const readerRank = computed(() => {
  const count = completedBooksCount.value;

  if (count >= 10) {
    return {
      title: "গ্রন্থপ্রেমী (Master Reader)",
      badgeClass: "bg-amber-400 text-slate-950",
    };
  }

  if (count >= 3) {
    return {
      title: "নিয়মিত পাঠক (Regular)",
      badgeClass: "bg-emerald-300 text-emerald-950",
    };
  }

  return {
    title: "নবীন পাঠক (Beginner)",
    badgeClass: "bg-white/20 text-white",
  };
});

const memberCode = computed(() => {
  if (authStore.user?.member_code) return authStore.user.member_code;
  const id = String(authStore.user?.id || 1).padStart(4, "0");
  return `LIB-${new Date().getFullYear()}-${id}`;
});

// QR কোডে এনকোড করা তথ্য
const qrPayload = computed(() => {
  return JSON.stringify({
    id: memberCode.value,
    name: authStore.user?.name,
    phone: authStore.user?.phone,
  });
});

const fetchData = async () => {
  loading.value = true;
  try {
    const [borrowRes, reserveRes, wishRes] = await Promise.all([
      apiClient.get("/my-borrows"),
      apiClient.get("/my-reservations"),
      apiClient.get("/my-wishlist"),
    ]);
    records.value = borrowRes.data.data;
    reservations.value = reserveRes.data.data;
    wishlists.value = wishRes.data.data;
  } catch (err) {
    console.error("তথ্য লোড এরর:", err);
  } finally {
    loading.value = false;
  }
};

const handleRemoveWishlist = async (bookId) => {
  try {
    const res = await apiClient.post("/wishlist/toggle", { book_id: bookId });
    toast.success(res.data.message);
    await fetchData();
  } catch (err) {
    toast.error("সরানো যায়নি!");
  }
};

const handleCancelReservation = async (id) => {
  if (!confirm("আপনি কি এই বইয়ের রিজার্ভেশন বাতিল করতে চান?")) return;
  try {
    const res = await apiClient.post(`/reservations/cancel/${id}`);
    toast.success(res.data.message);
    await fetchData();
  } catch (err) {
    toast.error("বাতিল করা যায়নি!");
  }
};

const handleClaimReservedBook = async (bookId) => {
  try {
    const res = await apiClient.post("/borrow-request", { book_id: bookId });
    toast.success(res.data.message);
    await fetchData();
  } catch (error) {
    toast.error(error.response?.data?.message || "আবেদন সম্পন্ন করা যায়নি!");
  }
};

const printIdCard = () => {
  window.print();
};

onMounted(() => {
  fetchData();
});
</script>

<template>
  <div class="max-w-5xl mx-auto px-4 py-8 space-y-8">
    <!-- ১. ডিজিটাল মেম্বারশিপ আইডি কার্ড সেকশন -->
    <div
      class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs flex flex-col md:flex-row items-center justify-between gap-6"
    >
      <!-- আইডি কার্ড ডিজাইন -->
      <div
        id="member-id-card"
        class="w-full max-w-md bg-gradient-to-br from-emerald-800 via-emerald-700 to-slate-900 text-white rounded-2xl p-5 shadow-lg relative overflow-hidden"
      >
        <div
          class="flex justify-between items-start border-b border-white/15 pb-3 mb-4"
        >
          <div>
            <div
              class="text-[10px] uppercase tracking-widest text-emerald-200 font-semibold"
            >
              সদস্য পরিচয়পত্র
            </div>
            <h2 class="text-base font-bold leading-tight">
              {{
                settingStore.settings.library_name || "কমিউনিটি ডিজিটাল পাঠাগার"
              }}
            </h2>
          </div>
          <span
            class="text-xs font-mono bg-white/15 px-2.5 py-1 rounded-md font-bold"
          >
            {{ memberCode }}
          </span>
        </div>

        <div class="flex items-center justify-between gap-4">
          <div class="space-y-1.5 text-xs">
            <div>
              <span class="text-emerald-200 block text-[10px]">পাঠকের নাম</span>
              <span class="font-bold text-sm">{{ authStore.user?.name }}</span>
            </div>
            <div>
              <span class="text-emerald-200 block text-[10px]"
                >মোবাইল নম্বর</span
              >
              <span class="font-mono">{{ authStore.user?.phone }}</span>
            </div>
            <div v-if="authStore.user?.address">
              <span class="text-emerald-200 block text-[10px]">ঠিকানা</span>
              <span class="text-slate-200">{{ authStore.user?.address }}</span>
            </div>
          </div>

          <!-- স্ক্যানযোগ্য QR Code -->
          <div class="bg-white p-2 rounded-xl shrink-0 shadow-inner">
            <QrcodeVue :value="qrPayload" :size="82" level="M" />
          </div>
        </div>
        <div
          class="mt-3 pt-2.5 border-t border-white/15 flex items-center justify-between text-xs"
        >
          <span
            :class="readerRank.badgeClass"
            class="px-2.5 py-0.5 rounded-full font-bold text-[11px]"
          >
            ★ {{ readerRank.title }}
          </span>
          <span class="text-emerald-200 font-medium">
            পঠিত বই:
            <strong class="text-white">{{ completedBooksCount }} টি</strong>
          </span>
        </div>
      </div>

      <!-- কার্ড নির্দেশনা ও প্রিন্ট বাটন -->
      <div class="flex-1 space-y-3 text-center md:text-left">
        <h3 class="text-lg font-bold text-slate-800">
          আপনার ডিজিটাল লাইব্রেরি কার্ড
        </h3>
        <p class="text-sm text-slate-500 leading-relaxed">
          পাঠাগার থেকে বই সংগ্রহ বা ফেরত দেওয়ার সময় আপনার এই ডিজিটাল আইডি
          কার্ডের QR কোড অথবা মেম্বার আইডি (<strong>{{ memberCode }}</strong
          >) প্রদর্শন করুন।
        </p>
        <div
          class="flex flex-wrap justify-center md:justify-start gap-2.5 pt-1"
        >
          <button
            @click="printIdCard"
            class="inline-flex items-center space-x-2 bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold px-4 py-2.5 rounded-lg transition"
          >
            <span>আইডি কার্ড প্রিন্ট / PDF সেভ</span>
          </button>

          <button
            @click="openProfileSettings"
            class="inline-flex items-center space-x-2 bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-200 text-xs font-semibold px-4 py-2.5 rounded-lg transition"
          >
            <span>প্রোফাইল ও পাসওয়ার্ড সেটিংস</span>
          </button>
        </div>
      </div>
    </div>

    <!-- ২. আমার ওয়েটিং লিস্ট (Book Reservations) -->
    <div
      v-if="reservations.length > 0"
      class="bg-white rounded-xl shadow-2xs border border-slate-200 overflow-hidden"
    >
      <div class="px-6 py-4 border-b border-slate-100 bg-amber-50/50">
        <h2 class="text-base font-bold text-slate-800">
          আমার রিজার্ভকৃত বইসমূহ (Waitlist)
        </h2>
      </div>
      <table class="w-full text-left text-sm text-slate-600">
        <thead class="bg-slate-50 text-slate-700 text-xs uppercase">
          <tr>
            <th class="py-3 px-4">বইয়ের নাম</th>
            <th class="py-3 px-4">লেখক</th>
            <th class="py-3 px-4">স্ট্যাটাস</th>
            <th class="py-3 px-4 text-right">অ্যাকশন</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-slate-100">
          <tr v-for="res in reservations" :key="res.id">
            <td class="py-3 px-4 font-semibold text-slate-800">
              {{ res.book?.title }}
            </td>
            <td class="py-3 px-4">{{ res.book?.author }}</td>
            <td class="py-3 px-4">
              <span
                v-if="res.status === 'notified'"
                class="px-2.5 py-0.5 rounded-full text-xs bg-emerald-100 text-emerald-800 font-bold animate-pulse"
              >
                বইটি ফেরত এসেছে! সংগ্রহ করুন
              </span>
              <span
                v-else-if="res.status === 'waiting'"
                class="px-2.5 py-0.5 rounded-full text-xs bg-amber-100 text-amber-800 font-medium"
              >
                সিরিয়ালে অপেক্ষমান
              </span>
              <span
                v-else
                class="px-2.5 py-0.5 rounded-full text-xs bg-slate-100 text-slate-500"
              >
                {{ res.status }}
              </span>
            </td>
            <td class="py-3 px-4 text-right space-x-3">
              <button
                v-if="res.status === 'notified'"
                @click="handleClaimReservedBook(res.book_id)"
                class="bg-emerald-600 hover:bg-emerald-700 text-white px-2.5 py-1 rounded text-xs font-semibold"
              >
                পড়ার আবেদন করুন
              </button>
              <button
                v-if="res.status === 'waiting' || res.status === 'notified'"
                @click="handleCancelReservation(res.id)"
                class="text-xs text-red-500 hover:underline font-semibold"
              >
                বাতিল করুন
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- আমার পছন্দের তালিকা (Reading Wishlist) -->
    <div
      v-if="wishlists.length > 0"
      class="bg-white rounded-xl shadow-2xs border border-slate-200 overflow-hidden"
    >
      <div
        class="px-6 py-4 border-b border-slate-100 bg-rose-50/40 flex justify-between items-center"
      >
        <h2 class="text-base font-bold text-slate-800">
          আমার পছন্দের তালিকা (Wishlist — {{ wishlists.length }} টি)
        </h2>
      </div>
      <div class="overflow-x-auto">
        <table class="w-full text-left text-sm text-slate-600">
          <thead class="bg-slate-50 text-slate-700 text-xs uppercase">
            <tr>
              <th class="py-3 px-4">বইয়ের নাম</th>
              <th class="py-3 px-4">লেখক ও ক্যাটাগরি</th>
              <th class="py-3 px-4">অবস্থা</th>
              <th class="py-3 px-4 text-right">অ্যাকশন</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr v-for="wish in wishlists" :key="wish.id">
              <td class="py-3 px-4 font-semibold text-slate-800">
                {{ wish.book?.title }}
              </td>
              <td class="py-3 px-4 text-xs">
                {{ wish.book?.author }} &bull; {{ wish.book?.category?.name }}
              </td>
              <td class="py-3 px-4">
                <span
                  v-if="wish.book?.available_copies > 0"
                  class="text-xs text-emerald-600 font-bold"
                >
                  মজুদ আছে ({{ wish.book?.available_copies }} কপি)
                </span>
                <span v-else class="text-xs text-red-500 font-semibold"
                  >স্টক শেষ</span
                >
              </td>
              <td class="py-3 px-4 text-right space-x-3">
                <button
                  v-if="wish.book?.available_copies > 0"
                  @click="handleClaimReservedBook(wish.book_id)"
                  class="bg-emerald-600 hover:bg-emerald-700 text-white px-2.5 py-1 rounded text-xs font-semibold"
                >
                  পড়ার আবেদন করুন
                </button>
                <button
                  @click="handleRemoveWishlist(wish.book_id)"
                  class="text-xs text-red-500 hover:underline font-semibold"
                >
                  সরিয়ে ফেলুন
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- ৩. আমার বই সংগ্রহের হিস্ট্রি -->
    <div
      class="bg-white rounded-xl shadow-2xs border border-slate-200 overflow-hidden"
    >
      <div class="px-6 py-4 border-b border-slate-100">
        <h2 class="text-base font-bold text-slate-800">
          আমার বই সংগ্রহের হিস্ট্রি
        </h2>
      </div>

      <div v-if="loading" class="text-center py-8 text-slate-500">
        লোড হচ্ছে...
      </div>
      <div
        v-else-if="records.length === 0"
        class="text-center py-8 text-slate-400 p-6"
      >
        আপনি এখনও কোনো বইয়ের জন্য আবেদন করেননি।
      </div>
      <div v-else class="overflow-x-auto">
        <table class="w-full text-left text-sm text-slate-600">
          <thead class="bg-slate-50 text-slate-700 text-xs uppercase">
            <tr>
              <th class="py-3 px-4">বইয়ের নাম</th>
              <th class="py-3 px-4">ইস্যুর তারিখ</th>
              <th class="py-3 px-4">ফেরতের শেষ তারিখ</th>
              <th class="py-3 px-4">বকেয়া জরিমানা</th>
              <th class="py-3 px-4">স্ট্যাটাস</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr v-for="item in records" :key="item.id">
              <td class="py-3 px-4">
                <div class="font-semibold text-slate-800">
                  {{ item.book?.title }}
                </div>
                <div class="text-xs text-slate-400">
                  {{ item.book?.author }}
                </div>
              </td>
              <td class="py-3 px-4">{{ item.issue_date || "---" }}</td>
              <td class="py-3 px-4 font-medium text-amber-700">
                {{ item.due_date || "---" }}
              </td>
              <td
                class="py-3 px-4 font-bold"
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
              <td class="py-3 px-4">
                <span
                  v-if="item.status === 'pending'"
                  class="px-2 py-0.5 rounded text-xs bg-amber-100 text-amber-800 font-medium"
                  >আবেদন পেন্ডিং</span
                >
                <span
                  v-else-if="item.status === 'issued'"
                  class="px-2 py-0.5 rounded text-xs bg-blue-100 text-blue-800 font-medium"
                  >পড়ছেন (হাতে আছে)</span
                >
                <div
                  v-else-if="item.status === 'returned'"
                  class="flex items-center space-x-2"
                >
                  <span
                    class="px-2 py-0.5 rounded text-xs bg-emerald-100 text-emerald-800 font-medium"
                    >ফেরত দেওয়া হয়েছে</span
                  >
                  <button
                    @click="openReviewModal(item.book)"
                    class="text-xs bg-amber-50 hover:bg-amber-100 text-amber-700 border border-amber-200 px-2 py-0.5 rounded font-semibold transition"
                  >
                    ★ রিভিউ দিন
                  </button>
                </div>
                <span
                  v-else
                  class="px-2 py-0.5 rounded text-xs bg-red-100 text-red-800 font-medium"
                  >বাতিল</span
                >
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
    <!-- Book Rating & Review Modal -->
    <div
      v-if="isReviewModalOpen"
      style="
        position: fixed;
        inset: 0;
        background: rgba(15, 23, 42, 0.65);
        z-index: 60;
      "
      class="flex items-center justify-center p-4"
    >
      <div
        class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl space-y-4"
      >
        <div class="flex justify-between items-center border-b pb-3">
          <div>
            <h3 class="text-lg font-bold text-slate-800">
              বইটি সম্পর্কে আপনার মতামত
            </h3>
            <p class="text-xs text-emerald-700 font-semibold">
              {{ selectedBookForReview?.title }}
            </p>
          </div>
          <button
            @click="isReviewModalOpen = false"
            class="text-slate-400 hover:text-slate-600 text-2xl leading-none"
          >
            &times;
          </button>
        </div>

        <form @submit.prevent="handleSubmitReview" class="space-y-4">
          <div>
            <label class="block text-sm font-medium text-slate-700 mb-2"
              >রেটিং নির্বাচন করুন *</label
            >
            <div class="flex items-center space-x-2">
              <button
                v-for="star in 5"
                :key="star"
                type="button"
                @click="reviewForm.rating = star"
                class="text-3xl transition transform hover:scale-110 focus:outline-none"
                :class="
                  star <= reviewForm.rating
                    ? 'text-amber-400'
                    : 'text-slate-300'
                "
              >
                ★
              </button>
              <span class="text-xs font-semibold text-slate-500 ml-2"
                >({{ reviewForm.rating }} / ৫ স্টার)</span
              >
            </div>
          </div>

          <div>
            <label class="block text-sm font-medium text-slate-700"
              >সংক্ষিপ্ত রিভিউ (ঐচ্ছিক)</label
            >
            <textarea
              v-model="reviewForm.comment"
              rows="3"
              placeholder="বইটি পড়ে কেমন লাগল? অন্য পাঠকদের জন্য লিখুন..."
              class="mt-1 w-full border border-slate-300 rounded-lg p-2.5 text-sm outline-none focus:ring-2 focus:ring-emerald-500"
            ></textarea>
          </div>

          <div class="flex justify-end space-x-2 pt-3 border-t">
            <button
              type="button"
              @click="isReviewModalOpen = false"
              class="px-4 py-2 text-sm bg-slate-100 rounded-lg"
            >
              বাতিল
            </button>
            <button
              type="submit"
              :disabled="submittingReview"
              class="px-5 py-2 text-sm bg-emerald-600 text-white font-semibold rounded-lg hover:bg-emerald-700"
            >
              {{ submittingReview ? "সেভ হচ্ছে..." : "রিভিউ জমা দিন" }}
            </button>
          </div>
        </form>
      </div>
    </div>
    <!-- Profile & Password Settings Modal -->
    <div
      v-if="isProfileModalOpen"
      style="
        position: fixed;
        inset: 0;
        background: rgba(15, 23, 42, 0.65);
        z-index: 60;
      "
      class="flex items-center justify-center p-4"
    >
      <div
        class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl space-y-5"
      >
        <div
          class="flex justify-between items-center border-b border-slate-100 pb-3"
        >
          <div>
            <h3 class="text-lg font-bold text-slate-800">
              অ্যাকাউন্ট ও প্রোফাইল সেটিংস
            </h3>
            <p class="text-xs text-slate-500 font-mono">{{ memberCode }}</p>
          </div>
          <button
            @click="isProfileModalOpen = false"
            class="text-slate-400 hover:text-slate-600 text-2xl leading-none"
          >
            &times;
          </button>
        </div>

        <!-- Tab Switcher -->
        <div class="grid grid-cols-2 gap-2 bg-slate-100 p-1 rounded-xl">
          <button
            type="button"
            @click="profileTab = 'info'"
            :class="
              profileTab === 'info'
                ? 'bg-white text-slate-900 shadow-2xs'
                : 'text-slate-600 hover:text-slate-800'
            "
            class="py-2 rounded-lg text-xs font-bold transition"
          >
            ব্যক্তিগত তথ্য
          </button>
          <button
            type="button"
            @click="profileTab = 'password'"
            :class="
              profileTab === 'password'
                ? 'bg-white text-slate-900 shadow-2xs'
                : 'text-slate-600 hover:text-slate-800'
            "
            class="py-2 rounded-lg text-xs font-bold transition"
          >
            পাসওয়ার্ড পরিবর্তন
          </button>
        </div>

        <!-- ট্যাব ১: নাম, ফোন ও ঠিকানা আপডেট -->
        <form
          v-if="profileTab === 'info'"
          @submit.prevent="handleUpdateProfile"
          class="space-y-3.5"
        >
          <div>
            <label class="block text-sm font-medium text-slate-700"
              >পূর্ণ নাম *</label
            >
            <input
              v-model="profileForm.name"
              type="text"
              required
              class="mt-1 w-full border border-slate-300 rounded-lg p-2.5 text-sm outline-none focus:ring-2 focus:ring-emerald-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-slate-700"
              >মোবাইল নম্বর *</label
            >
            <input
              v-model="profileForm.phone"
              type="text"
              required
              class="mt-1 w-full border border-slate-300 rounded-lg p-2.5 text-sm outline-none focus:ring-2 focus:ring-emerald-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-slate-700"
              >বর্তমান ঠিকানা</label
            >
            <input
              v-model="profileForm.address"
              type="text"
              placeholder="যেমন: গ্রাম/মহল্লা, থানা"
              class="mt-1 w-full border border-slate-300 rounded-lg p-2.5 text-sm outline-none focus:ring-2 focus:ring-emerald-500"
            />
          </div>

          <div
            class="flex justify-end space-x-2 pt-3 border-t border-slate-100"
          >
            <button
              type="button"
              @click="isProfileModalOpen = false"
              class="px-4 py-2 text-sm bg-slate-100 text-slate-600 rounded-lg font-medium"
            >
              বাতিল
            </button>
            <button
              type="submit"
              :disabled="updatingProfile"
              class="px-5 py-2 text-sm bg-emerald-600 hover:bg-emerald-700 text-white font-semibold rounded-lg transition"
            >
              {{ updatingProfile ? "সেভ হচ্ছে..." : "তথ্য আপডেট করুন" }}
            </button>
          </div>
        </form>

        <!-- ট্যাব ২: পাসওয়ার্ড পরিবর্তন -->
        <form v-else @submit.prevent="handleChangePassword" class="space-y-3.5">
          <div>
            <label class="block text-sm font-medium text-slate-700"
              >বর্তমান পাসওয়ার্ড *</label
            >
            <input
              v-model="passwordForm.current_password"
              type="password"
              required
              class="mt-1 w-full border border-slate-300 rounded-lg p-2.5 text-sm outline-none focus:ring-2 focus:ring-emerald-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-slate-700"
              >নতুন পাসওয়ার্ড (কমপক্ষে ৬ অক্ষর) *</label
            >
            <input
              v-model="passwordForm.new_password"
              type="password"
              required
              minlength="6"
              class="mt-1 w-full border border-slate-300 rounded-lg p-2.5 text-sm outline-none focus:ring-2 focus:ring-emerald-500"
            />
          </div>

          <div>
            <label class="block text-sm font-medium text-slate-700"
              >নতুন পাসওয়ার্ড পুনরায় লিখুন *</label
            >
            <input
              v-model="passwordForm.new_password_confirmation"
              type="password"
              required
              minlength="6"
              class="mt-1 w-full border border-slate-300 rounded-lg p-2.5 text-sm outline-none focus:ring-2 focus:ring-emerald-500"
            />
          </div>

          <div
            class="flex justify-end space-x-2 pt-3 border-t border-slate-100"
          >
            <button
              type="button"
              @click="isProfileModalOpen = false"
              class="px-4 py-2 text-sm bg-slate-100 text-slate-600 rounded-lg font-medium"
            >
              বাতিল
            </button>
            <button
              type="submit"
              :disabled="updatingProfile"
              class="px-5 py-2 text-sm bg-slate-900 hover:bg-slate-800 text-white font-semibold rounded-lg transition"
            >
              {{ updatingProfile ? "পরিবর্তন হচ্ছে..." : "পাসওয়ার্ড সেভ করুন" }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>
