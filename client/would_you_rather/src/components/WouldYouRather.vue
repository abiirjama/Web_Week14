<script setup>
import { ref , watch} from 'vue'

//these props are sent from the parent component
defineProps({
  question:String,
  answer1:String,
  answer2:String
})

//this event will send the selected answer back to the parent
const emit=defineEmits([
  'answer-selected'
])

//this holds the user's selected answer
const choice = ref(null)

//function choiceMade() {
//  emit ('answer-selected',choice.value)
//}

// whenever the user selects a radio button, emit the answer back to the parent
watch(choice,()=>{
  emit('answer-selected',choice.value)

})
</script>

<template>
  <div id="wyr">
    <h2>Make your choice!</h2>
    <h3>{{ question }}</h3>
    <div>
     <input v-model="choice" v-bind:value="answer1 "type="radio" id="answer-1" name="wyr">
     <label for="answer-1">{{ answer1 }}</label>

     <input v-model="choice" v-bind:value="answer2" type="radio" id="answer-2" name="wyr">
     <label for="answer-2">{{ answer2 }}</label>
     </div>
  </div>
 
</template>

<style scoped>
#wyr {
  background-color: #ff8fb8; 
  width: 520px;
  max-width: 85vw;
  padding: 18px 22px;      
  border-radius: 4px;     
  text-align: center;
}

h2 {
  margin-bottom: 10px;
  color: #0b0b0b;
}

h3 {
  margin-bottom: 20px;
  font-weight: normal;
  color: #000;
}

label {
  margin-left: 6px;
  margin-right: 20px;
  cursor: pointer;
  color: #000;
}

input[type="radio"] {
  cursor: pointer;
}
</style>
