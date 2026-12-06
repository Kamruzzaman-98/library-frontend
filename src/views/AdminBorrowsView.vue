<script setup>
import { ref, reactive, onMounted } from "vue";
import apiClient from "../api/axios";
import { useToastStore } from "../stores/toast";
import { downloadCsvReport } from "../utils/downloadReport";
import Pagination from "../components/Pagination.vue";

const toast = useToastStore();
const activeTab = ref("borrows");

const borrows = ref([]);
const reservations = ref([]);
const loading = ref(false);
const filterStatus = ref("");

const borrowPaginationMeta = ref(null);
const reservationPaginationMeta = ref(null);
const exporting = ref(false);

// Walk-in Direct Issue Modal স্টেট
const isDirectIssueModalOpen = ref(false);
const memberSearchQuery = ref("");
const searchedMembers = ref([]);
const selectedMember = ref(null);

const bookSearchQuery = ref("");
const searchedBooks = ref([]);
const selectedBook = ref(null);
const issueDays = ref(14);
const issuingDirect = ref(false);

const fetchBorrows = async (page = 1) => {
  loading.value = true;

  try {
    const params = {
      page,
      per_page: 15,
    };

    if (filterStatus.value) {
      params.status = filterStatus.value;
    }

    const res = await apiClient.get("/admin/borrows", { params });

    borrows.value = res.data.data.data;

    borrowPaginationMeta.value = {
      current_page: res.data.data.current_page,
      last_page: res.data.data.last_page,
      total: res.data.data.total,
      from: res.data.data.from,
      to: res.data.data.to,
    };
  } catch (error) {
    console.error("ইস্যু হিস্ট্রি এরর:", error);

    borrows.value = [];
    borrowPaginationMeta.value = null;
  } finally {
    loading.value = false;
  }
};

const fetchReservations = async (page = 1) => {
  try {
    const params = {
      page,
      per_page: 15,
    };

    const res = await apiClient.get("/admin/reservations", { params });

    reservations.value = res.data.data.data;

    reservationPaginationMeta.value = {
      current_page: res.data.data.current_page,
      last_page: res.data.data.last_page,
      total: res.data.data.total,
      from: res.data.data.from,
      to: res.data.data.to,
    };
  } catch (error) {
    console.error("রিজার্ভেশন লোড এরর:", error);

    reservations.value = [];
    reservationPaginationMeta.value = null;
  }
};

const handleBorrowPageChange = (page) => {
  fetchBorrows(page);
};

const handleReservationPageChange = (page) => {
  fetchReservations(page);
};
onMounted(async () => {
  await Promise.all([fetchBorrows(), fetchReservations()]);
});

const openDirectIssueModal = () => {
  memberSearchQuery.value = "";
  searchedMembers.value = [];
  selectedMember.value = null;
  bookSearchQuery.value = "";
  searchedBooks.value = [];
  selectedBook.value = null;
  issueDays.value = 14;
  isDirectIssueModalOpen.value = true;
};

// পাঠক সার্চ (Member ID, নাম বা মোবাইল)
const searchMembers = async () => {
  if (!memberSearchQuery.value.trim()) {
    searchedMembers.value = [];
    return;
  }
  try {
    const res = await apiClient.get("/admin/members", {
      params: { search: memberSearchQuery.value },
    });
    searchedMembers.value = res.data.data.data;
  } catch (err) {
    console.error(err);
  }
};

// মজুদ বই সার্চ
const searchAvailableBooks = async () => {
  if (!bookSearchQuery.value.trim()) {
    searchedBooks.value = [];
    return;
  }
  try {
    const res = await apiClient.get("/books", {
      params: { search: bookSearchQuery.value, available_only: 1 },
    });
    searchedBooks.value = res.data.data.data;
  } catch (err) {
    console.error(err);
  }
};

