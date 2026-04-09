<script setup lang="ts">
type Variant = "primary" | "secondary";
type ButtonProps = {
  class?: string;
  variant: Variant;
};

const props = withDefaults(defineProps<ButtonProps>(), { variant: "primary" });

const buttonVariantStyle: Record<Variant, string> = {
  primary:
    "bg-blue-600 text-sm font-semibold text-white shadow-sm transition hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 active:scale-[0.99] disabled:bg-slate-300",
  secondary:
    "bg-white text-sm font-semibold text-gray-600 shadow-sm transition focus:outline-none focus:ring-2 focus:ring-slate-500",
};

const buttonClasses = [
  "inline-flex items-center justify-center rounded-lg px-4 py-3 disabled:cursor-not-allowed",
  buttonVariantStyle[props.variant],
  props.class,
].join(" ");
</script>
<template>
  <button :class="buttonClasses">
    <slot></slot>
  </button>
</template>
