<script setup lang="ts">
import { useItemsStore } from '@/stores'
import { storeToRefs } from 'pinia'
import { ProductItem } from '@/components'

const { selectedUserItems, selectedAvailableItem } = storeToRefs(useItemsStore())
</script>

<template>
  <div class="selected-panel">
    <div class="selected-panel__user-items">
      <ProductItem v-for="item in selectedUserItems" :key="item.id" :item :disabled="true">
        {{ item.name }}
      </ProductItem>
    </div>
    <div class="selected-panel__count">selected: {{ selectedUserItems.length }} / 6</div>
  </div>

  <div class="selected-available">
    <h4 class="selected-available__title">SELECTED ITEM</h4>
    <span class="selected-available__name">{{ selectedAvailableItem?.name || '-' }}</span>
  </div>
</template>

<style scoped lang="scss">
.selected-panel {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  flex: 1;
  background: var(--gray-200);
  padding: 10px;
  min-height: 100px;
  border-radius: 5px;

  &__user-items {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
  }

  &__count {
    margin-top: 10px;
  }
}

.selected-available {
  width: 150px;
  background: var(--gray-200);
  border-radius: 5px;
  padding: 10px;
  text-align: center;

  &__title {
    font-weight: bold;
  }

  &__name {
    margin-top: 8px;
  }
}
</style>
