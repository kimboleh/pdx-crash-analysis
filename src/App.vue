<script setup lang="ts">
import CrashMap from './components/CrashMap.vue'
import NavBar from './components/NavBar.vue'
import type { NavLink } from './types/nav'

const links: NavLink[] = [
   { label: 'Map', href: '#map', current: true },
   { label: 'About the data', href: '#about' },
]
</script>

<template>
   <NavBar :links="links">
      <template #brand>
         <span id="site-title">Crash PDX</span>
      </template>
   </NavBar>
   <CrashMap />
   <div id="footer-text">
      coded by <a href="https://github.com/kimboleh">Kimberly Nachbur</a> | last updated 12.12.2026
   </div>
</template>

<style scoped></style>
