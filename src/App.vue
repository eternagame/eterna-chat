<template>
  <BApp>
    <ChatApp v-if="irc.isInitialized" />
    <LoginForm v-else />
  </BApp>
</template>

<script setup lang="ts">
  import ChatApp from '#components/ChatApp.vue';
  import LoginForm from '#components/LoginForm.vue';
  import { useIrcStore } from '#stores';
  import { BApp } from 'bootstrap-vue-next';

  const irc = useIrcStore();
</script>
