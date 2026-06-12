<script setup>
import { ref, onMounted } from 'vue'
import Hls from 'hls.js'

const currentMusicIndex = ref(-1)

// 全局m3u8 URL
const globalM3u8Url = 'https://m3u8registry.peacefuly.top/output_playlist.m3u8'

// 音乐列表数据
const musicList = ref([
  {
    title: 'Nod-Krai',
    artist: 'AURORA/HOYO-MIX',
    duration: 0,
  },
  {
    title: 'Baba we Twasali',
    artist: 'HOYO-MIX',
    duration: 260,
  },
  {
    title: 'Anthropic Universe',
    artist: '艺术家3',
    duration: 0,
  },
])

// 存储每个音乐项的播放时间
const musicPlaybackTimes = ref({})

// 当前播放的音乐
const selectedMusic = ref({})

// 当前播放的HLS实例
let currentHls = null

// 用于存储timeupdate事件处理器
const timeUpdateHandlers = ref({})

// 页面加载时加载第一个音乐（但不播放）
onMounted(() => {
  if (musicList.value.length > 0) {
    // 加载第一首音乐但不播放
    loadMusic(musicList.value[0], 0)
  }
})

const selectMusic = (music, index, startTime = null) => {
  // 如果当前播放的音乐与点击的音乐相同，则暂停/播放切换
  if (currentMusicIndex.value === index) {
    const video = document.getElementById('video')
    if (!video.paused) {
      video.pause()
    } else {
      video.play()
    }
    return
  }

  selectedMusic.value = music
  currentMusicIndex.value = index
  const video = document.getElementById('video')

  // 获取上次播放位置，如果没有则使用传入的startTime或默认0
  const savedTime = musicPlaybackTimes.value[index] || startTime || 0

  // 只需改变播放时间，无需重新加载m3u8
  video.currentTime = savedTime
  video.play()

  // 移除之前的timeupdate监听器
  if (timeUpdateHandlers.value[index]) {
    video.removeEventListener('timeupdate', timeUpdateHandlers.value[index])
  }

  // 创建新的timeupdate监听器并保存引用
  const updateTimeHandler = () => {
    musicPlaybackTimes.value[index] = video.currentTime
  }
  timeUpdateHandlers.value[index] = updateTimeHandler

  // 添加新的timeupdate监听器
  video.addEventListener('timeupdate', updateTimeHandler)
}

// 加载音乐但不播放
const loadMusic = (music, index) => {
  selectedMusic.value = music
  currentMusicIndex.value = index
  const video = document.getElementById('video')

  if (Hls.isSupported()) {
    // 如果已有HLS实例，先销毁
    if (currentHls) {
      currentHls.destroy()
    }

    currentHls = new Hls()
    currentHls.loadSource(globalM3u8Url)
    currentHls.attachMedia(video)

    currentHls.on(Hls.Events.MANIFEST_PARSED, () => {
      // 设置播放时间为0，但不播放
      video.currentTime = 0

      // 移除之前的timeupdate监听器
      if (timeUpdateHandlers.value[index]) {
        video.removeEventListener('timeupdate', timeUpdateHandlers.value[index])
      }

      // 创建新的timeupdate监听器并保存引用
      const updateTimeHandler = () => {
        musicPlaybackTimes.value[index] = video.currentTime
      }
      timeUpdateHandlers.value[index] = updateTimeHandler

      // 添加新的timeupdate监听器
      video.addEventListener('timeupdate', updateTimeHandler)
    })
  } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
    // 移除之前的timeupdate监听器
    if (timeUpdateHandlers.value[index]) {
      video.removeEventListener('timeupdate', timeUpdateHandlers.value[index])
    }

    // For Safari support
    video.src = globalM3u8Url
    video.addEventListener('loadedmetadata', () => {
      video.currentTime = 0

      // 创建新的timeupdate监听器并保存引用
      const updateTimeHandler = () => {
        musicPlaybackTimes.value[index] = video.currentTime
      }
      timeUpdateHandlers.value[index] = updateTimeHandler

      // 添加新的timeupdate监听器
      video.addEventListener('timeupdate', updateTimeHandler)
    })
  }
}

const seekToTime = (seconds) => {
  const video = document.getElementById('video')
  video.currentTime = seconds

  // 更新当前音乐的播放时间记录
  if (currentMusicIndex.value !== -1) {
    musicPlaybackTimes.value[currentMusicIndex.value] = seconds
  }
}

const formatTime = (seconds) => {
  const minutes = Math.floor(seconds / 60)
  const secondsPart = Math.floor(seconds % 60)
  return `${minutes}:${secondsPart < 10 ? '0' + secondsPart : secondsPart}`
}
</script>

<template>
  <div class="player-container">
    <video id="video" controls class="video-player"></video>
    <div class="musiclist">
      <h2>音乐列表</h2>
      <ul class="music-list">
        <li
          v-for="(item, index) in musicList"
          :key="index"
          @click="selectMusic(item, index) || seekToTime(item.duration)"
          :class="{ active: currentMusicIndex === index }"
          class="music-item"
        >
          <div class="music-info">
            <div class="music-title">{{ item.title }}</div>
            <div class="music-artist">{{ item.artist }}</div>
          </div>
          <div class="music-duration">{{ formatTime(item.duration) }}</div>
        </li>
      </ul>

      <div class="time-controls">
        <h3>时间定位</h3>
        <div class="time-buttons">
          <button @click="seekToTime(30)">30秒</button>
          <button @click="seekToTime(60)">1分钟</button>
          <button @click="seekToTime(120)">2分钟</button>
          <button @click="seekToTime(180)">3分钟</button>
        </div>
        <div class="custom-time-input">
          <input type="number" v-model="customTime" placeholder="输入秒数" />
          <button @click="seekToTime(customTime)">跳转</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.player-container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-size: cover;
  padding: 20px;
}

.video-player {
  width: 100%;
  max-width: 800px;
  height: auto;
  margin-bottom: 20px;
}

.musiclist {
  background: rgba(255, 255, 255, 0.9);
  border-radius: 10px;
  padding: 20px;
  width: 100%;
  max-width: 800px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.5);
}

.musiclist h2 {
  margin-top: 0;
  color: #333;
  text-align: center;
}

.music-list {
  list-style-type: none;
  padding: 0;
  margin: 0;
  max-height: 300px;
  overflow-y: auto;
}

.music-item {
  padding: 12px 15px;
  border-bottom: 1px solid #eee;
  cursor: pointer;
  transition: background-color 0.3s;
}

.music-item:last-child {
  border-bottom: none;
}

.music-item:hover {
  background-color: #f5f5f5;
}

.music-item.active {
  background-color: #a200ff;
  color: white;
}

/* .video-player {
  width: 100%;
  max-width: 800px;
  height: auto;
} */

video {
  object-fit: cover;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.5);
  z-index: 1;
  position: relative;
}
</style>
