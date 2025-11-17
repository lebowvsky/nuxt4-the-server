<template>
  <h1>Add employee</h1>
  <form @submit.prevent="submitForm" class="mt-4">
    <div class="mb-3">
      <label for="fullname" class="form-label">Fullname</label>
      <input id="fullname" class="form-control" type="text" v-model="formData.fullname" required />
    </div>
    <div class="mb-3">
      <label for="position" class="form-label">Position</label>
      <input id="position" class="form-control" type="text" v-model="formData.position" required />
    </div>
    <div class="mb-3">
      <label for="age" class="form-label">Age</label>
      <input id="age" class="form-control" type="number" min="10" max="100" v-model="formData.age" required />
    </div>
    <button class="btn btn-primary">Add employee</button>
  </form>
</template>

<script setup>
import { ref } from "vue";
const formData = ref({
  fullname: "",
  position: "",
  age: null,
});

const submitForm = async () => {
  console.log(formData.value);
  const request = await $fetch("/api/employees", {
    method: "post",
    body: formData.value,
  });
  console.log("response -> ", request);
};
</script>
