<script setup>
import { defineProps } from "vue";

const props = defineProps({
  questionPage: String,
  barPercentage: String, // pastikan nama props sama persis
});
</script>

<template>
  <header>
    <h4>Questions {{ questionPage }}</h4>
    <div class="bar">
      <div class="bar-progress" :style="{ width: barPercentage }"></div>
    </div>
  </header>
</template>

<style scoped>
header {
  background: linear-gradient(135deg, #6e8efb, #a777e3);
  color: #ffffff;
  padding: 2rem;
  text-align: center;
}

h4 {
  margin: 0;
  font-size: 1.2rem;
  font-weight: 600;
  letter-spacing: 1px;
}

.bar {
  background-color: rgba(255, 255, 255, 0.3);
  border-radius: 10px;
  height: 8px;
  margin-top: 1rem;
  overflow: hidden;
}

.bar-progress {
  background-color: #ffffff;
  height: 100%;
  width: 0%; /* Adjust based on current question */
  transition: width 0.5s ease;
}
</style>
