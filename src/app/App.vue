<script setup lang="ts">
import { AvailableItems, UserItems, SelectedItems } from '@/components'
</script>

<template>
  <main class="home-page">
    <div class="home-page__section--top">
      <SelectedItems />
    </div>

    <div class="home-page__section--bottom">
      <UserItems />
      <AvailableItems />
    </div>
  </main>
</template>

<style scoped lang="scss">
.home-page {
  padding: 20px;

  &__section {
    &--top {
      display: flex;
      gap: 20px;
      margin-bottom: 20px;
    }
    &--bottom {
      display: flex;
      gap: 20px;
    }
  }
}
</style>
