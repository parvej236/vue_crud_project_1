<script setup>
import Hero from '@/components/Hero.vue';
import HomeCards from '@/components/HomeCards.vue';
import JobListings from '@/components/JobListings.vue';
</script>

<template>
  <Hero title="Become a Vue Developer" subtitle="Make your life easy"/>
  <HomeCards />
  <JobListings :limit="3" :showButton="true"/>
</template>