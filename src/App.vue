<script setup lang="ts">
import { ActionSheet, Button } from "tdesign-mobile-vue";
import { ref } from "vue";
const visible = ref(false);
</script>

<template>
  <Button @click="visible = true">Show ActionSheet</Button>
  <ActionSheet v-model:visible="visible" :items="['选项1', '选项2']" @cancel="visible = false"></ActionSheet>
</template>

<style scoped></style>
