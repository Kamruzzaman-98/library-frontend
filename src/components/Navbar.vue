<script setup>
import { ref, onMounted, onUnmounted, watch } from "vue";
import { useRouter } from "vue-router";
import {
  ChevronDown,
  CreditCard,
  BookOpen,
  UserCog,
  KeyRound,
  LogOut,
} from "lucide-vue-next";
import { useAuthStore } from "../stores/auth";
import { useSettingStore } from "../stores/setting";
import apiClient from "../api/axios";

const router = useRouter();
const authStore = useAuthStore();
const settingStore = useSettingStore();
const storageUrl =
  import.meta.env.VITE_STORAGE_BASE_URL || "http://127.0.0.1:8000";

const isMobileMenuOpen = ref(false);
const isProfileDropdownOpen = ref(false);
const dropdownRef = ref(null);
const notifiedBooks = ref([]);

const fetchUserNotifications = async () => {
  if (!authStore.isAuthenticated || authStore.isAdmin) {
    notifiedBooks.value = [];
    return;
  }
  try {
    const res = await apiClient.get("/my-reservations");
    notifiedBooks.value = res.data.data.filter(
      (item) => item.status === "notified",
    );
  } catch (err) {
    console.error(err);
  }
};

// ড্রপডাউনের বাইরে ক্লিক করলে বন্ধ হওয়া
const handleClickOutside = (event) => {
  if (dropdownRef.value && !dropdownRef.value.contains(event.target)) {
    isProfileDropdownOpen.value = false;
  }
};

onMounted(() => {
  fetchUserNotifications();
  document.addEventListener("click", handleClickOutside);
});

onUnmounted(() => {
  document.removeEventListener("click", handleClickOutside);
});

watch(
  () => authStore.isAuthenticated,
  (loggedIn) => {
    if (loggedIn) fetchUserNotifications();
    else notifiedBooks.value = [];
  },
);

const closeAll = () => {
  isMobileMenuOpen.value = false;
  isProfileDropdownOpen.value = false;
};

const handleLogout = async () => {
  closeAll();
  await authStore.logout();
  router.push("/login");
};
</script>

