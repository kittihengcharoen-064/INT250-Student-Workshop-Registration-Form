<script setup>
import { defineProps, defineModel } from "vue";

const model = defineModel();
const props = defineProps({
  label: { type: String, default: "Year Level" },
  options: { type: Array, default: () => [] },
  required: { type: Boolean, default: false },
  error: { type: String, default: "" },
});
</script>
<template>
  <div class="flex flex-col gap-2">
    <label class="text-[13px] font-semibold text-gray-900 tracking-tight">
      {{ props.label }}
      <span v-if="props.required" class="text-red-500 ml-0.5">*</span>
    </label>

    <div class="grid grid-cols-4 gap-2">
      <label
        v-for="opt in props.options"
        :key="opt.label"
        :class="[
          'relative flex items-center gap-2 p-4 border rounded-lg cursor-pointer',
          model === opt.value
            ? 'border-blue-600 bg-blue-50 '
            : 'border-gray-200 bg-white hover:border-blue-300 hover:bg-blue-50/40',
        ]"
      >
        <input
          type="radio"
          v-model="model"
          :value="opt.value"
          class="absolute top-0 right-0 m-4 accent-blue-600 size-3.5 cursor-pointer"
        />
        <div class="flex flex-col space-y-1">
          <span class="text-[13px] font-semibold text-gray-900">{{
            opt.label
          }}</span>
          <span class="text-[13px] text-slate-500 font-semibold">{{
            opt.level
          }}</span>
        </div>
      </label>
    </div>

    <span
      v-if="props.error"
      class="flex items-center gap-1 text-[12px] text-red-500"
    >
      {{ props.error }}
    </span>
  </div>
</template>
