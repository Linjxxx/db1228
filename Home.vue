<template>
  <div class="home">
    <header class="hero">
      <h1>林健炫的个人博客</h1>
      <p>记录生活，分享知识</p>
      <button class="subscribe-btn" @click="subscribe">订阅博客</button>
    </header>
    
    <section class="blog-list">
      <div v-for="blog in blogs" :key="blog.id" class="blog-card">
        <h2>{{ blog.title }}</h2>
        <p class="date">{{ blog.date }}</p>
        <p class="excerpt">{{ blog.excerpt }}</p>
        <div class="blog-actions">
          <router-link :to="`/blog/${blog.id}`" class="read-more">阅读更多</router-link>
          <button class="like-btn" @click="likeBlog(blog.id)">
            ❤️ {{ blog.likes }}
          </button>
        </div>
      </div>
    </section>
    
    <section class="social-section">
      <h2>关注我</h2>
      <div class="social-icons">
        <a href="#" class="social-icon">📧</a>
        <a href="#" class="social-icon">🐧</a>
        <a href="#" class="social-icon">💬</a>
        <a href="#" class="social-icon">📱</a>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const blogs = ref([
  {
    id: 1,
    title: "Vue3入门指南",
    date: "2024-01-15",
    excerpt: "Vue3是目前最流行的前端框架之一，本文将带你快速入门Vue3的核心概念...",
    likes: 128
  },
  {
    id: 2,
    title: "我的大学生活",
    date: "2024-01-10",
    excerpt: "作为一名19岁的大学生，我的大学生活充满了挑战和乐趣...",
    likes: 96
  },
  {
    id: 3,
    title: "前端开发学习路线",
    date: "2024-01-05",
    excerpt: "分享我的前端开发学习路线，希望能帮助到正在学习前端的你...",
    likes: 156
  }
]);

const subscribe = () => {
  alert("感谢订阅！我会定期更新博客内容的。");
};

const likeBlog = (id) => {
  const blog = blogs.value.find(b => b.id === id);
  if (blog) {
    blog.likes++;
  }
};
</script>

<style scoped>
.home {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.hero {
  text-align: center;
  padding: 80px 20px;
  background-color: white;
  border-radius: 12px;
  margin-bottom: 40px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}

.hero h1 {
  font-size: 3rem;
  color: #35495e;
  margin-bottom: 15px;
}

.hero p {
  font-size: 1.3rem;
  color: #666;
  margin-bottom: 30px;
}

.subscribe-btn {
  background-color: #667eea;
  color: white;
  border: none;
  padding: 15px 30px;
  border-radius: 30px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.subscribe-btn:hover {
  background-color: #5a6fd8;
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
}

.blog-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
  margin-bottom: 40px;
}

.blog-card {
  background-color: white;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.blog-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.blog-card h2 {
  font-size: 1.6rem;
  color: #35495e;
  margin-bottom: 12px;
}

.date {
  color: #999;
  font-size: 0.95rem;
  margin-bottom: 18px;
}

.excerpt {
  color: #666;
  margin-bottom: 25px;
  line-height: 1.7;
}

.blog-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.read-more {
  display: inline-block;
  color: #667eea;
  text-decoration: none;
  font-weight: bold;
  padding: 10px 20px;
  border: 2px solid #667eea;
  border-radius: 25px;
  transition: all 0.3s ease;
}

.read-more:hover {
  background-color: #667eea;
  color: white;
}

.like-btn {
  background-color: #ffecf0;
  color: #ff6b81;
  border: none;
  padding: 10px 20px;
  border-radius: 25px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.like-btn:hover {
  background-color: #ff6b81;
  color: white;
  transform: scale(1.05);
}

.social-section {
  text-align: center;
  background-color: white;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.social-section h2 {
  color: #35495e;
  margin-bottom: 30px;
  font-size: 1.8rem;
}

.social-icons {
  display: flex;
  justify-content: center;
  gap: 30px;
}

.social-icon {
  font-size: 2.5rem;
  color: #667eea;
  text-decoration: none;
  transition: transform 0.3s ease, color 0.3s ease;
}

.social-icon:hover {
  transform: scale(1.2);
  color: #5a6fd8;
}
</style>