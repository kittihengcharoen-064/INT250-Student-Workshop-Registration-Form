<script setup>
import { computed, reactive, ref, watch } from "vue";

import Modal from "./components/Modal.vue";
import InputField from "./components/InputField.vue";
import RadioGroup from "./components/RadioGroup.vue";
import TextareaField from "./components/TextareaField.vue";
import Checkbox from "./components/Checkbox.vue";
import SelectField from "./components/SelectField.vue";
import BaseButton from "./components/BaseButton.vue";

const form = reactive({
  fullName: "",
  studentId: "",
  email: "",
  password: "",
  program: "",
  yearLevel: "",
  bio: "",
  track: "",
  agree: false,
});

const showModal = ref(false);
const submitted = ref(false);

const programOptions = [
  { label: "Computer Science", value: "CS" },
  { label: "Digital Service Innovation", value: "DSI" },
  { label: "Information Technology", value: "IT" },
  { label: "Software Engineering", value: "SE" },
];

const trackOptions = [
  { label: "Frontend UI Development", value: "frontend" },
  { label: "Backend API Design", value: "backend" },
  { label: "UX/UI Design", value: "ux" },
  { label: "AI for Productivity", value: "ai" },
];

const yearOptions = [
  { label: "Year 1", value: "1", level: "Beginner student level" },
  { label: "Year 2", value: "2", level: "Intermidiate foundation" },
  { label: "Year 3", value: "3", level: "Project-focus stage" },
  { label: "Year 4", value: "4", level: "Intership or capstone stage" },
];

const errors = computed(() => {
  const e = {};

  if (!form.fullName.trim()) e.fullName = "Full name is required.";

  if (!form.studentId.trim()) {
    e.studentId = "Student ID is required.";
  } else if (!/^\d{11}$/.test(form.studentId)) {
    e.studentId = "Student ID must be 11 digits.";
  }

  if (!form.email.trim()) {
    e.email = "Email is required.";
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    e.email = "Please enter a valid email address.";
  }

  if (!form.password.trim()) {
    e.password = "Password is required.";
  } else if (form.password.length < 8) {
    e.password = "Password must be at least 8 characters.";
  }

  if (!form.program) e.program = "Please select your program.";
  if (!form.yearLevel) e.yearLevel = "Please select your year level.";
  if (!form.track) e.track = "Please choose a workshop track.";
  if (!form.agree) e.agree = "You must accept the terms before submitting.";

  return e;
});

const isFormValid = computed(() => Object.keys(errors.value).length === 0);

const resetForm = () => {
  submitted.value = false;
  showModal.value = false;
  form.fullName = "";
  form.studentId = "";
  form.email = "";
  form.password = "";
  form.program = "";
  form.yearLevel = "";
  form.bio = "";
  form.track = "";
  form.agree = false;
};

function handleSubmit(event) {
  event.preventDefault();
  submitted.value = true;
  showModal.value = true;
  if (!isFormValid.value) return;
  console.log(form);
}
</script>

<template>
  <div class="min-h-screen bg-slate-100 py-10 px-4">
    <div class="mx-auto max-w-4xl">
      <div
        class="overflow-hidden rounded-2xl bg-white shadow-lg ring-1 ring-slate-200"
      >
        <div class="border-b border-slate-200 bg-slate-50 px-6 py-5 space-y-3">
          <p class="text-sm font-medium text-blue-600">Hands-on Lab</p>
          <h1 class="mt-1 text-2xl font-bold text-slate-900">
            Student Workshop Registration Form
          </h1>
          <p class="mt-2 text-sm text-slate-600">
            Practice styling form controls, focus states, and validation
            feedback with Vue.js and Tailwind CSS
          </p>
        </div>
        <form @submit="handleSubmit($event)" class="p-6 md:p-8 space-y-5">
          <div class="grid grid-cols-2 gap-4 max-sm:grid-cols-1">
            <InputField
              label="Full Name"
              v-model="form.fullName"
              placeholder="Enter your full name"
              :required="true"
              :error="errors.fullName"
            />
            <InputField
              label="Student ID"
              v-model="form.studentId"
              placeholder="e.g. 6601234567"
              :required="true"
              :error="errors.studentId"
            />
          </div>

          <div class="grid grid-cols-2 gap-4 max-sm:grid-cols-1">
            <InputField
              label="Email"
              v-model="form.email"
              type="email"
              placeholder="yourname@example.com"
              :required="true"
              :error="errors.email"
            />
            <InputField
              label="Password"
              v-model="form.password"
              type="password"
              placeholder="At least 8 characters"
              :required="true"
              :error="errors.password"
            />
          </div>

          <div class="grid grid-cols-2 gap-4 max-sm:grid-cols-1">
            <SelectField
              label="Program / Major"
              v-model="form.program"
              placeholder="Select your program"
              :options="programOptions"
              :required="true"
              :error="errors.program"
            />
            <SelectField
              label="Workshop Track"
              v-model="form.track"
              placeholder="Select a track"
              :options="trackOptions"
              :required="true"
              :error="errors.track"
            />
          </div>

          <RadioGroup
            label="Year Level"
            v-model="form.yearLevel"
            :options="yearOptions"
            :required="true"
            :error="errors.yearLevel"
          />

          <TextareaField
            label="Short Bio"
            v-model="form.bio"
            placeholder="Tell us about your interests..."
            :max-length="200"
          />

          <Checkbox
            v-model="form.agree"
            label="I confirm that the information provided is correct and I agree to participate in the workshop activities."
            :error="errors.agree"
          />

          <div class="flex items-center w-full">
            <div
              class="flex items-center justify-between border-t border-slate-200 pt-6 sm:flex-row w-full"
            >
              <div class="text-sm text-slate-500">
                Tip: Try submmiting with empty fields to test validation
                feedback.
              </div>
              <div class="flex gap-3">
                <BaseButton type="reset" @click="resetForm" variant="secondary">
                  Reset Form
                </BaseButton>

                <BaseButton :disabled="!isFormValid" type="submit" variant="primary">
                  Submit Registration
                </BaseButton>
              </div>
            </div>
          </div>
        </form>
      </div>
    </div>
  </div>

  <Modal v-model="showModal">
    <div class="space-y-4">
      <div>
        <svg
          class="w-12 h-12 py-3 bg-green-100 rounded-4xl text-green-600"
          fill="none"
          stroke="currentColor"
          stroke-width="2.5"
          viewBox="0 0 24 24"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M6 12l4 4 8-8"
          />
        </svg>
      </div>
      <div class="text-xl">Registration Submited</div>
      <div class="text-sm text-slate-400">
        Your workshop registration has been recorded successfully
      </div>
      <button
        @click="resetForm"
        class="cursor-pointer bg-green-600 rounded-xl py-2 px-5 text-white float-end"
      >
        Close
      </button>
    </div>
  </Modal>
</template>
