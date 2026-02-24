<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue"

const rawImages = ref(
  Object.values(
    import.meta.glob("../assets/gallery/*.{jpg,jpeg,png,webp}", {
      eager: true,
      as: "url",
    })
  )
)

const trackRef = ref(null)
const slideWidth = 300
const interval = 3500
let timer = null

// The track always starts centered on the "active" slide
const centerOffset = slideWidth

function slideNext() {
  const track = trackRef.value
  if (!track) return

  // Animate from center → left
  track.style.transition = "transform 0.5s ease"
  track.style.transform = `translateX(-${centerOffset + slideWidth}px)`

  track.addEventListener(
    "transitionend",
    () => {
      // Rotate real data
      const first = rawImages.value.shift()
      rawImages.value.push(first)

      // Snap back to centered position (invisible)
      track.style.transition = "none"
      track.style.transform = `translateX(-${centerOffset}px)`
    },
    { once: true }
  )
}

function startAutoplay() {
  stopAutoplay()
  timer = setInterval(slideNext, interval)
}

function stopAutoplay() {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
}

onMounted(() => {
  // Initial centered position
  if (trackRef.value) {
    trackRef.value.style.transform = `translateX(-${centerOffset}px)`
  }
  startAutoplay()
})

onBeforeUnmount(stopAutoplay)
</script>

<template>
  <section class="section" id="gallery">
    <h2>A taste of my work</h2>

    <div
      class="carousel"
      @mouseenter="stopAutoplay"
      @mouseleave="startAutoplay"
    >
      <div class="viewport">
        <div class="track" ref="trackRef">
          <div
            v-for="(img, i) in rawImages"
            :key="i"
            class="slide"
          >
            <img :src="img" alt="Baked goods" />
          </div>

          <div class="slide placeholder">
            More to come…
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

/* VIEWPORT — THIS CREATES THE PEEK */
.viewport {
  width: 380px;           /* 300 + 40 + 40 */
  padding: 0 40px;
  overflow: hidden;
}

/* TRACK */
.track {
  display: flex;
  gap: 20px;
}

/* SLIDES */
.slide {
  width: 300px;
  height: 260px;
  border-radius: 18px;
  overflow: hidden;
  flex-shrink: 0;
  background: #f4f0ec;
  transition: box-shadow 0.25s ease;
}

.slide img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.slide:hover {
  box-shadow: 0 10px 22px rgba(0, 0, 0, 0.18);
}

/* PLACEHOLDER */
.placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  background: #eee2dc;
  font-style: italic;
  font-size: 1.2rem;
  color: #666;
}

/* DESKTOP */
@media (min-width: 900px) {
  .viewport {
    width: 840px;
    padding: 0;
  }

  .slide {
    width: 260px;
  }
}
</style>