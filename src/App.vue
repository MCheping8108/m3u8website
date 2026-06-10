<script setup>
import { onMounted } from 'vue'
import Hls from 'hls.js'

onMounted(() => {
  const video = document.getElementById('video')

  if (Hls.isSupported()) {
    const hls = new Hls()
    hls.loadSource('https://m3u8registry.peacefuly.top/output_playlist.m3u8')
    hls.attachMedia(video)

    hls.on(Hls.Events.MANIFEST_PARSED, () => {
      video.play()
    })
  } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
    // For Safari support
    video.src = 'https://m3u8registry.peacefuly.top/output_playlist.m3u8'
    video.addEventListener('loadedmetadata', () => {
      video.play()
    })
  }
})
</script>

<template>
  <div class="player-container">
    <video id="video" controls class="video-player"></video>
  </div>
</template>

<style scoped>
body {
  margin: 0;
  padding: 0;
}
.player-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
  background: url('/1764755540553.png') no-repeat center center fixed;
  background-size: cover;
}

.video-player {
  width: 100%;
  max-width: 800px;
  height: auto;
}

video {
  object-fit: cover;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.5);
  z-index: 1;
  position: relative;
}
</style>
