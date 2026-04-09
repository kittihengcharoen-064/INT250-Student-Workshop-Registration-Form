<script setup>
import { defineProps, defineModel } from "vue";

const model = defineModel();
const props = defineProps({
  label: { type: String, required: true },
  placeholder: { type: String, default: "" },
  type: { type: String, default: "text" },
  required: { type: Boolean, default: false },
  error: { type: String, default: "" },
});
</script>
<template>
  <div class="flex flex-col gap-1">
    <label class="text-[13px] font-semibold text-gray-900 tracking-tight">
      {{ props.label }}
      <span v-if="props.required" class="text-red-500 ml-0.5">*</span>
    </label>

    <input
      :type="props.type"
      v-model="model"
      :placeholder="props.placeholder"
      :class="[
        'w-full px-3 py-2 text-sm text-gray-900 bg-white border rounded-lg outline-none',
        'placeholder:text-gray-400 transition-all duration-150',
        props.error
          ? 'border-red-400 focus:border-red-500 focus:ring-2 focus:ring-red-100'
          : 'border-gray-300 focus:border-blue-600 focus:ring-2 focus:ring-blue-100',
      ]"
    />

    <span
      v-if="props.error"
      class="flex items-center gap-1 text-[12px] text-red-500"
    >
      {{ props.error }}
    </span>
  </div>
</template>
