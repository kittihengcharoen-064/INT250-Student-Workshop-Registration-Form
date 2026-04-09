<script setup>
import { defineModel } from "vue";

const modal = defineModel();
</script>

<template>
  <div
    v-if="modal"
    class="fixed inset-0 z-50 flex items-center bg-black/60 justify-center"
  >
    <div class="bg-white rounded-2xl w-lg p-6 z-10">
      <slot />
    </div>
  </div>
</template>
