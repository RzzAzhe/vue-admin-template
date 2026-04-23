<template>
  <div class="navbar">
    <hamburger :is-active="sidebar.opened" class="hamburger-container" @toggleClick="toggleSideBar" />

    <breadcrumb class="breadcrumb-container" />

    <div class="navbar-right">
      <div class="navbar-info">
        <span class="date-text">{{ currentDate }}</span>
      </div>
    </div>
  </div>
</template>

<script>
import { mapGetters } from 'vuex'
import Breadcrumb from '@/components/Breadcrumb'
import Hamburger from '@/components/Hamburger'
import { parseTime } from '@/utils'

export default {
  components: {
    Breadcrumb,
    Hamburger
  },
  data() {
    return {
      timer: null
    }
  },
  computed: {
    ...mapGetters([
      'sidebar'
    ]),
    currentDate() {
      return parseTime(new Date(), '{y}年{m}月{d}日 星期{a}')
    }
  },
  created() {
    this.startTimer()
  },
  beforeDestroy() {
    if (this.timer) {
      clearInterval(this.timer)
    }
  },
  methods: {
    toggleSideBar() {
      this.$store.dispatch('app/toggleSideBar')
    },
    startTimer() {
      this.timer = setInterval(() => {
        this.$forceUpdate()
      }, 60000)
    }
  }
}
</script>

<style lang="scss" scoped>
.navbar {
  height: 56px;
  overflow: hidden;
  position: relative;
  background: #fff;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.05), 0 1px 2px 0 rgba(0, 0, 0, 0.03);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 8px;

  .hamburger-container {
    line-height: 56px;
    height: 100%;
    cursor: pointer;
    transition: background .3s;
    -webkit-tap-highlight-color: transparent;
    padding: 0 12px;
    border-radius: 8px;
    display: flex;
    align-items: center;

    &:hover {
      background: rgba(99, 102, 241, 0.05);
    }
  }

  .breadcrumb-container {
    flex: 1;
    display: flex;
    align-items: center;
    padding-left: 16px;
  }

  .navbar-right {
    display: flex;
    align-items: center;
    padding-right: 20px;

    .navbar-info {
      display: flex;
      align-items: center;

      .date-text {
        color: #64748b;
        font-size: 14px;
        font-weight: 500;
        background: #f8fafc;
        padding: 6px 16px;
        border-radius: 8px;
      }
    }
  }
}
</style>
