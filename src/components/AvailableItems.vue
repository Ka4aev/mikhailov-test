<script setup lang="ts">
import { useItemsStore } from '@/stores'
import { storeToRefs } from 'pinia'
import { ProductItem } from '@/components'

const { selectedAvailableItem } = storeToRefs(useItemsStore())
const { toggleAvailableItem, availableItems } = useItemsStore()
</script>

<template>
  <div class="item-list">
    <div class="item-list__grid">
      <ProductItem
        v-for="item in availableItems"
        :key="item.id"
        :item
        :isSelected="selectedAvailableItem?.id === item.id"
        @click="toggleAvailableItem(item)"
      >
        {{ item.name }}
      </ProductItem>
    </div>
  </div>
</template>
