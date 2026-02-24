<template>
  <section class="products">
    <h2>What I make</h2>

    <ul class="product-list">
      <li>Brownies</li>
      <li>Cupcakes</li>
      <li>Cookies</li>
      <li>Small cakes</li>
      <li>Custard tarts <span>(Pastéis de Nata)</span></li>
      <li>Brigadeiros</li>
    </ul>
  </section>
</template>

<style scoped>
.products {
  padding: 5rem 0;
  text-align: center;
}

h2 {
  font-size: 2.4rem;
  margin-bottom: 2rem;
}

.product-list {
  list-style: none;
  padding: 0;
  margin: 0 auto;
  max-width: 700px;

  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem 4rem;

  font-size: 1.4rem;
}

.product-list li {
  padding: 0.4rem 0;
}

.product-list span {
  font-size: 1.1rem;
  font-style: italic;
  color: #666;
}

@media (max-width: 700px) {
  .product-list {
    grid-template-columns: 1fr;
    font-size: 1.3rem;
  }
}
</style>