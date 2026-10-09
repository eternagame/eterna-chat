<template>
  <div class="login-container">
    <div class="login">
      <BForm @submit.prevent="onSubmit">
        <BFormGroup
          label="Token"
          description="You can get a token from https://eternagame.org/get/chat_token"
          class="mb-3"
        >
          <BFormInput name="token" type="text" v-model.trim="form.token" required />
        </BFormGroup>

        <BButton class="w-100 mb-2" variant="primary" type="submit">Continue</BButton>
        <BButton class="w-100" variant="primary" type="button" @click="anonLogin"
          >Continue as anonymous</BButton
        >
      </BForm>
    </div>
  </div>
</template>
<script setup lang="ts">
  import { useIrcStore } from '#stores';
  import { BForm, BFormInput, BFormGroup, BButton } from 'bootstrap-vue-next';
  import { reactive } from 'vue';

  const irc = useIrcStore();

  const form = reactive({
    token: '',
  });

  function onSubmit() {
    irc.signIn(form.token);
  }

  function anonLogin() {
    irc.signIn();
  }
</script>
<style scoped>
  .login-container {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100dvh;
  }

  .login {
    padding: 0.75rem;
    background-color: #043468;
  }
</style>
