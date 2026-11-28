<script setup>
import { computed } from "vue";
import { ChevronLeft, ChevronRight } from "lucide-vue-next";

const props = defineProps({
  meta: {
    type: Object,
    required: true,
    // meta অবজেক্টে থাকবে: current_page, last_page, total, from, to
  },
});

const emit = defineEmits(["page-change"]);

const pages = computed(() => {
  const current = props.meta.current_page || 1;
  const last = props.meta.last_page || 1;
  const range = [];

  for (
    let i = Math.max(1, current - 2);
    i <= Math.min(last, current + 2);
    i++
  ) {
    range.push(i);
  }
  return range;
});

const goToPage = (page) => {
  if (
    page >= 1 &&
    page <= props.meta.last_page &&
    page !== props.meta.current_page
  ) {
    emit("page-change", page);
  }
};
</script>

<template>
  <div
    v-if="meta && meta.last_page > 1"
    class="px-4 py-3.5 bg-slate-50/70 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-600"
  >
    <!-- বাম পাশে তথ্যের সারসংক্ষেপ -->
    <div>
      মোট <strong class="text-slate-800">{{ meta.total }}</strong> টি রেকর্ডের
      মধ্যে <strong class="text-slate-800">{{ meta.from || 0 }}</strong> –
      <strong class="text-slate-800">{{ meta.to || 0 }}</strong> দেখানো হচ্ছে
    </div>

    <!-- ডান পাশে পেজ বাটনসমূহ -->
    <div class="flex items-center space-x-1">
      <button
        type="button"
        @click="goToPage(meta.current_page - 1)"
        :disabled="meta.current_page <= 1"
        class="p-1.5 rounded-lg border border-slate-300 bg-white hover:bg-slate-100 disabled:opacity-40 disabled:pointer-events-none transition"
        title="আগের পেজ"
      >
        <ChevronLeft class="w-4 h-4" />
      </button>

      <button
        v-for="page in pages"
        :key="page"
        type="button"
        @click="goToPage(page)"
        :class="
          page === meta.current_page
            ? 'bg-emerald-600 text-white border-emerald-600 font-bold shadow-2xs'
            : 'bg-white text-slate-700 border-slate-300 hover:bg-slate-100'
        "
        class="px-3 py-1.5 rounded-lg border font-medium transition"
      >
        {{ page }}
      </button>

      <button
        type="button"
        @click="goToPage(meta.current_page + 1)"
        :disabled="meta.current_page >= meta.last_page"
        class="p-1.5 rounded-lg border border-slate-300 bg-white hover:bg-slate-100 disabled:opacity-40 disabled:pointer-events-none transition"
        title="পরের পেজ"
      >
        <ChevronRight class="w-4 h-4" />
      </button>
    </div>
  </div>
</template>
