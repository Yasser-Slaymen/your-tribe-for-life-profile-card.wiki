Ik begon met de bouwfase binnen deze applicatie door gebaseerde Vue app op te zetten. Vervolgens maakte ik in Vue verschillende componenten daarna heb ik dit componenten naar homepagina geimporteert
Zie hieronder een stukje code die het gewenste effect realiseert:

```
<script setup>
import Title from './components/Title.vue'
import Specialty from './components/Specialty.vue'
import Interests from './components/Interests.vue'
</script>

<template>
<div class="container">
  <img alt="logo" class="photo" src="./assets/ys.jpg"  />
  <img alt="logo" class="svg" src="./assets/tr.svg" />
  <img alt="logo" class="logo" src="./assets/logo.svg" />

  <section class="title"><Title/></section>
  <section class="special"><Specialty/></section>
  <section class="interests"><Interests/></section>
  
</div>
</template>

<style scoped>
.container{
  display: grid;
  grid-template-columns:repeat(10,10%);
  grid-template-rows: repeat(10,10%);
  width: 31vw;
  height:90vh;
  border-radius: 2%;
  margin: 0;
  background-color:rgba(255, 255, 255,1);
  padding: 0;
  position:relative;
  top: 1em;
}
.title{
  grid-column:3/10;
}
```