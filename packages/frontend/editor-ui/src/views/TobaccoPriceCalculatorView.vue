<template>
  <div>
    <h1>Калькулятор минимальной цены табака жевательного</h1>
    <form @submit.prevent="calculatePrice">
      <div>
        <label for="excise-rate">Ставка акциза (СГ), в рублях за 1 килограмм:</label>
        <input type="number" id="excise-rate" v-model.number="exciseRate" required />
      </div>
      <div>
        <label for="vat-rate">Ставка НДС (СНДС), в долях (например, 0.2 для 20%):</label>
        <input type="number" id="vat-rate" v-model.number="vatRate" required />
      </div>
      <div>
        <label for="weight">Масса потребительской упаковки, в граммах:</label>
        <input type="number" id="weight" v-model.number="weight" required />
      </div>
      <button type="submit">Рассчитать</button>
    </form>
    <div v-if="minimumPrice !== null">
      <h2>Минимальная цена (МЦТЖ): {{ minimumPrice.toFixed(2) }} рублей</h2>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const exciseRate = ref<number>();
const vatRate = ref<number>();
const weight = ref<number>();
const minimumPrice = ref<number | null>(null);

const calculatePrice = () => {
  if (exciseRate.value === undefined || vatRate.value === undefined || weight.value === undefined) {
    return;
  }

  const coefficient = weight.value <= 10 ? 4 : 3.5;
  minimumPrice.value = exciseRate.value * (1 + vatRate.value) * coefficient;
};
</script>

<style scoped>
/* Add some basic styling */
</style>
