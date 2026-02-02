<script setup lang="ts">
  import { ref, onMounted, onUnmounted, nextTick } from 'vue';
  import { vConfetti } from '@neoconfetti/vue';

  const windowWidth = ref<number>(window.innerWidth);
  const windowHeight = ref<number>(window.innerHeight);
  const showConfetti = ref(false);
  const celebrating = ref(false);

  const updateDimensions = () => {
    windowWidth.value = window.innerWidth;
    windowHeight.value = window.innerHeight;
  };

  const celebrate = async () => {
    showConfetti.value = false;
    celebrating.value = false;
    await nextTick();
    showConfetti.value = true;
    celebrating.value = true;
  }

  onMounted(() => {
    window.addEventListener('resize', updateDimensions);
  });

  onUnmounted(() => {
    window.removeEventListener('resize', updateDimensions);
  });

  // mouse button stuff
  const noButtonPos = ref({ x: 0, y: 0})
  const isMoved = ref(false)

  const moveButton = () => {
    const pad = 100
    const randomX = Math.random() * (window.innerWidth - pad * 2) + pad
    const randomY = Math.random() * (window.innerHeight - pad * 2) + pad

    noButtonPos.value = { x: randomX, y: randomY }
    isMoved.value = true
  }

  const handleNoClick = () => {
    alert("Nice try! But you have to say Yes! ❤️");
  };

</script>

<template>
  <div class="fixed inset-0 w-screen h-screen bg-pink-50 m-0 p-0 overflow-hidden">
    
    <div 
      v-if="showConfetti"
      v-confetti="{ 
        particleCount: 1200, 
        force: 0.5,
        stageHeight: windowHeight,
        stageWidth: windowWidth
      }" 
      class="fixed top-0 left-1/2 w-0 h-0 pointer-events-none z-40"
    />

    <div class="absolute inset-0 flex items-center justify-center p-4">
      <div class="z-10 bg-white p-8 rounded-2xl shadow-xl [font-variant:small-caps] flex flex-col gap-8 w-full md:max-w-1/2 text-center">
        <h1 class="text-5xl md:text-6xl font-bold text-red-800 leading-tight">
          will you be my valentine?
        </h1>
        
        <div class="flex-1 flex items-center justify-center">
          <!-- button -->
          <div class="flex flex-row gap-8" v-if="!celebrating">
            <button 
              @click="celebrate"
              class="rounded-md bg-red-800/50 px-8 py-4 cursor-pointer hover:bg-red-800/60 transition-colors"
            >
              <span class="text-red-800 font-bold">yes</span>
            </button>
            <button 
              @mouseenter="moveButton"
              @click="handleNoClick"
              :style="isMoved ? {
                position: 'fixed',
                left: noButtonPos.x + 'px',
                top: noButtonPos.y + 'px',
                zIndex: 50
              } : {}"
              class="border rounded-md border-red-800/50 px-8 py-4 cursor-pointer hover:bg-red-50 transition-colors"
            >
              <span class="text-red-800 font-bold">no</span>
            </button>
          </div>
          <!-- celebration -->
          <div class="flex flex-col gap-4" v-if="celebrating">
            <h1 class="text-5xl md:text-6xl font-bold">🥹🥹🥹</h1>
            <iframe src="https://giphy.com/embed/hZj44bR9FVI3K" width="397" height="480" style="" frameBorder="0" class="giphy-embed" allowFullScreen></iframe>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
</style>
