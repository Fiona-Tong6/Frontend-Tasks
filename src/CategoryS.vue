<template>
  <div class="categoryS">
    <h2>{{title}}</h2>
    <slot></slot>
  </div>
</template>

<script setup lang="ts" name="CategoryS">
  defineProps(['title'])
</script>

<style scoped>
  .categoryS {
    background: #ffffff;
    border-radius: 12px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
    overflow: hidden;
    display: flex;
    flex-direction: column;
    height: auto;
    min-height: 600px;
  }

  h2 {
    margin: 0;
    padding: 20px;
    background: linear-gradient(135deg, #f6ad55, #ed8936);
    color: #fff;
    font-size: 18px;
    font-weight: 600;
    text-align: center;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  }
</style>
