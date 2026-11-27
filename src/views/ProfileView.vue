<script setup>
import { ref, reactive, computed, onMounted, watch } from "vue";
import { useRoute, useRouter } from "vue-router";
import QrcodeVue from "qrcode.vue";
import {
  Camera,
  CreditCard,
  UserCog,
  KeyRound,
  Printer,
} from "lucide-vue-next";
import apiClient from "../api/axios";
import { useAuthStore } from "../stores/auth";
import { useSettingStore } from "../stores/setting";
import { useToastStore } from "../stores/toast";

const route = useRoute();
const router = useRouter();
const authStore = useAuthStore();
const settingStore = useSettingStore();
const toast = useToastStore();

const storageUrl =
  import.meta.env.VITE_STORAGE_BASE_URL || "http://127.0.0.1:8000";
const activeTab = ref("id-card"); // 'id-card', 'profile', 'password'
const updating = ref(false);
const completedBooksCount = ref(0);

const avatarFile = ref(null);
const avatarPreview = ref(null);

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

const syncTabFromQuery = () => {
  const tab = route.query.tab;
  if (tab === "profile" || tab === "password" || tab === "id-card") {
    activeTab.value = tab;
  } else {
    activeTab.value = "id-card";
  }
};

const loadUserData = async () => {
  profileForm.name = authStore.user?.name || "";
  profileForm.phone = authStore.user?.phone || "";
  profileForm.address = authStore.user?.address || "";
  avatarPreview.value = authStore.user?.avatar
    ? storageUrl + authStore.user.avatar
    : null;

  if (!authStore.isAdmin) {
    try {
      const res = await apiClient.get("/my-borrows");
      completedBooksCount.value = res.data.data.filter(
        (r) => r.status === "returned",
      ).length;
    } catch (err) {
      console.error(err);
    }
  }
};

onMounted(() => {
  syncTabFromQuery();
  loadUserData();
});

watch(() => route.query.tab, syncTabFromQuery);

const switchTab = (tab) => {
  activeTab.value = tab;
  router.replace({ query: { tab } });
};

const memberCode = computed(() => {
  if (authStore.user?.member_code) return authStore.user.member_code;
  const id = String(authStore.user?.id || 1).padStart(4, "0");
  return `LIB-${new Date().getFullYear()}-${id}`;
});

const qrPayload = computed(() => {
  return JSON.stringify({
    id: memberCode.value,
    name: authStore.user?.name,
    phone: authStore.user?.phone,
  });
});

const readerRank = computed(() => {
  if (authStore.isAdmin) {
    return {
      title: "লাইব্রেরি অ্যাডমিনিস্ট্রেটর",
      badgeClass: "bg-amber-400 text-slate-950",
    };
  }
  const count = completedBooksCount.value;
  if (count >= 10)
    return {
      title: "গ্রন্থপ্রেমী (Master Reader)",
      badgeClass: "bg-amber-400 text-slate-950",
    };
  if (count >= 3)
    return {
      title: "নিয়মিত পাঠক (Regular)",
      badgeClass: "bg-emerald-300 text-emerald-950",
    };
  return {
    title: "নবীন পাঠক (Beginner)",
    badgeClass: "bg-white/20 text-white",
  };
});

const handleAvatarChange = (e) => {
  const file = e.target.files[0];
  if (!file) return;
  avatarFile.value = file;
  avatarPreview.value = URL.createObjectURL(file);
};

const handleUpdateProfile = async () => {
  updating.value = true;
  try {
    const formData = new FormData();
    formData.append("name", profileForm.name);
    formData.append("phone", profileForm.phone);
    formData.append("address", profileForm.address || "");
    if (avatarFile.value) {
      formData.append("avatar", avatarFile.value);
    }

    const res = await apiClient.post("/profile", formData, {
      headers: { "Content-Type": "multipart/form-data" },
    });

    if (authStore.setUser) {
      authStore.setUser(res.data.user);
    } else {
      authStore.user = res.data.user;
      localStorage.setItem("user", JSON.stringify(res.data.user));
    }

    avatarFile.value = null;
    toast.success(res.data.message);
  } catch (err) {
    toast.error(err.response?.data?.message || "প্রোফাইল আপডেট ব্যর্থ হয়েছে!");
  } finally {
    updating.value = false;
  }
};

const handleChangePassword = async () => {
  if (passwordForm.new_password !== passwordForm.new_password_confirmation) {
    toast.error("নতুন পাসওয়ার্ড এবং কনফার্ম পাসওয়ার্ড মিলছে না!");
    return;
  }

  updating.value = true;
  try {
    const res = await apiClient.put("/change-password", passwordForm);
    toast.success(res.data.message);
    passwordForm.current_password = "";
    passwordForm.new_password = "";
    passwordForm.new_password_confirmation = "";
  } catch (err) {
    toast.error(err.response?.data?.message || "পাসওয়ার্ড পরিবর্তন করা যায়নি!");
  } finally {
    updating.value = false;
  }
};

