<template>
  <main class="view">
    <h1 class="view__title">{{ title }}</h1>
    <p>这里只显示桌面端的界面示例。浏览器不会保存账户，也不会发送系统通知。</p>
    <a href="?window=preview-notification-toast">查看通知示例</a>
  </main>
</template>

<script setup lang="ts">
const title = 'AI-Bridge 界面预览';
</script>
