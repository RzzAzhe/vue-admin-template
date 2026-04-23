<template>
  <div :class="{'has-logo':showLogo}">
    <logo v-if="showLogo" :collapse="isCollapse" />
    <el-scrollbar wrap-class="scrollbar-wrapper">
      <el-menu
        :default-active="activeMenu"
        :collapse="isCollapse"
        :background-color="variables.menuBg"
        :text-color="variables.menuText"
        :unique-opened="false"
        :active-text-color="variables.menuActiveText"
        :collapse-transition="false"
        mode="vertical"
      >
        <sidebar-item v-for="route in routes" :key="route.path" :item="route" :base-path="route.path" />
      </el-menu>
    </el-scrollbar>
    <div class="sidebar-user-info" v-if="name">
      <el-dropdown placement="top-end" trigger="click">
        <div class="user-info-wrapper">
          <img :src="avatar+'?imageView2/1/w/80/h/80'" class="user-avatar" :alt="name">
          <div class="user-details" v-show="!isCollapse">
            <span class="user-name">{{ name }}</span>
            <span class="user-role">管理员</span>
          </div>
          <i class="el-icon-caret-top user-menu-icon" v-show="!isCollapse" />
        </div>
        <el-dropdown-menu slot="dropdown" class="user-dropdown-menu">
          <router-link to="/">
            <el-dropdown-item>
              <i class="el-icon-s-home" style="margin-right: 8px;"></i>
              首页
            </el-dropdown-item>
          </router-link>
          <el-dropdown-item divided @click.native="handleProfile">
            <i class="el-icon-user" style="margin-right: 8px;"></i>
            个人信息
          </el-dropdown-item>
          <a target="_blank" href="https://github.com/PanJiaChen/vue-admin-template/">
            <el-dropdown-item>
              <i class="el-icon-share" style="margin-right: 8px;"></i>
              代码仓库
            </el-dropdown-item>
          </a>
          <a target="_blank" href="https://panjiachen.github.io/vue-element-admin-site/#/">
            <el-dropdown-item>
              <i class="el-icon-document" style="margin-right: 8px;"></i>
              文档
            </el-dropdown-item>
          </a>
          <el-dropdown-item divided @click.native="logout">
            <i class="el-icon-switch-button" style="margin-right: 8px;"></i>
            退出登录
          </el-dropdown-item>
        </el-dropdown-menu>
      </el-dropdown>
    </div>
  </div>
</template>

<script>
import { mapGetters } from 'vuex'
import Logo from './Logo'
import SidebarItem from './SidebarItem'
import variables from '@/styles/variables.scss'

export default {
  components: { SidebarItem, Logo },
  computed: {
    ...mapGetters([
      'sidebar',
      'name',
      'avatar'
    ]),
    routes() {
      return this.$router.options.routes
    },
    activeMenu() {
      const route = this.$route
      const { meta, path } = route
      if (meta.activeMenu) {
        return meta.activeMenu
      }
      return path
    },
    showLogo() {
      return this.$store.state.settings.sidebarLogo
    },
    variables() {
      return variables
    },
    isCollapse() {
      return !this.sidebar.opened
    }
  },
  methods: {
    async logout() {
      await this.$store.dispatch('user/logout')
      this.$router.push(`/login?redirect=${this.$route.fullPath}`)
    },
    handleProfile() {
      this.$message('个人信息功能开发中...')
    }
  }
}
</script>
