<template>
  <h1>Home</h1>
  <div v-if="pending">Loading...</div>
  <p v-else-if="error">Error : {{ error.message }}</p>
  <div v-else class="row row-cols-1 row-cols-sm-2 row-col-md-2">
    <div v-for="employee in getEmployee" :key="employee.id" class="col">
      <div class="card">
        <div class="card-body">
          <h3 class="card-title">
            {{ employee.fullname }}
          </h3>
          <hr />
          <p class="card-text">{{ employee.position }}</p>
          <p class="card-text">{{ employee.age }}</p>
          <NuxtLink class="btn btn-primary" :to="`/employees/${employee.id}`">details</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>
const { data: getEmployee } = await useFetch("/api/employees");

const { data: postEmployee } = await useFetch("/api/employees", {
  method: "post",
  body: { test: "test" },
});
console.log(postEmployee.value);
</script>
