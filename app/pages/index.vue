<script setup lang="ts">
import Card from 'primevue/card'
import Paginator from 'primevue/paginator'

interface BlogPost {
  title: string
  description: string
  image?: string
  date: string
}

const posts = ref<BlogPost[]>([])
const page = ref(1)
const total = ref(0)
const perPage = ref(10)
const route = useRoute()
await getPosts(Number(route.query.page) || 1)

async function getPosts(p: number) {
  const data: any = await $fetch('http://localhost:8000/api/posts', {
    query: {
      page: p,
    },
    headers: {
      accept: 'application/json',
    }
  });
  page.value = data.current_page
  total.value = data.total
  perPage.value = data.per_page
  posts.value = data.data.map((post: any) => ({
      title: post.title,
      description: post.snippet,
      image: post.images[0]?.path,
      date: post.created_at,
  }))
}

async function onPageChange(event: { page: number; rows: number }) {
  await navigateTo({ query: { ...route.query, page: event.page + 1 } })
  await getPosts(event.page + 1)
}
</script>
<template>
  <section aria-label="Blog posts">
    <div v-if="posts.length" class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-4">
      <Card v-for="(post, index) in posts" :key="index" class="overflow-hidden">
        <template #header>
          <img v-if="post.image" :src="post.image" :alt="post.title" class="h-48 w-full object-cover" />
          <div v-else class="flex h-48 items-center justify-center bg-surface-100 text-surface-500 dark:bg-surface-800">
            No image
          </div>
        </template>
        <template #title>{{ post.title }}</template>
        <template #subtitle>{{ new Date(post.date).toLocaleDateString() }}</template>
        <template #content>
          <p class="line-clamp-4">{{ post.description }}</p>
        </template>
      </Card>
    </div>
    <p v-else class="py-12 text-center text-surface-500">No posts found.</p>

    <Paginator
      v-if="total > 0"
      class="mt-8"
      :first="(page - 1) * perPage"
      :rows="perPage"
      :total-records="total"
      @page="onPageChange"
    />
  </section>
</template>