// সরাসরি ইস্যু সাবমিট
const handleDirectIssueSubmit = async () => {
  if (!selectedMember.value || !selectedBook.value) {
    toast.error("অনুগ্রহ করে পাঠক এবং বই উভয়ই নির্বাচন করুন।");
    return;
  }

  issuingDirect.value = true;
  try {
    const res = await apiClient.post("/admin/borrows/direct-issue", {
      user_id: selectedMember.value.id,
      book_id: selectedBook.value.id,
      days: issueDays.value,
    });
    toast.success(res.data.message);
    isDirectIssueModalOpen.value = false;
    await Promise.all([fetchBorrows(), fetchReservations()]);
  } catch (err) {
    toast.error(err.response?.data?.message || "বই ইস্যু করা সম্ভব হয়নি!");
  } finally {
    issuingDirect.value = false;
  }
};

// CSV রিপোর্ট এক্সপোর্ট
const handleExportBorrows = async () => {
  exporting.value = true;
  try {
    const query = filterStatus.value ? `?status=${filterStatus.value}` : "";
    await downloadCsvReport(
      `/admin/reports/borrows${query}`,
      `circulation_report_${new Date().toISOString().slice(0, 10)}.csv`,
    );
    toast.success("বিতরণ রিপোর্ট ডাউনলোড হয়েছে!");
  } catch (err) {
    toast.error("রিপোর্ট ডাউনলোড ব্যর্থ হয়েছে!");
  } finally {
    exporting.value = false;
  }
};

const handleIssue = async (id) => {
  try {
    const res = await apiClient.post(`/admin/borrows/${id}/issue`, {
      days: 14,
    });
    toast.success(res.data.message);
    await fetchBorrows();
  } catch (error) {
    toast.error(error.response?.data?.message || "বই ইস্যু করা যায়নি!");
  }
};

const handleReturn = async (id) => {
  if (!confirm("বইটি কি অক্ষত অবস্থায় ফেরত পাওয়া গেছে?")) return;
  try {
    const res = await apiClient.post(`/admin/borrows/${id}/return`);
    toast.success(res.data.message);
    await Promise.all([fetchBorrows(), fetchReservations()]);
  } catch (error) {
    toast.error(error.response?.data?.message || "রিটার্ন সম্পন্ন হয়নি!");
  }
};

const handleReject = async (id) => {
  if (!confirm("আপনি কি এই আবেদনটি বাতিল করতে চান?")) return;
  try {
    const res = await apiClient.post(`/admin/borrows/${id}/reject`);
    toast.success(res.data.message);
    await fetchBorrows();
  } catch (error) {
    toast.error(error.response?.data?.message || "বাতিল করা যায়নি!");
  }
};

const handleIssueFromReservation = async (reservationId) => {
  try {
    const res = await apiClient.post(
      `/admin/reservations/${reservationId}/issue`,
    );
    toast.success(res.data.message);
    await Promise.all([fetchBorrows(), fetchReservations()]);
  } catch (error) {
    toast.error(error.response?.data?.message || "ইস্যু করা সম্ভব হয়নি!");
  }
};
</script>

