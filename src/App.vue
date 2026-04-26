<script setup>
import axios from 'axios'
import { ref } from 'vue'

const data = ref([])
const page = ref(1)

async function getPicsum() {
  try {
    const res = await axios.get('https://picsum.photos/v2/list', {
      params: {
        page: page.value,
        limit: 3,
      },
    })
    data.value.push(...res.data)
    page.value++
  } catch (error) {
    console.error(error)
  }
}

function resetPicsum() {
  data.value = []
  page.value = 1
}
</script>

<template>
  <h1>리스트 렌더링</h1>
  <button type="button" @click="getPicsum">다음</button>
  <button type="button" @click="resetPicsum">리셋</button>
  <div class="container">
    <div class="card" v-for="item in data" :key="item.id">
      <div class="card-img" :style="{ backgroundImage: `url('${item.download_url}')` }"></div>
      <span>{{ item.author }}</span>
    </div>
  </div>
</template>

<style>
* {
  padding: 0;
  margin: 0;
  box-sizing: border-box;
}

.container {
  padding: 20px;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 10px;
}

.card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 10px;
}

.card-img {
  padding-top: 60%;
  background-repeat: no-repeat;
  background-position: center;
  background-size: cover;
}
</style>
