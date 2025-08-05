<script setup>
import QuizContent from "@/components/QuizContent.vue";
import QuizHeader from "@/components/QuizHeader.vue";
import quizes from "@/data/quizes.json";
import { computed, ref } from "vue";
import { useRoute } from "vue-router";

const route = useRoute();
const quizId = parseInt(route.params.id);
const quiz = quizes.find((q) => q.id == quizId);
const numberOfCorrectAnswer = ref(0);

const currentQuestionIndex = ref(0);
const questionPage = computed(() => {
  return `${currentQuestionIndex.value + 1} / ${quiz.questions.length}`;
});

const barPercentage = computed(() => {
  return `${((currentQuestionIndex.value + 1) / quiz.questions.length) * 100}%`;
});

function onSelectOption(option) {
  if (option.correct) {
    numberOfCorrectAnswer.value++;
  }
  currentQuestionIndex.value++;
}
</script>

<template>
  <div class="quiz-container">
    <QuizHeader :questionPage="questionPage" :barPercentage="barPercentage" />
    <QuizContent
      :quiz="quiz"
      :currentQuestion="quiz.questions[currentQuestionIndex]"
      :currentQuestionIndex="currentQuestionIndex"
      @selectOption="onSelectOption"
    />
  </div>
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap");

.quiz-container {
  font-family: "Poppins", sans-serif;
  background-color: #ffffff;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  width: 90%;
  max-width: 600px;
  margin: 2rem auto;
}
@media (max-width: 480px) {
  .quiz-container {
    width: 95%;
  }
}
</style>
