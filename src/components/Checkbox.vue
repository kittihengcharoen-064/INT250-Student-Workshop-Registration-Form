<script setup>
import { defineProps, defineModel } from "vue";

const model = defineModel();
const props = defineProps({
  label: { type: String, default: "" },
  error: { type: String, default: "" },
});
</script>
<template>
  <div class="flex flex-col gap-1">
    <label class="flex items-start gap-2.5 cursor-pointer group">
      <input
        type="checkbox"
        v-model="model"
        :checked="model.value"
        class="mt-0.5 w-4 h-4 accent-blue-600 cursor-pointer shrink-0"
      />
      <span
        :class="[
          'text-[13px] leading-relaxed select-none',
          'text-gray-500 group-hover:text-gray-700',
        ]"
      >
        {{ props.label }}
      </span>
    </label>

    <span
      v-if="props.error"
      class="flex items-center gap-1 text-[12px] text-red-500 ml-6"
    >
      {{ props.error }}
    </span>
  </div>
</template>
