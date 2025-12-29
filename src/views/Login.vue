<template>
  <div class="login">
    <el-button v-if="!$store.state.isLogin" type="primary" @click="doLogin" >
      登录
    </el-button>

    <el-button v-else type="info" @click="doLogout" >
      退出登录
    </el-button>
  </div>
</template>

<script>
export default {
  name: 'LoginView',
  methods: {
    doLogin () {
      this.$store.commit('login')
      this.$router.push('/')
    },
    doLogout () {
      this.$store.commit('logout')
    }
  }
}
</script>
