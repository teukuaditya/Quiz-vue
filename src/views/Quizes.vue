<script setup>
import { ref, watch } from "vue";
import srcQuiz from "../data/quizes.json";
import QuizCard from "../components/QuizCard.vue";

const quizes = ref(srcQuiz);
const search = ref("");

watch(search, () => {
  quizes.value = srcQuiz.filter((quiz) => {
    return quiz.title.toLowerCase().includes(search.value.toLowerCase());
  });
});
</script>

<template>
  
    <header>
      <h1 id="title">QuizVue</h1>
      <input placeholder="Search..." v-model.trim="search" type="text" id="search-input" />
    </header>
    <section id="quiz-container">
      <QuizCard v-for="quiz in quizes" :key="quiz.id" :quiz="quiz" />
    </section>
</template>

<style scoped>
header {
  display: flex;
  margin-bottom: 10px;
  align-items: center;
  margin-top: 10px;
}

#title {
  font-weight: bold;
  margin-right: 30px;
}

#search-input {
  border: none;
  padding: 10px;
  margin-right: 10px;
  background-color: #d3d3d3;
  border-radius: 5px;
}

#quiz-container {
  display: flex;
  flex-wrap: wrap;
  margin-top: 20px;
}

</style>
