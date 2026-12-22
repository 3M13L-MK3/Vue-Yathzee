<script setup>
const dice = defineModel()

function gooiDobbelstenen() {
  const nieuweWorp = []

  for (let i = 0; i < 5; i++) {
    const willekeurig = Math.random() * 6
    const worp = Math.floor(willekeurig) + 1
    nieuweWorp.push(worp)
  }

  dice.value = nieuweWorp
}
</script>

<template>
  <button @click="gooiDobbelstenen">Gooien</button>
  <p>{{ dice }}</p>
</template>