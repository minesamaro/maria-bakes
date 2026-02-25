<template>
  <NavBar />
  <AppLayout>
    <HeroSection />
    <ProductsSection />
    <GallerySection />
    <ContactSection />
    <Footer />
  </AppLayout>
</template>

<script setup>
import NavBar from "./components/NavBar.vue"
import AppLayout from "./components/AppLayout.vue"
import HeroSection from "./components/HeroSection.vue"
import ProductsSection from "./components/ProductsSection.vue"
import GallerySection from "./components/GallerySection.vue"
import ContactSection from "./components/ContactSection.vue"
import Footer from "./components/Footer.vue"
</script>