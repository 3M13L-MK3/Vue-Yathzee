<script setup>
import { computed } from 'vue'

const dice = defineModel()

const bovensteCategorieën = [
  'Enen', 'Tweeën', 'Drieën', 'Vieren', 'Vijven', 'Zessen',
]

const aantallen = computed(() =>
  bovensteCategorieën.map((_, index) =>
    dice.value.filter(getal => getal === index + 1).length,
  ),
)

const totaalOgen = computed(() =>
  dice.value.reduce((totaal, getal) => totaal + getal, 0),
)

const bovensteScores = computed(() =>
  bovensteCategorieën.map((naam, index) => ({
    naam,
    punten: aantallen.value[index] * (index + 1),
  })),
)

function heeftStraat(vanaf, lengte) {
  return aantallen.value
    .slice(vanaf - 1, vanaf - 1 + lengte)
    .every(aantal => aantal > 0)
}

const ondersteScores = computed(() => {
  const hoogsteAantal = Math.max(...aantallen.value)
  const fullHouse = aantallen.value.includes(3) && aantallen.value.includes(2)
  const kleineStraat = [1, 2, 3].some(vanaf => heeftStraat(vanaf, 4))
  const groteStraat = [1, 2].some(vanaf => heeftStraat(vanaf, 5))

  return [
    { naam: 'Three of a Kind', punten: hoogsteAantal >= 3 ? totaalOgen.value : 0 },
    { naam: 'Four of a Kind', punten: hoogsteAantal >= 4 ? totaalOgen.value : 0 },
    { naam: 'Full House', punten: fullHouse ? 25 : 0 },
    { naam: 'Kleine straat', punten: kleineStraat ? 30 : 0 },
    { naam: 'Grote straat', punten: groteStraat ? 40 : 0 },
    { naam: 'Yahtzee', punten: hoogsteAantal === 5 ? 50 : 0 },
    { naam: 'Chance', punten: totaalOgen.value },
  ]
})
</script>

<template>
  <h2>Scoretabel</h2>

  <table>
    <thead>
      <tr>
        <th scope="col">Categorie</th>
        <th scope="col">Punten</th>
      </tr>
    </thead>

    <tbody>
      <tr v-for="score in bovensteScores" :key="score.naam">
        <th scope="row">{{ score.naam }}</th>
        <td>{{ score.punten }}</td>
      </tr>
    </tbody>

    <tbody>
      <tr v-for="score in ondersteScores" :key="score.naam">
        <th scope="row">{{ score.naam }}</th>
        <td>{{ score.punten }}</td>
      </tr>
    </tbody>
  </table>
</template>