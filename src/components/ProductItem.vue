<script setup lang="ts">
import type { Item } from '@/shared/types'

interface IProps {
  item: Item
  isSelected?: boolean
  disabled?: boolean
}
withDefaults(defineProps<IProps>(), {
  disabled: false,
})
</script>

<template>
  <div
    class="product-item"
    :class="[{ 'product-item--selected': isSelected }, { 'product-item--disabled': disabled }]"
  >
    {{ item.name }}
  </div>
</template>

<style scoped lang="scss">
.product-item {
  padding: 8px 12px;
  background-color: var(--white);
  transition: background-color 0.2s ease-in-out;
  border-radius: 5px;

  &:not(&--disabled) {
    cursor: pointer;

    &:hover {
      background: var(--gray-300);
    }
  }

  &--selected {
    background: var(--gray-500);
  }

  &--disabled {
    padding: 14px 16px;
    font-size: 18px;
  }
}
</style>
