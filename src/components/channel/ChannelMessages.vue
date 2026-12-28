<template>
  <div ref="channel-messages" class="channel-messages">
    <template v-for="(message, index) in channel.currentMessages" :key="message.id">
      <ChannelMessageItem
        :message="message"
        :userList="userList"
        :groupStartPositions="groupStartPositions"
        :index="index"
      />
    </template>
  </div>
</template>

<script setup lang="ts">
  import { useElementSize, useScroll, useThrottleFn } from '@vueuse/core';
  import { nextTick, useTemplateRef, watch } from 'vue';
  import { useMessageGroups } from '#composables/useMessageGroups.ts';
  import { useChannelStore, useIrcStore, useLayoutStore, useUserListStore } from '#stores';
  import ChannelMessageItem from './ChannelMessageItem.vue';

  const irc = useIrcStore();
  const channel = useChannelStore();
  const userList = useUserListStore();
  const groupStartPositions = useMessageGroups(() => channel.currentMessages);
  const layout = useLayoutStore();

  // Auto-scrolling on messages
  const scrollRef = useTemplateRef('channel-messages');
  const { y, arrivedState } = useScroll(scrollRef, {
    behavior: 'instant',
    offset: { bottom: 30 },
  });
  const scrollToBottom = useThrottleFn(
    () => {
      nextTick(() => {
        if (scrollRef.value) {
          y.value = scrollRef.value.scrollHeight;
        }
      });
    },
    100,
    true,
  );
  const elemSize = useElementSize(scrollRef);

  watch([elemSize.height, elemSize.width], () => {
    if (arrivedState.bottom) {
      scrollToBottom();
    }
  });
  watch(
    () => channel.currentMessages,
    (currentMessages) => {
      // Auto-scroll when:
      // - already scrolled down
      // - our user just posted a new message
      if (arrivedState.bottom || currentMessages.at(-1)?.username === irc.currentUser.username) {
        scrollToBottom();
      }
    },
  );
  watch(
    () => layout.windowState,
    (_, prevWindowState) => {
      if (prevWindowState === 'minimized') {
        scrollToBottom();
      }
    },
  );
</script>

<style scoped>
  .channel-messages {
    display: flex;
    flex-direction: column;
    padding-block: 0.5em;
    height: 100%;
    overflow-x: hidden;
    overflow-y: auto;
    isolation: isolate;
  }
</style>