const printIdCard = () => {
  window.print();
};
</script>

<template>
  <div
    :class="
      authStore.isAdmin
        ? 'w-full space-y-6'
        : 'max-w-5xl mx-auto px-4 py-8 space-y-6'
    "
  >
    <!-- প্রোফাইল হেডার কার্ড -->
    <div
      class="bg-white p-6 rounded-2xl border border-slate-200 shadow-2xs flex flex-col sm:flex-row items-center gap-5"
    >
      <div class="relative shrink-0">
        <img
          v-if="avatarPreview"
          :src="avatarPreview"
          class="w-20 h-20 rounded-full object-cover border-2 border-emerald-600 shadow-xs"
        />
        <div
          v-else
          class="w-20 h-20 rounded-full bg-emerald-100 text-emerald-800 flex items-center justify-center font-bold text-2xl border-2 border-emerald-200"
        >
          {{ authStore.user?.name?.charAt(0) }}
        </div>
        <button
          @click="switchTab('profile')"
          class="absolute bottom-0 right-0 bg-slate-900 text-white p-1.5 rounded-full hover:bg-emerald-600 transition shadow-sm"
          title="ছবি পরিবর্তন করুন"
        >
          <Camera class="w-3.5 h-3.5" />
        </button>
      </div>

      <div class="text-center sm:text-left flex-1">
        <div
          class="flex flex-wrap items-center justify-center sm:justify-start gap-2"
        >
          <h1 class="text-xl font-bold text-slate-800">
            {{ authStore.user?.name }}
          </h1>
          <span
            class="text-xs font-mono bg-slate-100 text-slate-700 px-2.5 py-0.5 rounded-full font-bold"
          >
            {{ memberCode }}
          </span>
        </div>
        <p class="text-sm text-slate-500 mt-0.5">
          {{ authStore.user?.phone }}
          <span v-if="authStore.user?.address"
            >&bull; {{ authStore.user?.address }}</span
          >
        </p>
      </div>
    </div>

    <!-- নেভিগেশন ট্যাবসমূহ -->
    <div class="flex flex-wrap gap-2 border-b border-slate-200 pb-3">
      <button
        @click="switchTab('id-card')"
        :class="
          activeTab === 'id-card'
            ? 'bg-emerald-600 text-white shadow-xs'
            : 'bg-white text-slate-700 border border-slate-200 hover:bg-slate-50'
        "
        class="inline-flex items-center space-x-2 px-4 py-2 rounded-xl text-sm font-semibold transition"
      >
        <CreditCard class="w-4 h-4" />
        <span>ডিজিটাল আইডি কার্ড</span>
      </button>

      <button
        @click="switchTab('profile')"
        :class="
          activeTab === 'profile'
            ? 'bg-emerald-600 text-white shadow-xs'
            : 'bg-white text-slate-700 border border-slate-200 hover:bg-slate-50'
        "
        class="inline-flex items-center space-x-2 px-4 py-2 rounded-xl text-sm font-semibold transition"
      >
        <UserCog class="w-4 h-4" />
        <span>প্রোফাইল ও ছবি সেটিংস</span>
      </button>

      <button
        @click="switchTab('password')"
        :class="
          activeTab === 'password'
            ? 'bg-emerald-600 text-white shadow-xs'
            : 'bg-white text-slate-700 border border-slate-200 hover:bg-slate-50'
        "
        class="inline-flex items-center space-x-2 px-4 py-2 rounded-xl text-sm font-semibold transition"
      >
        <KeyRound class="w-4 h-4" />
        <span>পাসওয়ার্ড পরিবর্তন</span>
      </button>
    </div>

    <!-- ==================== ট্যাব ১: ডিজিটাল আইডি কার্ড ==================== -->
    <div
      v-if="activeTab === 'id-card'"
      class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-2xs flex flex-col md:flex-row items-center justify-between gap-8"
    >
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
          <div class="flex items-center space-x-3">
            <img
              v-if="avatarPreview"
              :src="avatarPreview"
              class="w-14 h-14 rounded-xl object-cover border border-white/30 shrink-0"
            />
            <div class="space-y-1 text-xs">
              <div>
                <span class="text-emerald-200 block text-[10px]"
                  >সদস্যের নাম</span
                >
                <span class="font-bold text-sm">{{
                  authStore.user?.name
                }}</span>
              </div>
              <div>
                <span class="text-emerald-200 block text-[10px]">মোবাইল</span>
                <span class="font-mono">{{ authStore.user?.phone }}</span>
              </div>
              <div v-if="authStore.user?.address">
                <span class="text-emerald-200 block text-[10px]">ঠিকানা</span>
                <span class="text-slate-200">{{
                  authStore.user?.address
                }}</span>
              </div>
            </div>
          </div>

          <div class="bg-white p-2 rounded-xl shrink-0 shadow-inner">
            <QrcodeVue :value="qrPayload" :size="78" level="M" />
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
          <span v-if="!authStore.isAdmin" class="text-emerald-200 font-medium">
            পঠিত বই:
            <strong class="text-white">{{ completedBooksCount }} টি</strong>
          </span>
        </div>
      </div>

      <div class="flex-1 space-y-3 text-center md:text-left">
        <h3 class="text-lg font-bold text-slate-800">
          আপনার অফিসিয়াল ডিজিটাল কার্ড
        </h3>
        <p class="text-sm text-slate-500 leading-relaxed">
          পাঠাগার থেকে বই সংগ্রহ বা ফেরত দেওয়ার সময় এই QR কোড অথবা মেম্বার আইডি
          (<strong>{{ memberCode }}</strong
          >) ব্যবহার করুন।
        </p>
        <button
          @click="printIdCard"
          class="inline-flex items-center space-x-2 bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold px-4 py-2.5 rounded-lg transition"
        >
          <Printer class="w-4 h-4" />
          <span>আইডি কার্ড প্রিন্ট / PDF সেভ করুন</span>
        </button>
      </div>
    </div>

    <!-- ==================== ট্যাব ২: প্রোফাইল ও ছবি পরিবর্তন ==================== -->
    <div
      v-if="activeTab === 'profile'"
      :class="authStore.isAdmin ? 'w-full' : 'max-w-2xl'"
      class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-2xs"
    >
      <h2 class="text-lg font-bold text-slate-800 mb-4">
        ব্যক্তিগত তথ্য ও প্রোফাইল ছবি আপডেট
      </h2>

      <form @submit.prevent="handleUpdateProfile" class="space-y-4">
        <div class="flex items-center space-x-4 pb-2">
          <img
            v-if="avatarPreview"
            :src="avatarPreview"
            class="w-16 h-16 rounded-full object-cover border border-slate-300"
          />
          <div
            v-else
            class="w-16 h-16 rounded-full bg-slate-100 text-slate-500 flex items-center justify-center font-bold text-xl"
          >
            {{ profileForm.name?.charAt(0) }}
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1"
              >প্রোফাইল ছবি নির্বাচন করুন (JPG/PNG, সর্বোচ্চ 2MB)</label
            >
            <input
              type="file"
              accept="image/*"
              @change="handleAvatarChange"
              class="text-xs text-slate-500 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:font-semibold file:bg-emerald-50 file:text-emerald-700 hover:file:bg-emerald-100"
            />
          </div>
        </div>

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
            class="mt-1 w-full border border-slate-300 rounded-lg p-2.5 text-sm outline-none focus:ring-2 focus:ring-emerald-500"
          />
        </div>

        <div class="pt-2">
          <button
            type="submit"
            :disabled="updating"
            class="bg-emerald-600 hover:bg-emerald-700 text-white font-semibold px-6 py-2.5 rounded-lg text-sm transition"
          >
            {{ updating ? "সেভ হচ্ছে..." : "পরিবর্তন সেভ করুন" }}
          </button>
        </div>
      </form>
    </div>

    <!-- ==================== ট্যাব ৩: পাসওয়ার্ড পরিবর্তন ==================== -->
    <div
      v-if="activeTab === 'password'"
      :class="authStore.isAdmin ? 'w-full' : 'max-w-xl'"
      class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-2xs"
    >
      <h2 class="text-lg font-bold text-slate-800 mb-4">
        নিরাপত্তা ও পাসওয়ার্ড পরিবর্তন
      </h2>

      <form @submit.prevent="handleChangePassword" class="space-y-4">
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

        <div class="pt-2">
          <button
            type="submit"
            :disabled="updating"
            class="bg-slate-900 hover:bg-slate-800 text-white font-semibold px-6 py-2.5 rounded-lg text-sm transition"
          >
            {{ updating ? "আপডেট হচ্ছে..." : "পাসওয়ার্ড পরিবর্তন করুন" }}
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<style>
@media print {
  /* Hide everything on the page */
  body * {
    visibility: hidden !important;
  }

  /* Show only the ID card */
  #member-id-card,
  #member-id-card * {
    visibility: visible !important;
  }

  /* Position ID card for printing */
  #member-id-card {
    position: absolute !important;
    left: 50% !important;
    top: 20px !important;
    transform: translateX(-50%) !important;

    width: 350px !important;
    max-width: 350px !important;

    margin: 0 !important;
    box-shadow: none !important;

    -webkit-print-color-adjust: exact !important;
    print-color-adjust: exact !important;
  }

  /* Remove page margins */
  @page {
    size: A4 portrait;
    margin: 0;
  }

  html,
  body {
    margin: 0 !important;
    padding: 0 !important;
    background: white !important;
  }
}
</style>
