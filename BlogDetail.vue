<template>
  <div class="blog-detail">
    <div class="container">
      <h1>{{ blog.title }}</h1>
      <p class="date">{{ blog.date }}</p>
      <div class="content" v-html="blog.content"></div>
      
      <div class="blog-actions">
        <button class="like-btn" @click="likeBlog">❤️ {{ likes }}</button>
        <button class="share-btn" @click="shareBlog">📤 分享</button>
      </div>
      
      <div class="comments">
        <h2>评论</h2>
        <div class="comment-form">
          <textarea v-model="newComment" placeholder="写下你的评论..."></textarea>
          <button @click="addComment">提交评论</button>
        </div>
        <div class="comment-list">
          <div v-for="(comment, index) in comments" :key="index" class="comment">
            <p class="comment-author">访客 {{ index + 1 }}</p>
            <p class="comment-content">{{ comment }}</p>
          </div>
        </div>
      </div>
      
      <router-link to="/" class="back-home">返回首页</router-link>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();
const blog = ref({
  title: '',
  date: '',
  content: ''
});

const likes = ref(0);
const newComment = ref('');
const comments = ref([]);

const blogs = [
  {
    id: 1,
    title: "Vue3入门指南",
    date: "2024-01-15",
    content: `
      <h2>什么是Vue3？</h2>
      <p>Vue3是Vue.js的最新版本，带来了许多新特性和性能改进。</p>
      
      <h2>核心特性</h2>
      <ul>
        <li>Composition API</li>
        <li>Teleport</li>
        <li>Suspense</li>
        <li>响应式系统改进</li>
      </ul>
      
      <h2>开始使用</h2>
      <p>使用Vite创建Vue3项目：</p>
      <pre><code>npm create vite@latest . -- --template vue</code></pre>
    `
  },
  {
    id: 2,
    title: "我的大学生活",
    date: "2024-01-10",
    content: `
      <h2>大学生活初体验</h2>
      <p>作为一名19岁的大学生，我的大学生活充满了挑战和乐趣。</p>
      
      <h2>学习与成长</h2>
      <p>在大学期间，我学习了许多专业知识，包括计算机科学、编程等。</p>
      
      <h2>兴趣爱好</h2>
      <p>除了学习，我还喜欢玩游戏、阅读和听音乐。</p>
    `
  },
  {
    id: 3,
    title: "前端开发学习路线",
    date: "2024-01-05",
    content: `
      <h2>HTML/CSS</h2>
      <p>学习HTML5和CSS3的基础知识，包括语义化标签、Flexbox、Grid等。</p>
      
      <h2>JavaScript</h2>
      <p>掌握JavaScript的核心概念，包括ES6+特性、异步编程、DOM操作等。</p>
      
      <h2>前端框架</h2>
      <p>学习Vue3或React等前端框架，掌握组件化开发思想。</p>
      
      <h2>工具链</h2>
      <p>学习Git、Webpack、Vite等开发工具。</p>
    `
  }
];

onMounted(() => {
  const blogId = parseInt(route.params.id);
  blog.value = blogs.find(b => b.id === blogId) || {
    title: "博客不存在",
    date: "",
    content: "抱歉，您访问的博客不存在。"
  };
  
  // 初始化点赞数和评论
  likes.value = Math.floor(Math.random() * 100) + 50;
  comments.value = [
    "这篇文章写得真好！",
    "学到了很多知识，谢谢分享。",
    "期待更多精彩内容。"
  ];
});

const likeBlog = () => {
  likes.value++;
};

const shareBlog = () => {
  alert("分享功能开发中，敬请期待！");
};

const addComment = () => {
  if (newComment.value.trim()) {
    comments.value.push(newComment.value.trim());
    newComment.value = '';
  }
};
</script>

<style scoped>
.blog-detail {
  padding: 40px 0;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 0 20px;
  background-color: white;
  border-radius: 12px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  padding: 40px;
}

.date {
  color: #999;
  font-size: 0.9rem;
  margin-bottom: 30px;
}

.content {
  color: #333;
  line-height: 1.8;
  margin-bottom: 40px;
}

.content h2 {
  margin-top: 40px;
  margin-bottom: 20px;
  color: #35495e;
}

.content p {
  margin-bottom: 20px;
}

.content ul {
  margin-bottom: 20px;
  padding-left: 20px;
}

.content li {
  margin-bottom: 10px;
}

.content pre {
  background-color: #f0f0f0;
  padding: 15px;
  border-radius: 5px;
  overflow-x: auto;
  margin-bottom: 20px;
}

.blog-actions {
  display: flex;
  gap: 20px;
  margin-bottom: 40px;
}

.like-btn, .share-btn {
  background-color: #667eea;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 25px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.like-btn:hover, .share-btn:hover {
  background-color: #5a6fd8;
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
}

.comments {
  margin-bottom: 40px;
}

.comments h2 {
  margin-bottom: 20px;
  color: #35495e;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
}

.comment-form {
  margin-bottom: 30px;
}

.comment-form textarea {
  width: 100%;
  height: 100px;
  padding: 15px;
  border: 2px solid #e0e7ff;
  border-radius: 8px;
  margin-bottom: 15px;
  font-size: 1rem;
  resize: vertical;
}

.comment-form button {
  background-color: #667eea;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 25px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.comment-form button:hover {
  background-color: #5a6fd8;
  transform: translateY(-2px);
}

.comment-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.comment {
  background-color: #f0f4ff;
  padding: 20px;
  border-radius: 8px;
}

.comment-author {
  font-weight: bold;
  color: #35495e;
  margin-bottom: 10px;
}

.comment-content {
  color: #666;
  line-height: 1.6;
}

.back-home {
  display: inline-block;
  margin-top: 30px;
  color: #667eea;
  text-decoration: none;
  font-weight: bold;
  padding: 12px 24px;
  border: 2px solid #667eea;
  border-radius: 25px;
  transition: all 0.3s ease;
}

.back-home:hover {
  background-color: #667eea;
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(102, 126, 234, 0.3);
}
</style>