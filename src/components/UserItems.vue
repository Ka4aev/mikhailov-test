<script setup lang="ts">
import { useItemsStore } from '@/stores'
import { ProductItem } from '@/components'

const { toggleUserItem, isUserItemSelected, userItems } = useItemsStore()
</script>

<template>
  <div class="item-list">
    <div class="item-list__grid">
      <ProductItem
        v-for="item in userItems"
        :key="item.id"
        :is-selected="isUserItemSelected(item.id)"
        @click="toggleUserItem(item)"
        :item
      />
    </div>
  </div>
</template>

