<template>
  <div class="home">
    <p v-if="!$store.state.isLogin">
      尚未登录，请前往
      <router-link to="/login">Login</router-link>
    </p>

    <p v-else> 已经登录！</p>
  </div>
</template>

<script>
export default {
  name: "HomeView"
}
</script>
