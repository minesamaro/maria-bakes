<template>
  <footer class="footer">
    <p>
      © {{ year }} Maria Amaro. All rights reserved.
    </p>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear()
</script>

<style scoped>
.footer {
  margin-top: 6rem;
  padding: 2rem 1rem;
  text-align: center;
  font-size: 0.9rem;
  color: #777;
  border-top: 1px solid #eee;
}

.footer p {
  margin: 0;
}
</style>