<template>
  <div class="p-4 space-y-4">
    <h1 class="text-2xl font-bold mb-4">🎬 影片分享站</h1>

    <div v-if="loading" class="text-gray-400">正在加载影片数据，请稍候...</div>

    <div v-else>
      <div
        v-for="movie in movies"
        :key="movie.id"
        class="bg-gray-800 rounded-2xl p-4 shadow-md hover:shadow-lg transition"
      >
        <div class="flex gap-4">
          <img
            v-if="movie.poster_path"
            :src="`https://image.tmdb.org/t/p/w300${movie.poster_path}`"
            alt="poster"
            class="w-32 h-auto rounded-lg"
          />
          <div class="flex-1">
            <h2 class="text-xl font-semibold">{{ movie.title }}</h2>
            <p class="text-sm text-gray-400 mb-2">{{ movie.release_date }}</p>
            <p class="text-sm mb-2">{{ movie.overview }}</p>

            <a
              v-if="movie.share_link"
              :href="movie.share_link"
              target="_blank"
              class="text-blue-400 hover:underline text-sm"
            >
              🔗 前往分享链接
            </a>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const movies = ref([])
const loading = ref(true)

// ✅ 请在此填入你的金山表格“导出为 CSV 链接”
const sheetUrl = 'https://www.kdocs.cn/l/cqNAG4juSddW?f=csv'

// ✅ TMDB API KEY 来自 .env
const apiKey = import.meta.env.TMDB_API_KEY

onMounted(async () => {
  try {
    const csvRes = await fetch(sheetUrl)
    const csvText = await csvRes.text()

    // 解析 CSV
    const rows = csvText.trim().split('\n').slice(1)
    for (const r of rows) {
      const [title, tmdb_id, link] = r.split(',')
      if (!tmdb_id) continue

      // 从 TMDB 拉取影片详情
      const res = await fetch(
        `https://api.themoviedb.org/3/movie/${tmdb_id}?api_key=${apiKey}&language=zh-CN`
      )
      const data = await res.json()

      // 存入影片数组
      movies.value.push({
        ...data,
        share_link: link ? link.trim() : '',
      })
    }
  } catch (err) {
    console.error('❌ 加载失败:', err)
  } finally {
    loading.value = false
  }
})
</script>

<style scoped>
body {
  background-color: #111;
  color: #fff;
  font-family: system-ui, sans-serif;
}
</style>
