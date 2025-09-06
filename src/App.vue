<script setup lang="ts">
import ResizablePanel from "./components/ResizablePanel.vue";
</script>

<template>
  <div class="h-screen w-screen bg-gray-100 dark:bg-gray-800">
    <h1 class="text-2xl font-bold p-4">My App</h1>
    <ResizablePanel>
      <p class="text-white">
        👋 Hello, I’m inside the resizable panel! Drag the top bar to resize me.
      </p>
    </ResizablePanel>
  </div>
</template>
