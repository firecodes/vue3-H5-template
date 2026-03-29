<script setup lang="ts">

</script>

<template>
  <div class="root-app">
    <div class="layout">
      <div class="layout-header">
        <div class="header-logo">
          https://wkylin.github.io/pro-react-admin/#/signin
        </div>
        <div class="header-main">
          <div class="header-main-left">
            <div class="header-item">123</div>
          </div>
          <div class="header-main-right">
            <div class="header-item">123</div>
          </div>
        </div>
      </div>
      <div class="layout-body">
        <div class="layout-body-left">
          <div class="body-item">left123</div>
          <div class="body-item">left123</div>
          <div class="body-item">left123</div>
          <div class="body-item">left123</div>
          <div class="body-item">left123</div>
          <div class="body-item">left123</div>
        </div>
        <div class="layout-body-main">
          <div class="nav-header">
            <div class="body-item" style="height: auto;">nav-header123</div>
          </div>
          <div class="nav-body">
            <div class="body-item">body123</div>
            <div class="body-item">body123</div>
            <div class="body-item">123</div>
            <div class="body-item">123</div>
            <div class="body-item">123</div>
            <div class="body-item">123</div>
          </div>
          <div class="nav-footer">
            <div class="body-item" style="height: auto;">footer123</div>
          </div>
        </div>
        <div class="layout-body-right"></div>
      </div>
      <div class="layout-footer">layoutfooter123</div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.root-app {
  box-sizing: border-box;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 100%;
  display: flex;
  overflow: hidden;
  color: #fff;
}

.layout {
  display: flex;
  flex-direction: column;
  flex: auto;
  width: 100%;
  height: 100%;
  overflow: hidden;
  min-height: 0px;
  box-sizing: border-box;

  &-header {
    position: relative;
    background: red;
    height: 60px;
    display: flex;
    flex: 0 0 auto;
    box-sizing: border-box;
    align-items: center;
  }

  &-body {
    display: flex;
    flex-direction: row;
    flex: auto;
    min-height: 0;
    height: 100%;
    overflow: hidden;
    box-sizing: border-box;

    &-left {
      background: rgb(94, 190, 228);
      flex: 0 0 208px;
      max-width: 208px;
      min-width: 208px;
      width: 208px;
      height: 100%;
    }

    &-main {
      display: flex;
      flex-direction: column;
      flex: auto;
      min-height: 0;
      height: 100%;
      background: #333;
    }

    &-right {
      display: none;
      background: rgb(104, 184, 221);
      flex: 0 0 100px;
      max-width: 100px;
      min-width: 100px;
      width: 100px;
      height: 100%;
    }
  }

  &-footer{
      display: none;
    position: relative;
    background: red;
    height: 30px;
    display: flex;
    flex: 0 0 auto;
    box-sizing: border-box;
    align-items: center;
  }
}

.layout-header {
  .header-logo {
    flex: 0 1 208px;
    text-align: center;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: #333;
  }

  .header-main {
    flex: 1 1;
    display: flex;
    min-width: 0;
    align-items: center;

    &-left {
      flex: 1 1 0%;
      min-width: 0px;
      display: flex;
      align-items: center;
      background-color: #888;
    }

    &-right {
      flex: 0 0 auto;
      text-align: right;
      padding-right: 10px;
      background-color: #ff9;
    }
  }
}

.nav {
  &-header {
    flex: 0 0 auto;
    height: 60px;
    background: #ff0;
    box-sizing: border-box;
  }

  &-body {
    box-sizing: border-box;
    flex: auto;
    color: #fff;
    min-height: 0;
    width: 100%;
    height: 100%;
    overflow: hidden;
    background: red;
  }

  &-footer {
    text-align: center;
    height: 40px;
    font-size: 14px;
    line-height: 40px;
    padding: 0 !important;
    box-sizing: border-box;
    background: rgb(108, 173, 108);
  }
}


.header-item {
  height: 100%;
  width: 100px;
  color: #fff;
}

.body-item {
  width: 100px;
  height: 100px;
  color: #fff;
}
</style>
