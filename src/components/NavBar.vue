<template>
  <header class="navbar">
    <div class="nav-inner">
      <span class="brand">Maria Bakes</span>
      <span class="location">Southern Gold Coast · Delivery & pickup</span>
    </div>
  </header>
</template>

<style scoped>
.navbar {
  position: sticky;
  top: 0;
  z-index: 1000;
  background: #faf7f3;
  border-bottom: 1px solid rgba(0, 0, 0, 0.08);
}

.nav-inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 1rem 2rem;

  display: flex;
  justify-content: space-between;
  align-items: center;
}

.brand {
  font-family: "Berkshire Swash", serif;
  font-size: 1.9rem;
  color: #631610;
}

.location {
  font-size: 1rem;
  color: #666;
  letter-spacing: 0.04em;
}

/* Mobile */
@media (max-width: 700px) {
  .nav-inner {
    flex-direction: column;
    gap: 0.4rem;
  }
}

.navbar {
  transition: box-shadow 0.3s ease;
}

.navbar:has(+ main) {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}
</style>