<template>
  <!-- রিজার্ভ বই ফেরত এলে টপ অ্যালার্ট ব্যানার -->
  <div
    v-if="notifiedBooks.length > 0"
    class="bg-emerald-600 text-white text-xs sm:text-sm py-2 px-4 text-center font-medium shadow-2xs"
  >
    <span
      >সুখবর! আপনার রিজার্ভ করা
      <strong>"{{ notifiedBooks[0].book?.title }}"</strong> বইটি পাঠাগারে ফেরত
      এসেছে।
    </span>
    <RouterLink
      to="/my-borrows"
      class="underline font-bold ml-1 hover:text-emerald-100"
    >
      এখনই সংগ্রহ করুন &rarr;
    </RouterLink>
  </div>

  <nav class="bg-white border-b border-slate-200 sticky top-0 z-40 shadow-2xs">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between h-16 items-center">
        <!-- Logo -->
        <RouterLink
          to="/"
          @click="closeAll"
          class="flex items-center space-x-2"
        >
          <span
            class="text-lg sm:text-xl font-bold text-emerald-700 truncate max-w-[220px] sm:max-w-none"
          >
            {{ settingStore.settings.library_name || "পাঠাগার" }}
          </span>
        </RouterLink>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center space-x-6">
          <RouterLink
            to="/"
            class="text-slate-600 hover:text-emerald-600 text-sm font-medium transition"
            >হোম</RouterLink
          >
          <RouterLink
            to="/books"
            class="text-slate-600 hover:text-emerald-600 text-sm font-medium transition"
            >বইয়ের তালিকা</RouterLink
          >

          <RouterLink
            v-if="authStore.isAuthenticated && !authStore.isAdmin"
            to="/my-borrows"
            class="text-slate-600 hover:text-emerald-600 text-sm font-medium flex items-center space-x-1.5 transition"
          >
            <span>আমার বইসমূহ</span>
            <span
              v-if="notifiedBooks.length > 0"
              class="bg-emerald-600 text-white text-[11px] font-bold px-1.5 py-0.5 rounded-full leading-none"
            >
              {{ notifiedBooks.length }}
            </span>
          </RouterLink>

          <RouterLink
            v-if="authStore.isAdmin"
            to="/admin/dashboard"
            class="bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold px-3.5 py-2 rounded-lg transition"
          >
            অ্যাডমিন প্যানেল &rarr;
          </RouterLink>

          <!-- স্ট্যান্ডার্ড User Avatar Dropdown -->
          <div
            v-if="authStore.isAuthenticated"
            ref="dropdownRef"
            class="relative"
          >
            <button
              @click="isProfileDropdownOpen = !isProfileDropdownOpen"
              class="flex items-center space-x-2.5 bg-slate-50 hover:bg-slate-100 border border-slate-200 rounded-full pl-1.5 pr-3 py-1 transition focus:outline-none"
            >
              <img
                v-if="authStore.user?.avatar"
                :src="storageUrl + authStore.user.avatar"
                class="w-8 h-8 rounded-full object-cover border border-emerald-500"
              />
              <div
                v-else
                class="w-8 h-8 rounded-full bg-emerald-600 text-white flex items-center justify-center font-bold text-xs"
              >
                {{ authStore.user?.name?.charAt(0) }}
              </div>
              <span
                class="text-xs font-bold text-slate-700 max-w-[110px] truncate"
                >{{ authStore.user?.name }}</span
              >
              <ChevronDown class="w-3.5 h-3.5 text-slate-500" />
            </button>

            <!-- Dropdown Menu -->
            <div
              v-if="isProfileDropdownOpen"
              class="absolute right-0 mt-2 w-60 bg-white rounded-2xl shadow-xl border border-slate-200 py-2 z-50 text-sm"
            >
              <div class="px-4 py-2.5 border-b border-slate-100">
                <p class="font-bold text-slate-800 truncate">
                  {{ authStore.user?.name }}
                </p>
                <p class="text-xs font-mono text-emerald-700">
                  {{ authStore.user?.member_code || authStore.user?.phone }}
                </p>
              </div>

              <div class="py-1">
                <RouterLink
                  to="/profile?tab=id-card"
                  @click="closeAll"
                  class="flex items-center space-x-2.5 px-4 py-2 text-slate-700 hover:bg-emerald-50 hover:text-emerald-700 transition"
                >
                  <CreditCard class="w-4 h-4" />
                  <span>আমার ডিজিটাল আইডি কার্ড</span>
                </RouterLink>

                <RouterLink
                  v-if="!authStore.isAdmin"
                  to="/my-borrows"
                  @click="closeAll"
                  class="flex items-center space-x-2.5 px-4 py-2 text-slate-700 hover:bg-emerald-50 hover:text-emerald-700 transition"
                >
                  <BookOpen class="w-4 h-4" />
                  <span>আমার বই ও উইশলিস্ট</span>
                </RouterLink>

                <RouterLink
                  to="/profile?tab=profile"
                  @click="closeAll"
                  class="flex items-center space-x-2.5 px-4 py-2 text-slate-700 hover:bg-emerald-50 hover:text-emerald-700 transition"
                >
                  <UserCog class="w-4 h-4" />
                  <span>প্রোফাইল ও ছবি সেটিংস</span>
                </RouterLink>

                <RouterLink
                  to="/profile?tab=password"
                  @click="closeAll"
                  class="flex items-center space-x-2.5 px-4 py-2 text-slate-700 hover:bg-emerald-50 hover:text-emerald-700 transition"
                >
                  <KeyRound class="w-4 h-4" />
                  <span>পাসওয়ার্ড পরিবর্তন</span>
                </RouterLink>
              </div>

              <div class="border-t border-slate-100 pt-1">
                <button
                  @click="handleLogout"
                  class="w-full flex items-center space-x-2.5 px-4 py-2 text-red-600 hover:bg-red-50 font-semibold transition"
                >
                  <LogOut class="w-4 h-4" />
                  <span>লগআউট করুন</span>
                </button>
              </div>
            </div>
          </div>

          <template v-else>
            <RouterLink
              to="/login"
              class="text-sm text-slate-700 hover:text-emerald-600 font-medium"
              >লগইন</RouterLink
            >
            <RouterLink
              to="/register"
              class="text-sm bg-emerald-600 hover:bg-emerald-700 text-white px-3.5 py-1.5 rounded-lg font-medium transition"
            >
              নিবন্ধন
            </RouterLink>
          </template>
        </div>

        <!-- Mobile Hamburger Button -->
        <div class="flex items-center md:hidden">
          <button
            @click="isMobileMenuOpen = !isMobileMenuOpen"
            class="p-2 rounded-lg text-slate-600 hover:bg-slate-100 focus:outline-none"
          >
            <svg
              class="h-6 w-6"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                v-if="!isMobileMenuOpen"
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M4 6h16M4 12h16M4 18h16"
              />
              <path
                v-else
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M6 18L18 6M6 6l12 12"
              />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Drawer Menu -->
    <div
      v-show="isMobileMenuOpen"
      class="md:hidden border-t border-slate-200 bg-white px-4 pt-3 pb-6 space-y-2"
    >
      <RouterLink
        to="/"
        @click="closeAll"
        class="block text-slate-700 font-medium py-2"
        >হোম</RouterLink
      >
      <RouterLink
        to="/books"
        @click="closeAll"
        class="block text-slate-700 font-medium py-2"
        >বইয়ের তালিকা</RouterLink
      >

      <template v-if="authStore.isAuthenticated">
        <RouterLink
          v-if="!authStore.isAdmin"
          to="/my-borrows"
          @click="closeAll"
          class="block text-slate-700 font-medium py-2"
        >
          আমার বইসমূহ
        </RouterLink>
        <RouterLink
          to="/profile?tab=id-card"
          @click="closeAll"
          class="block text-slate-700 font-medium py-2"
        >
          ডিজিটাল আইডি কার্ড
        </RouterLink>
        <RouterLink
          to="/profile?tab=profile"
          @click="closeAll"
          class="block text-slate-700 font-medium py-2"
        >
          প্রোফাইল ও ছবি সেটিংস
        </RouterLink>
        <RouterLink
          to="/profile?tab=password"
          @click="closeAll"
          class="block text-slate-700 font-medium py-2"
        >
          পাসওয়ার্ড পরিবর্তন
        </RouterLink>
        <RouterLink
          v-if="authStore.isAdmin"
          to="/admin/dashboard"
          @click="closeAll"
          class="block text-center bg-slate-900 text-white font-semibold py-2 rounded-lg text-sm"
        >
          অ্যাডমিন প্যানেল &rarr;
        </RouterLink>
        <button
          @click="handleLogout"
          class="w-full text-center bg-red-50 text-red-600 font-semibold py-2 rounded-lg text-sm mt-2"
        >
          লগআউট করুন
        </button>
      </template>

      <template v-else>
        <RouterLink
          to="/login"
          @click="closeAll"
          class="block w-full text-center border border-slate-200 py-2 rounded-lg font-medium text-sm"
          >লগইন</RouterLink
        >
        <RouterLink
          to="/register"
          @click="closeAll"
          class="block w-full text-center bg-emerald-600 text-white py-2 rounded-lg font-medium text-sm"
          >নিবন্ধন</RouterLink
        >
      </template>
    </div>
  </nav>
</template>
