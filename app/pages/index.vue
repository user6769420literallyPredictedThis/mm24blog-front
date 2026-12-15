<script setup lang="ts">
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

async function getPosts(currentPage: number) {
  const data: any = await $fetch('http://localhost:8000/api/posts', {
    query: { page: currentPage },
    headers: { accept: 'application/json' },
  })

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

async function onPageChange(currentPage: number) {
  await navigateTo({ query: { ...route.query, page: currentPage } })
  await getPosts(currentPage)
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <section aria-label="Blog posts">
    <div v-if="posts.length" class="post-grid">
      <el-card v-for="(post, index) in posts" :key="index" class="post-card" shadow="hover">
        <div class="post-card__image-wrap">
          <img v-if="post.image" :src="post.image" :alt="post.title" class="post-card__image" />
          <div v-else class="post-card__image post-card__image--empty">
            <span>Blog post</span>
          </div>
        </div>
        <div class="post-card__body">
          <p class="post-card__date">{{ new Date(post.date).toLocaleDateString() }}</p>
          <h2 class="post-card__title">{{ post.title }}</h2>
          <p class="post-card__description">{{ post.description }}</p>
          <el-link class="post-card__read-more" type="primary" :underline="false">
            Read article <span aria-hidden="true">→</span>
          </el-link>
        </div>
      </el-card>
    </div>

    <el-empty v-else description="No posts found." />

    <el-pagination
      v-if="total > 0"
      class="post-pagination"
      background
      layout="prev, pager, next"
      :current-page="page"
      :page-size="perPage"
      :total="total"
      @current-change="onPageChange"
    />
  </section>
</template>

<style scoped>
.post-card :deep(.el-card__body) {
  padding: 0;
}

.post-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 17rem), 20rem));
  justify-content: center;
  gap: 1.5rem;
}

.post-pagination {
  display: flex;
  justify-content: center;
  margin-top: 2rem;
}

.post-card {
  --el-card-border-color: #e8eaf0;
  border-radius: 1rem;
  transition: transform 180ms ease, box-shadow 180ms ease;
}

.post-card:hover {
  transform: translateY(-4px);
}

.post-card__image-wrap {
  overflow: hidden;
  background: #f1f3f8;
}

.post-card__image {
  display: block;
  width: 100%;
  height: 13rem;
  object-fit: cover;
  transition: transform 250ms ease;
}

.post-card:hover .post-card__image {
  transform: scale(1.04);
}

.post-card__image--empty {
  display: grid;
  place-items: center;
  color: #8b91a1;
  font-size: 0.875rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.post-card__body {
  padding: 1.25rem 1.25rem 1.4rem;
}

.post-card__date {
  margin: 0 0 0.6rem;
  color: #7b8190;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.post-card__title {
  display: -webkit-box;
  overflow: hidden;
  margin: 0;
  color: #202536;
  font-size: 1.125rem;
  font-weight: 700;
  line-height: 1.4;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
}

.post-card__description {
  display: -webkit-box;
  overflow: hidden;
  min-height: 4.5rem;
  margin: 0.75rem 0 1rem;
  color: #62697a;
  font-size: 0.9rem;
  line-height: 1.65;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
}

@media (max-width: 37rem) {
  .post-grid {
    grid-template-columns: minmax(0, 22rem);
  }
}

.post-card__read-more {
  gap: 0.4rem;
  font-size: 0.875rem;
  font-weight: 600;
}

@media (prefers-reduced-motion: reduce) {
  .post-card,
  .post-card__image {
    transition: none;
  }
}
</style>
