<template>
  <div class="min-h-screen bg-gray-50 text-gray-900">
    <el-header class="border-b border-gray-200 bg-white">
      <div class="mx-auto flex h-full max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <el-menu mode="horizontal" :ellipsis="false" class="site-menu">
          <el-menu-item index="home">
            <NuxtLink to="/" class="menu-link">Home</NuxtLink>
          </el-menu-item>
          <el-menu-item index="github">
            <a href="https://github.com/element-plus/element-plus" target="_blank" rel="noreferrer" class="menu-link">
              Element Plus on GitHub
            </a>
          </el-menu-item>
        </el-menu>
      </div>
    </el-header>
    <NuxtRouteAnnouncer />
    <main class="mx-auto max-w-7xl px-4 py-8 sm:px-6 lg:px-8">
      <NuxtPage />
    </main>
  </div>
</template>

<style scoped>
.site-menu {
  border-bottom: 0;
}

.menu-link {
  display: flex;
  height: 100%;
  align-items: center;
  color: inherit;
  text-decoration: none;
}
</style>
