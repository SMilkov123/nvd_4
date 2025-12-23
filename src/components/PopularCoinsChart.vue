<script setup>
import { ref, onMounted, computed } from "vue";
import { Line } from "vue-chartjs";
import ChartService from "../service/chartService";
import { Chart, registerables } from "chart.js";
import { useCoinsStore } from "../store/coinsStore";
Chart.register(...registerables);

const coinsStore = useCoinsStore();

const topCoins = computed(() => {
  return [...coinsStore.coinDataTop50]
    .sort((a, b) => parseFloat(b.volumeUsd24Hr) - parseFloat(a.volumeUsd24Hr))
    .slice(0, 4);
});

const coinColors2 = ref({});
const colors = [
  "rgba(75, 192, 192, 0.5)",
  "rgba(54, 162, 235, 0.5)",
  "rgba(255, 99, 132, 0.5)",
  "rgba(255, 206, 86, 0.5)",
];

const selectedCoinData = ref("1DAY");
const chartData = ref({});
const errors = ref({});

const chartOptions = {
  responsive: true,
  interaction: {
    mode: "index",
    intersect: true,
  },
  plugins: {
    tooltip: {
      enabled: true,
      mode: "index",
      intersect: true,
      callbacks: {
        label: function (context) {
          return `Price: $${formatPrice(context.parsed.y)}`;
        },
      },
    },
  },
  scales: {
    x: { display: false },
    y: { display: true },
  },
};

const fetchChartData = async () => {
  // исчисти стари грешки (опционално)
  errors.value = {};

  for (const coin of topCoins.value) {
    try {
      // ако нема бои за coin-от, дај default
      if (!coinColors2.value[coin.id]) {
        const idx = topCoins.value.findIndex((c) => c.id === coin.id);
        const col = colors[(idx >= 0 ? idx : 0) % colors.length];
        coinColors2.value[coin.id] = {
          backgroundColor: col,
          borderColor: col.replace("0.5", "1"),
        };
      }

      const response = await ChartService.getChart(
        coin.id,
        selectedCoinData.value
      );

      const chartArray = response?.data?.data;

      if (!Array.isArray(chartArray) || chartArray.length === 0) {
        console.error(`There is no chartArray data for ${coin.id}`, response);
        errors.value[coin.id] = `No data available for ${coin.symbol}`;
        continue;
      }

      const prices = chartArray.map((entry) => ({
        date: new Date(entry.date).toLocaleTimeString(),
        price: parseFloat(entry.priceUsd),
      }));

      const coinColor = coinColors2.value[coin.id];

      chartData.value[coin.id] = {
        labels: prices.map((entry) => entry.date),
        datasets: [
          {
            label: `${coin.symbol} Цена во USD`,
            backgroundColor: coinColor.backgroundColor,
            borderColor: coinColor.borderColor,
            borderWidth: 2,
            fill: true,
            data: prices.map((entry) => entry.price),
          },
        ],
      };
    } catch (error) {
      console.error("Error fetching chart data for " + coin.id, error);
      errors.value[coin.id] = `Error fetching data: ${error?.message || error}`;
    }
  }
};


function formatPrice(price) {
  if (price >= 1.01) return price.toFixed(2)

  const [_, decimals] = price.toString().split(".")
  if (!decimals) return price.toFixed(2)

  const firstNonZeroIndex = decimals.search(/[^0]/)

  if (firstNonZeroIndex >= 4) {
    return price.toFixed(8)
  } else if (firstNonZeroIndex >= 2) {
    return price.toFixed(4)
  } else {
    return price.toFixed(2)
  }
}
</script>

<template>
  <div className="bg-[#1B2028] rounded-[10px] p-[20px] w-[1000px] flex flex-wrap justify-around">
    <h1 className="font-bold text-white w-full text-center mb-4 text-3xl">
      Today's most popular coins chart
    </h1>

    <div class="w-full text-center mb-4">
      <label for="timeInterval" class="text-white mr-2">Select Time Interval:</label>
      <select
        id="timeInterval"
        v-model="selectedCoinData"
        @change="fetchChartData"
        class="bg-darkBlue text-white px-4 py-2 rounded border border-lightGray"
      >
        <option value="1DAY">1 Day</option>
        <option value="7DAY">1 Week</option>
        <option value="1MTH">1 Month</option>
      </select>
    </div>

    <div v-for="coin in topCoins" :key="coin.id" className="w-[45%] mb-6">
      <h2 class="text-white font-bold text-center mb-2">{{ coin.symbol }} Price</h2>
      <Line
        v-if="chartData[coin.id] && chartData[coin.id].labels.length > 0"
        :data="chartData[coin.id]"
        :options="chartOptions"
      />
      <p v-else class="text-white text-center">
        {{ errors[coin.id] || `Error fetching chart data for ${coin.symbol}` }}
      </p>
    </div>
  </div>
</template>
