<template>
  <section class="hero">
    <!-- DESKTOP -->
    <div class="hero-desktop">
      <div class="hero-image">
        <img src="../assets/illustration.png" alt="Maria illustration" />
      </div>

      <div class="hero-text">
        <h1>Maria Bakes</h1>
        <p class="subtitle">Cookies, brownies & cupcakes</p>
        <p class="tagline">Homemade treats, made fresh to order</p>
        <a href="#contact" class="btn">Contact me</a>
      </div>
    </div>

    <!-- MOBILE -->
    <div class="hero-mobile">
      <img
        class="hero-mobile-image"
        src="../assets/illustration.png"
        alt="Maria illustration"
      />

      <div class="hero-card">
        <h1>Maria Bakes</h1>
        <p class="subtitle">Cookies, brownies & cupcakes</p>
        <p class="tagline">Homemade treats, made fresh to order</p>
        <a href="#contact" class="btn">Contact me</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* ===== BASE HERO ===== */
.hero {
  padding: 3rem 0 4rem;
}

/* ===== DESKTOP LAYOUT ===== */
.hero-desktop {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;

  max-width: 1000px;      /* constrain width */
  margin: 0 auto;         /* CENTER the hero */
}

.hero-image {
  display: flex;
  justify-content: center;
}

.hero-image img {
  width: 100%;
  max-width: 420px;
  display: block;
}

.hero-text h1 {
  font-family: "Berkshire Swash", serif;
  font-size: 3.6rem;
  color: #631610;
  margin-bottom: 0.6rem;
}

.subtitle {
  font-size: 1.4rem;
  font-weight: 500;
}

.tagline {
  font-size: 1.15rem;
  font-style: italic;
  margin: 1.2rem 0 2.2rem;
}

/* ===== MOBILE LAYOUT ===== */
.hero-mobile-image {
  width: 100%;
  max-width: 340px;
  display: block;
  margin: -6rem auto 0; /* move image UP */
}

/* FLOATING CARD */
.hero-card {
  position: absolute;
  bottom: -2.2rem;
  left: 50%;
  transform: translateX(-50%);

  background: #faf7f3;
  width: 90%;
  max-width: 320px;
  padding: 1.6rem 1.6rem 1.8rem;

  border-radius: 18px;
  text-align: center;

  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.12);
}

.hero-card h1 {
  font-family: "Berkshire Swash", serif;
  font-size: 2.5rem;
  color: #631610;
  margin-bottom: 0.4rem;
}

.hero-card .subtitle {
  font-size: 1.15rem;
}

.hero-card .tagline {
  font-size: 1rem;
  margin: 0.8rem 0 1.4rem;
}

/* ===== RESPONSIVE SWITCH ===== */
@media (max-width: 900px) {
  .hero-desktop {
    display: none;
  }

  .hero-mobile {
    display: flex;
    margin: auto auto 5rem auto;
  }
}

@media (min-width: 901px) {
  .hero-desktop {
    display: grid;
  }

  .hero-mobile {
    display: none;
  }
}
</style>