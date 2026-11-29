<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from "vue";

/**
 * 内置画廊组件（替代已从 npm 下架的 @miletorix/vitepress-gallery）
 * 用法与原组件一致：
 *   <Gallery :images="['/a.png']" :captions="['说明']" />
 */
const props = withDefaults(
  defineProps<{
    images: string[];
    captions?: string[];
    /** 每列最小宽度，默认 140px */
    minWidth?: number;
  }>(),
  { captions: () => [], minWidth: 140 },
);

const has = computed(() => Array.isArray(props.images) && props.images.length > 0);
const current = ref(-1);
const total = computed(() => props.images?.length ?? 0);

function open(i: number) {
  current.value = i;
}

function close() {
  current.value = -1;
}

function step(delta: number) {
  if (!total.value) return;
  current.value = (current.value + delta + total.value) % total.value;
}

function onKey(e: KeyboardEvent) {
  if (current.value < 0) return;
  if (e.key === "Escape") close();
  else if (e.key === "ArrowLeft") step(-1);
  else if (e.key === "ArrowRight") step(1);
}

onMounted(() => window.addEventListener("keydown", onKey));
onBeforeUnmount(() => window.removeEventListener("keydown", onKey));
</script>

<template>
  <div v-if="has" class="vpg" :style="{ '--vpg-min': minWidth + 'px' }">
    <figure v-for="(src, i) in images" :key="src + i" class="vpg-item">
      <button
        type="button"
        class="vpg-btn"
        :aria-label="captions[i] ? `查看${captions[i]}` : `查看第 ${i + 1} 张图片`"
        @click="open(i)"
      >
        <img :src="src" :alt="captions[i] || ''" loading="lazy" />
      </button>
      <figcaption v-if="captions[i]" class="vpg-cap">{{ captions[i] }}</figcaption>
    </figure>

    <Teleport to="body">
      <div v-if="current >= 0" class="vpg-mask" @click.self="close">
        <button class="vpg-nav vpg-prev" type="button" aria-label="上一张" @click.stop="step(-1)">‹</button>
        <figure class="vpg-big" @click.stop>
          <img :src="images[current]" :alt="captions[current] || ''" />
          <figcaption v-if="captions[current]">{{ captions[current] }}</figcaption>
        </figure>
        <button class="vpg-nav vpg-next" type="button" aria-label="下一张" @click.stop="step(1)">›</button>
        <button class="vpg-close" type="button" aria-label="关闭" @click.stop="close">×</button>
      </div>
    </Teleport>
  </div>
</template>

<style scoped>
.vpg {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(var(--vpg-min, 140px), 1fr));
  gap: 14px;
  margin: 20px 0;
}

.vpg-item {
  margin: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.vpg-btn {
  width: 100%;
  padding: 0;
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  background: var(--vp-c-bg-soft);
  cursor: zoom-in;
  overflow: hidden;
  transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
}

.vpg-btn:hover {
  transform: translateY(-3px);
  border-color: var(--vp-c-brand-1);
  box-shadow: 0 8px 22px -12px var(--vp-c-brand-1);
}

.vpg-btn img {
  display: block;
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: contain;
  image-rendering: pixelated;
}

.vpg-cap {
  font-size: 13px;
  line-height: 1.4;
  text-align: center;
  color: var(--vp-c-text-2);
}

.vpg-mask {
  position: fixed;
  inset: 0;
  z-index: 2000;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 24px;
  background: rgba(0, 0, 0, 0.72);
  backdrop-filter: blur(4px);
}

.vpg-big {
  margin: 0;
  max-width: min(88vw, 1100px);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.vpg-big img {
  max-width: 100%;
  max-height: 78vh;
  object-fit: contain;
  border-radius: 12px;
  background: var(--vp-c-bg);
  image-rendering: pixelated;
}

.vpg-big figcaption {
  color: #fff;
  font-size: 14px;
  opacity: 0.9;
}

.vpg-nav,
.vpg-close {
  flex: none;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border: 1px solid rgba(255, 255, 255, 0.28);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
  color: #fff;
  font-size: 20px;
  line-height: 1;
  cursor: pointer;
  transition: background-color 0.2s ease, transform 0.2s ease;
}

.vpg-nav:hover,
.vpg-close:hover {
  background: rgba(255, 255, 255, 0.24);
  transform: scale(1.06);
}

.vpg-close {
  position: fixed;
  top: 18px;
  right: 18px;
}

@media (max-width: 640px) {
  .vpg {
    grid-template-columns: repeat(auto-fill, minmax(110px, 1fr));
    gap: 10px;
  }

  .vpg-nav {
    width: 32px;
    height: 32px;
    font-size: 17px;
  }
}
</style>
