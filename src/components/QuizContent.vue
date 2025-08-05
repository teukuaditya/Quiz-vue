<template>
  <section id="question-container">
    <h1 class="question-title">{{ currentQuestion.text }}</h1>
  </section>

  <section id="option-container">
    <div
      v-for="option in currentQuestion.answers"
      :key="option.id"
      @click="emitSelectedOption(option)"
      class="option"
    >
      <p class="option-label">{{ option.label }}</p>
      <div class="option-value">{{ option.text }}</div>
    </div>
  </section>
</template>

<script setup>
import { defineProps } from "vue";

const emit = defineEmits(["selectOption"]);
const props = defineProps({
  quiz: Object,
  currentQuestion: Object,
  currentQuestionIndex: Number,
});

function emitSelectedOption(option) {
  emit("selectOption", option);  // Menghapus tanda ":"
}
</script>

<style scoped>
#question-container {
  padding: 2rem;
}

.question-title {
  font-size: 1.5rem;
  color: #333;
  margin-bottom: 2rem;
  text-align: center;
  font-weight: 600;
}

#option-container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.option {
  background-color: #f8f9fa;
  border: 2px solid #e9ecef;
  border-radius: 12px;
  padding: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
}

.option:hover {
  background-color: #e9ecef;
  border-color: #6e8efb;
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.option-label {
  font-weight: bold;
  color: #6e8efb;
  margin-right: 1rem;
  font-size: 1.2rem;
}

.option-value {
  font-size: 1rem;
  color: #495057;
}

@media (max-width: 480px) {
  .question-title {
    font-size: 1.3rem;
  }

  .option {
    padding: 0.8rem;
  }

  .option-label {
    font-size: 1rem;
  }

  .option-value {
    font-size: 0.9rem;
  }
}
</style>
