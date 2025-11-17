<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Cuaca App</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Blank</ion-title>
        </ion-toolbar>
      </ion-header>

      <div class="p-2">
        <p v-if="!data && !errorFetch">Loading...</p>
        <p v-if="errorFetch">{{ errorFetch }}</p>

        <div
          v-if="data"
          class="grid grid-cols-[repeat(auto-fit,minmax(300px,1fr))] gap-2"
        >
          <ion-card
            v-for="(temp, index) in data.hourly.temperature_2m.slice(0, 24)"
            :key="index"
          >
            <ion-card-header class="bg-white">
              <ion-card-title class="text-black">{{
                new Date(data.hourly.time[index]).toLocaleString("id-ID", {
                  weekday: "long",
                  hour: "numeric",
                  minute: "numeric",
                })
              }}</ion-card-title>
              <ion-card-subtitle class="text-gray-600"
                >Latitude {{ data.latitude }} Longitude
                {{ data.longitude }}</ion-card-subtitle
              >
            </ion-card-header>

            <ion-card-content class="bg-sky-300 text-gray-600 p-0 px-4">
              Temperature : {{ temp }}°C
            </ion-card-content>
          </ion-card>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { dataWeather } from "@/utils/Type";
import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
} from "@ionic/vue";
import axios from "axios";
import { onMounted, ref } from "vue";

//State
const data = ref<dataWeather | null>(null);
const errorFetch = ref<string | null>(null);

const fetchData = async () => {
  try {
    const response = await axios.get(
      "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m"
    );

    console.log(response.data);

    data.value = response.data;
  } catch (error) {
    console.error("Error fetching data:", error);
    errorFetch.value = "Failed to fetch data.";
  }
};

onMounted(() => {
  fetchData();
});
</script>

<style scoped>
/* #container {
  text-align: center;

  position: absolute;
  left: 0;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
}

#container strong {
  font-size: 20px;
  line-height: 26px;
}

#container p {
  font-size: 16px;
  line-height: 22px;

  color: #8c8c8c;

  margin: 0;
}

#container a {
  text-decoration: none;
} */
</style>
