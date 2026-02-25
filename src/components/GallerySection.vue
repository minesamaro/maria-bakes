<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from "vue"

/* Load images */
const images = Object.values(
  import.meta.glob("../assets/gallery/*.{jpg,jpeg,png,webp}", {
    eager: true,
    as: "url",
  })
)

/* Slides:
   [last] [images...] [placeholder] [images...] [first]
*/
const slides = [
  images[images.length - 1],
  ...images,
  "__placeholder__",
  ...images,
  images[0],
]

const trackRef = ref(null)
const currentIndex = ref(1)
const slideWidth = ref(0)

const INTERVAL = 3500
let timer = null

function updateTransform(animated = true) {
  const track = trackRef.value
  if (!track) return

  track.style.transition = animated ? "transform 0.5s ease" : "none"
  track.style.transform = `translate3d(-${currentIndex.value * slideWidth.value}px, 0, 0)`
}

function nextSlide() {
  currentIndex.value++
  updateTransform(true)

  const track = trackRef.value
  track.addEventListener(
    "transitionend",
    () => {
      // Snap when hitting clones
      if (currentIndex.value === slides.length - 1) {
        currentIndex.value = 1
        updateTransform(false)
      }

      if (currentIndex.value === 0) {
        currentIndex.value = slides.length - 2
        updateTransform(false)
      }
    },
    { once: true }
  )
}

function start() {
  stop()
  timer = setInterval(nextSlide, INTERVAL)
}

function stop() {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
}

onMounted(async () => {
  await nextTick()

  const firstSlide = trackRef.value?.children[0]
  if (firstSlide) {
    slideWidth.value = firstSlide.offsetWidth + 20 // include gap
  }

  updateTransform(false)
  start()
})

onBeforeUnmount(stop)
</script>

<template>
  <section class="section" id="gallery">
    <h2>A taste of my work</h2>

    <div
      class="carousel"
      @mouseenter="stop"
      @mouseleave="start"
      @touchstart="stop"
      @touchend="start"
    >
      <div class="viewport">
        <div class="track" ref="trackRef">
          <div
            v-for="(item, i) in slides"
            :key="i"
            class="slide"
            :class="{ placeholder: item === '__placeholder__' }"
          >
            <template v-if="item !== '__placeholder__'">
              <img :src="item" alt="Gallery image" />
            </template>

            <template v-else>
              More to come…
            </template>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.section {
  text-align: center;
  padding: 5rem 0;
}

h2 {
  font-size: 2.4rem;
  margin-bottom: 2.5rem;
}

/* CAROUSEL */
.carousel {
  display: flex;
  justify-content: center;
}

/* VIEWPORT */
.viewport {
  overflow: hidden;
  width: 100%;
  max-width: 900px;
}

/* TRACK */
.track {
  display: flex;
  gap: 20px;
  will-change: transform;
}

/* SLIDES */
.slide {
  width: 300px;
  height: 260px;
  border-radius: 18px;
  overflow: hidden;
  flex-shrink: 0;
  background: #f4f0ec;
  display: flex;
  align-items: center;
  justify-content: center;
}

.slide img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* PLACEHOLDER */
.placeholder {
  background: #eee2dc;
  font-style: italic;
  font-size: 1.2rem;
  color: #666;
}

/* DESKTOP */
@media (min-width: 900px) {
  .slide {
    width: 260px;
  }
}
</style>