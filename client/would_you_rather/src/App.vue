<script setup>
import { ref, onMounted } from 'vue'
import WouldYouRather from './components/WouldYouRather.vue'
import wyrService from './services/wyrService.js'

// Data for the question, and two answers
const wyrQuestion = ref("")
const wyrAnswer1 = ref("")
const wyrAnswer2 = ref("")

// Will store the user’s selection
const userSelection = ref("")


// When component is loaded, this callback function will be called
onMounted(() => {
  //get a random question from the api
  wyrService.getRandomWYR().then((myData) => {

    // myData will look like this:
    // {
    //   "question": "Live in a house shaped like a triangle or a house shaped like a circle?",
    //   "answer1": "Triangle house",
    //   "answer2": "Circle house"
    // }

  

    wyrQuestion.value = myData.question
    wyrAnswer1.value = myData.answer1
    wyrAnswer2.value = myData.answer2
  })
})

function updateUserSelection(userChoice) {
  userSelection.value = `Thanks! You chose ${userChoice}!`
}
</script>

<template>
  <div id="app-component">
    <h1>Would You Rather...</h1>

    <WouldYouRather
      :question="wyrQuestion"
      :answer1="wyrAnswer1"
      :answer2="wyrAnswer2"
      @answer-selected="updateUserSelection"
    />

    <p class="result">{{ userSelection }}</p>
  </div>
</template>

<style scoped>
#app-component{

/* font-size: 3em;*/
  background-color: aqua;
  padding: 40px;
}
h1 {
  font-size: 1.8rem;
  font-weight: 600;
  margin: 10px 0 18px;
  color: #000;
}

p{
  font-family: 'Courier New', Courier, monospace;
}
.result {
  margin-top: 20px;
  font-size: 1.2rem;
  font-weight: bold;
  color: #000;
}
</style>