<template>
  <div class="space-y-6">
    <!-- Top Header & Action Buttons -->
    <div
      class="flex flex-col lg:flex-row justify-between lg:items-center gap-4 border-b border-slate-200 pb-4"
    >
      <div>
        <h1 class="text-2xl font-bold text-slate-800">বই বিতরণ ও জমা ডেস্ক</h1>
        <p class="text-sm text-slate-500">
          সরাসরি বই ইস্যু, রিটার্ন গ্রহণ, ওয়েটিং লিস্ট এবং রিপোর্ট এক্সপোর্ট
        </p>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button
          @click="openDirectIssueModal"
          class="bg-emerald-600 hover:bg-emerald-700 text-white font-semibold px-4 py-2 rounded-lg text-sm transition shadow-xs"
        >
          + সরাসরি বই ইস্যু (Walk-in)
        </button>

        <button
          @click="activeTab = 'borrows'"
          :class="
            activeTab === 'borrows'
              ? 'bg-slate-800 text-white'
              : 'bg-white text-slate-700 border border-slate-200 hover:bg-slate-50'
          "
          class="px-4 py-2 rounded-lg font-medium text-sm transition"
        >
          ইস্যু ও জমা তালিকা
        </button>

        <button
          @click="activeTab = 'reservations'"
          :class="
            activeTab === 'reservations'
              ? 'bg-slate-800 text-white'
              : 'bg-white text-slate-700 border border-slate-200 hover:bg-slate-50'
          "
          class="px-4 py-2 rounded-lg font-medium text-sm transition flex items-center space-x-2"
        >
          <span>ওয়েটিং লিস্ট</span>
          <span
            v-if="reservations.length > 0"
            class="bg-amber-500 text-white text-xs font-bold px-2 py-0.5 rounded-full"
          >
            {{ reservations.length }}
          </span>
        </button>
      </div>
    </div>

    <!-- ==================== ট্যাব ১: ইস্যু ও জমা তালিকা ==================== -->
    <div
      v-if="activeTab === 'borrows'"
      class="bg-white rounded-xl shadow-2xs border border-slate-200 overflow-hidden"
    >
      <div
        class="p-4 border-b border-slate-100 flex flex-wrap justify-between items-center gap-3 bg-slate-50/50"
      >
        <div class="flex items-center space-x-3">
          <span class="text-sm font-semibold text-slate-700">ফিল্টার:</span>
          <select
            v-model="filterStatus"
            @change="fetchBorrows"
            class="border border-slate-300 rounded-lg px-3 py-1.5 text-sm bg-white outline-none focus:ring-2 focus:ring-emerald-500"
          >
            <option value="">সব স্ট্যাটাস</option>
            <option value="pending">পেন্ডিং আবেদন</option>
            <option value="issued">ইস্যুকৃত (পড়ছে)</option>
            <option value="returned">ফেরত এসেছে</option>
          </select>
        </div>

        <button
          @click="handleExportBorrows"
          :disabled="exporting"
          class="text-xs bg-white border border-slate-300 hover:bg-slate-100 text-slate-700 font-semibold px-3.5 py-2 rounded-lg transition"
        >
          {{ exporting ? "ডাউনলোড হচ্ছে..." : "Excel/CSV রিপোর্ট ডাউনলোড" }}
        </button>
      </div>

      <div class="overflow-x-auto">
        <table class="w-full text-left text-sm text-slate-600">
          <thead class="bg-slate-50 text-slate-700 text-xs uppercase">
            <tr>
              <th class="py-3 px-4">পাঠক ও মেম্বার ID</th>
              <th class="py-3 px-4">বই ও শেলফ</th>
              <th class="py-3 px-4">ডিউ ডেট</th>
              <th class="py-3 px-4">জরিমানা</th>
              <th class="py-3 px-4">স্ট্যাটাস</th>
              <th class="py-3 px-4 text-right">অ্যাকশন</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr
              v-for="item in borrows"
              :key="item.id"
              class="hover:bg-slate-50/70"
            >
              <td class="py-3 px-4">
                <div class="font-semibold text-slate-800">
                  {{ item.user?.name }}
                </div>
                <div class="text-xs text-slate-500 font-mono">
                  {{ item.user?.member_code || item.user?.phone }}
                </div>
              </td>
              <td class="py-3 px-4">
                <div class="font-semibold text-slate-800">
                  {{ item.book?.title }}
                </div>
                <div class="text-xs text-slate-400">
                  শেলফ: {{ item.book?.shelf_no || "N/A" }}
                </div>
              </td>
              <td class="py-3 px-4 font-mono text-xs">
                {{ item.due_date || "---" }}
              </td>
              <td
                class="py-3 px-4 font-bold text-xs"
                :class="
                  item.fine_amount > 0 ? 'text-red-600' : 'text-slate-400'
                "
              >
                {{ item.fine_amount > 0 ? `${item.fine_amount} ৳` : "০ ৳" }}
              </td>
              <td class="py-3 px-4">
                <span
                  :class="{
                    'bg-amber-100 text-amber-800': item.status === 'pending',
                    'bg-blue-100 text-blue-800': item.status === 'issued',
                    'bg-emerald-100 text-emerald-800':
                      item.status === 'returned',
                    'bg-red-100 text-red-800': item.status === 'rejected',
                  }"
                  class="px-2.5 py-0.5 rounded-full text-xs font-semibold"
                >
                  {{ item.status }}
                </span>
              </td>
              <td class="py-3 px-4 text-right space-x-2">
                <template v-if="item.status === 'pending'">
                  <button
                    @click="handleIssue(item.id)"
                    class="bg-emerald-600 hover:bg-emerald-700 text-white px-3 py-1 rounded-lg text-xs font-medium transition"
                  >
                    ইস্যু অনুমোদন
                  </button>
                  <button
                    @click="handleReject(item.id)"
                    class="bg-red-50 text-red-600 hover:bg-red-100 px-3 py-1 rounded-lg text-xs font-medium transition"
                  >
                    বাতিল
                  </button>
                </template>

                <template v-else-if="item.status === 'issued'">
                  <button
                    @click="handleReturn(item.id)"
                    class="bg-blue-600 hover:bg-blue-700 text-white px-3 py-1 rounded-lg text-xs font-medium transition"
                  >
                    ফেরত গ্রহণ করুন
                  </button>
                </template>

                <span v-else class="text-xs text-slate-400">সম্পন্ন</span>
              </td>
            </tr>
            <tr v-if="borrows.length === 0">
              <td colspan="6" class="text-center py-8 text-slate-400">
                কোনো রেকর্ড পাওয়া যায়নি।
              </td>
            </tr>
          </tbody>
        </table>
      </div>
      <!-- Borrows Pagination -->
      <div class="p-4 border-t border-slate-100">
        <Pagination
          v-if="borrowPaginationMeta"
          :meta="borrowPaginationMeta"
          @page-change="handleBorrowPageChange"
        />
      </div>
    </div>

    <!-- ==================== ট্যাব ২: ওয়েটিং লিস্ট ==================== -->
    <div
      v-if="activeTab === 'reservations'"
      class="bg-white rounded-xl shadow-2xs border border-slate-200 overflow-hidden"
    >
      <div class="p-4 border-b border-slate-100 bg-amber-50/40">
        <h2 class="text-sm font-bold text-slate-800">
          বই রিজার্ভেশন সিরিয়াল তালিকা
        </h2>
        <p class="text-xs text-slate-500">
          বই ফেরত আসার সাথে সাথে ১ম সিরিয়ালের পাঠক স্বয়ংক্রিয়ভাবে নোটিফাইড হবেন।
        </p>
      </div>

      <div class="overflow-x-auto">
        <table class="w-full text-left text-sm text-slate-600">
          <thead class="bg-slate-50 text-slate-700 text-xs uppercase">
            <tr>
              <th class="py-3 px-4">পাঠক ও ফোন</th>
              <th class="py-3 px-4">রিজার্ভকৃত বই</th>
              <th class="py-3 px-4">আবেদনের সময়</th>
              <th class="py-3 px-4">অবস্থা</th>
              <th class="py-3 px-4 text-right">অ্যাকশন</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr
              v-for="res in reservations"
              :key="res.id"
              class="hover:bg-slate-50/70"
            >
              <td class="py-3 px-4">
                <div class="font-semibold text-slate-800">
                  {{ res.user?.name }}
                </div>
                <div class="text-xs text-slate-500 font-mono">
                  {{ res.user?.phone }} ({{ res.user?.member_code }})
                </div>
              </td>
              <td class="py-3 px-4">
                <div class="font-semibold text-slate-800">
                  {{ res.book?.title }}
                </div>
                <div class="text-xs text-slate-400">
                  মজুদ কপি: {{ res.book?.available_copies }} টি
                </div>
              </td>
              <td class="py-3 px-4 text-xs font-mono">
                {{ new Date(res.created_at).toLocaleDateString("bn-BD") }}
              </td>
              <td class="py-3 px-4">
                <span
                  v-if="res.status === 'notified'"
                  class="px-2.5 py-0.5 rounded-full text-xs bg-emerald-100 text-emerald-800 font-bold"
                >
                  বই মজুদ আছে (Notified)
                </span>
                <span
                  v-else
                  class="px-2.5 py-0.5 rounded-full text-xs bg-amber-100 text-amber-800 font-medium"
                >
                  অপেক্ষমান (Waiting)
                </span>
              </td>
              <td class="py-3 px-4 text-right">
                <button
                  v-if="res.book?.available_copies > 0"
                  @click="handleIssueFromReservation(res.id)"
                  class="bg-emerald-600 hover:bg-emerald-700 text-white px-3 py-1 rounded-lg text-xs font-medium transition"
                >
                  সরাসরি ইস্যু করুন
                </button>
                <span v-else class="text-xs text-slate-400"
                  >বই ফেরতের অপেক্ষায়</span
                >
              </td>
            </tr>
            <tr v-if="reservations.length === 0">
              <td colspan="5" class="text-center py-8 text-slate-400">
                বর্তমানে কোনো বইয়ের ওয়েটিং লিস্ট নেই।
              </td>
            </tr>
          </tbody>
        </table>
      </div>
      <!-- Reservations Pagination -->
      <div class="p-4 border-t border-slate-100">
        <Pagination
          v-if="reservationPaginationMeta"
          :meta="reservationPaginationMeta"
          @page-change="handleReservationPageChange"
        />
      </div>
    </div>

    <!-- ==================== Walk-in Direct Issue Modal ==================== -->
    <div
      v-if="isDirectIssueModalOpen"
      style="
        position: fixed;
        inset: 0;
        background: rgba(15, 23, 42, 0.65);
        z-index: 60;
      "
      class="flex items-center justify-center p-4"
    >
      <div
        class="bg-white rounded-2xl max-w-lg w-full p-6 shadow-2xl space-y-4 max-h-[90vh] overflow-y-auto"
      >
        <div
          class="flex justify-between items-center border-b border-slate-100 pb-3"
        >
          <div>
            <h3 class="text-lg font-bold text-slate-800">
              সরাসরি বই ইস্যু করুন (Walk-in Desk)
            </h3>
            <p class="text-xs text-slate-500">
              পাঠকের Member ID বা নাম এবং বই নির্বাচন করে ইস্যু করুন
            </p>
          </div>
          <button
            @click="isDirectIssueModalOpen = false"
            class="text-slate-400 hover:text-slate-600 text-2xl leading-none"
          >
            &times;
          </button>
        </div>

        <div class="space-y-4">
          <!-- ধাপ ১: পাঠক নির্বাচন -->
          <div>
            <label class="block text-sm font-semibold text-slate-700 mb-1"
              >১. পাঠক খুঁজুন (Member ID / নাম / ফোন) *</label
            >
            <div
              v-if="selectedMember"
              class="flex items-center justify-between bg-emerald-50 border border-emerald-200 p-3 rounded-lg"
            >
              <div>
                <div class="font-bold text-sm text-emerald-900">
                  {{ selectedMember.name }}
                </div>
                <div class="text-xs font-mono text-emerald-700">
                  {{ selectedMember.member_code }} &bull;
                  {{ selectedMember.phone }}
                </div>
              </div>
              <button
                @click="selectedMember = null"
                class="text-xs text-red-600 font-semibold hover:underline"
              >
                পরিবর্তন
              </button>
            </div>
            <div v-else>
              <input
                v-model="memberSearchQuery"
                @input="searchMembers"
                type="text"
                placeholder="যেমন: LIB-2026-0001 বা রহিম..."
                class="w-full border border-slate-300 rounded-lg p-2.5 text-sm outline-none focus:ring-2 focus:ring-emerald-500"
              />
              <div
                v-if="searchedMembers.length > 0"
                class="mt-1 border border-slate-200 rounded-lg divide-y max-h-36 overflow-y-auto bg-white shadow-sm"
              >
                <button
                  v-for="m in searchedMembers"
                  :key="m.id"
                  type="button"
                  @click="
                    selectedMember = m;
                    searchedMembers = [];
                  "
                  class="w-full text-left px-3 py-2 hover:bg-emerald-50 text-xs flex justify-between items-center"
                >
                  <span class="font-bold text-slate-800">{{ m.name }}</span>
                  <span class="font-mono text-slate-500">{{
                    m.member_code || m.phone
                  }}</span>
                </button>
              </div>
            </div>
          </div>

          <!-- ধাপ ২: বই নির্বাচন -->
          <div>
            <label class="block text-sm font-semibold text-slate-700 mb-1"
              >২. মজুদ বই খুঁজুন (বইয়ের নাম বা লেখক) *</label
            >
            <div
              v-if="selectedBook"
              class="flex items-center justify-between bg-blue-50 border border-blue-200 p-3 rounded-lg"
            >
              <div>
                <div class="font-bold text-sm text-blue-900">
                  {{ selectedBook.title }}
                </div>
                <div class="text-xs text-blue-700">
                  {{ selectedBook.author }} &bull; শেলফ:
                  {{ selectedBook.shelf_no || "N/A" }} (মজুদ:
                  {{ selectedBook.available_copies }})
                </div>
              </div>
              <button
                @click="selectedBook = null"
                class="text-xs text-red-600 font-semibold hover:underline"
              >
                পরিবর্তন
              </button>
            </div>
            <div v-else>
              <input
                v-model="bookSearchQuery"
                @input="searchAvailableBooks"
                type="text"
                placeholder="বইয়ের শিরোনাম লিখুন..."
                class="w-full border border-slate-300 rounded-lg p-2.5 text-sm outline-none focus:ring-2 focus:ring-emerald-500"
              />
              <div
                v-if="searchedBooks.length > 0"
                class="mt-1 border border-slate-200 rounded-lg divide-y max-h-36 overflow-y-auto bg-white shadow-sm"
              >
                <button
                  v-for="b in searchedBooks"
                  :key="b.id"
                  type="button"
                  @click="
                    selectedBook = b;
                    searchedBooks = [];
                  "
                  class="w-full text-left px-3 py-2 hover:bg-blue-50 text-xs flex justify-between items-center"
                >
                  <div>
                    <div class="font-bold text-slate-800">{{ b.title }}</div>
                    <div class="text-slate-500">{{ b.author }}</div>
                  </div>
                  <span
                    class="bg-emerald-100 text-emerald-800 font-bold px-2 py-0.5 rounded"
                    >মজুদ: {{ b.available_copies }}</span
                  >
                </button>
              </div>
            </div>
          </div>

          <!-- ধাপ ৩: কত দিনের জন্য ইস্যু হবে -->
          <div>
            <label class="block text-sm font-semibold text-slate-700 mb-1"
              >৩. ফেরতের সময়সীমা (দিন)</label
            >
            <select
              v-model="issueDays"
              class="w-full border border-slate-300 rounded-lg p-2.5 text-sm bg-white"
            >
              <option :value="3">৩ দিন</option>
              <option :value="7">৭ দিন</option>
              <option :value="14">১৪ দিন (স্ট্যান্ডার্ড)</option>
              <option :value="21">২১ দিন</option>
              <option :value="30">৩০ দিন</option>
            </select>
          </div>

          <div
            class="flex justify-end space-x-2 pt-3 border-t border-slate-100"
          >
            <button
              type="button"
              @click="isDirectIssueModalOpen = false"
              class="px-4 py-2 text-sm text-slate-600 bg-slate-100 rounded-lg font-medium"
            >
              বাতিল
            </button>
            <button
              @click="handleDirectIssueSubmit"
              :disabled="issuingDirect || !selectedMember || !selectedBook"
              class="px-5 py-2 text-sm text-white bg-emerald-600 hover:bg-emerald-700 rounded-lg font-semibold transition disabled:opacity-50"
            >
              {{ issuingDirect ? "ইস্যু হচ্ছে..." : "বই ইস্যু নিশ্চিত করুন" }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
