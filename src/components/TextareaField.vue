<script setup>
defineProps({
  modelValue: String,
  label: String,
  placeholder: String,
  maxlength: { type: Number, default: 200 },
});
defineEmits(["modelValue"]);
</script>

<template>
  <div>
    <label class="block text-sm font-bold text-gray-700 mb-2">{{
      label
    }}</label>

    <textarea
      :value="modelValue"
      @input="$emit('modelValue', $event.target.value)"
      :maxlength="maxlength"
      rows="4"
      :placeholder="placeholder"
      class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none transition-colors resize-none"
    ></textarea>

    <div class="flex justify-between items-start mt-2 text-sm text-gray-500">
      <div><slot name="help-text"></slot></div>
      <span>{{ modelValue ? modelValue.length : 0 }} / {{ maxlength }}</span>
    </div>
  </div>
</template>
