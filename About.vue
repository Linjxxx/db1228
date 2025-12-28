<template>
  <div class="about">
    <div class="container">
      <!-- 个人基本信息 -->
      <section class="profile-section">
        <h1>关于我</h1>
        <div class="profile">
          <div class="avatar">
            <img src="/images/avatar.jpg" alt="林健炫" />
          </div>
          <div class="info">
            <h2>林健炫</h2>
            <p>19岁 | 大学生</p>
            <p>📍 来自广东惠州</p>
            <p>💻 热爱编程，喜欢分享知识和记录生活</p>
          </div>
        </div>
      </section>
      
      <!-- 详细介绍 -->
      <section class="intro-section">
        <h2>自我介绍</h2>
        <p>大家好，我是林健炫，一名19岁的大学生，来自美丽的广东惠州。</p>
        <p>我对计算机科学有着浓厚的兴趣，尤其专注于前端开发领域。通过这个博客平台，我希望能够记录自己的学习心得、分享技术知识，同时也记录生活中的点滴感悟。</p>
        <p>在编程学习的道路上，我不断探索和实践，希望能够通过技术创造有价值的产品，同时也期待与更多志同道合的朋友交流学习，共同成长进步！</p>
      </section>
      
      <!-- 兴趣爱好 -->
      <section class="hobbies-section">
        <h2>兴趣爱好</h2>
        <div class="hobby-list">
          <div class="hobby-item">🎮 游戏</div>
          <div class="hobby-item">📚 阅读</div>
          <div class="hobby-item">🎵 音乐</div>
          <div class="hobby-item">💻 编程</div>
          <div class="hobby-item">🎨 设计</div>
        </div>
      </section>
      
      <!-- 喜欢的游戏 -->
      <section class="games-section">
        <h2>我喜欢的游戏</h2>
        <div class="game-list">
          <div class="game-item">
            <span>王者荣耀</span>
            <button class="game-btn" @click="openLink('https://pvp.qq.com/')">🎮 了解</button>
          </div>
          <div class="game-item">
            <span>和平精英</span>
            <button class="game-btn" @click="openLink('https://gp.qq.com/')">🎮 了解</button>
          </div>
        </div>
      </section>
      
      <!-- 喜欢的音乐 -->
      <section class="music-section">
        <h2>我喜欢的音乐</h2>
        <div class="music-list">
          <div class="music-item">
            <span>《兰亭序》- 周杰伦</span>
            <button class="music-btn" @click="openLink('https://www.kugou.com/mixsong/j2segfd.html?fromsearch=%E5%85%B0%E4%BA%AD%E5%BA%8F')">🎵 播放</button>
          </div>
          <div class="music-item">
            <span>《我怀念的》- 孙燕姿</span>
            <button class="music-btn" @click="openLink('https://www.kugou.com/mixsong/j7cwt65.html?fromsearch=%E6%88%91%E6%80%80%E5%BF%B5%E7%9A%84')">🎵 播放</button>
          </div>
          <div class="music-item">
            <span>《至少还有你》- 林忆莲</span>
            <button class="music-btn" @click="openLink('https://www.kugou.com/mixsong/j44hw65.html?fromsearch=%E8%87%B3%E5%B0%91%E8%BF%98%E6%9C%89%E4%BD%A0')">🎵 播放</button>
          </div>
        </div>
      </section>
      
      <!-- 技能展示 -->
      <section class="skills-section">
        <h2>技能</h2>
        <div class="skill-list">
          <div class="skill-item">HTML5</div>
          <div class="skill-item">CSS3</div>
          <div class="skill-item">JavaScript</div>
          <div class="skill-item">Vue3</div>
          <div class="skill-item">React</div>
          <div class="skill-item">Node.js</div>
        </div>
      </section>
      
      <!-- 联系方式 -->
      <section class="contact-section">
        <h2>联系我</h2>
        <div class="contact-list">
          <button class="contact-btn" @click="openLink('mailto:139****2394@163.com')">📧 邮箱</button>
          <button class="contact-btn" @click="openLink('tencent://message/?uin=217****7401')">🐧 QQ</button>
          <button class="contact-btn" @click="openWechat">💬 微信</button>
          <button class="contact-btn" @click="openLink('tel:139****2394')">📱 电话</button>
        </div>
      </section>
      
      <!-- 返回首页 -->
      <div class="back-section">
        <router-link to="/" class="back-home">返回首页</router-link>
      </div>
    </div>
  </div>
</template>

<script setup>
// 打开链接的方法
const openLink = (url) => {
  window.open(url, '_blank');
};

// 打开微信的方法
const openWechat = () => {
  // 微信协议可能需要特定环境支持
  alert('请手动打开微信并搜索: 139****2394');
};
</script>

<style scoped>
.about {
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

/* 个人基本信息 */
.profile-section {
  margin-bottom: 40px;
}

.profile-section h1 {
  text-align: center;
  color: #35495e;
  margin-bottom: 30px;
  font-size: 2.5rem;
}

.profile {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 40px;
  flex-wrap: wrap;
}

.avatar img {
  width: 180px;
  height: 180px;
  border-radius: 50%;
  object-fit: cover;
  border: 5px solid #667eea;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
}

.info h2 {
  margin-bottom: 15px;
  color: #35495e;
  font-size: 2rem;
}

.info p {
  color: #666;
  margin-bottom: 12px;
  font-size: 1.1rem;
  line-height: 1.6;
}

/* 通用区块样式 */
.intro-section, .hobbies-section, .games-section, 
.music-section, .skills-section, .contact-section {
  margin-bottom: 45px;
  padding: 25px;
  background-color: #fafbff;
  border-radius: 10px;
}

/* 区块标题 */
.intro-section h2, .hobbies-section h2, .games-section h2,
.music-section h2, .skills-section h2, .contact-section h2 {
  margin-bottom: 20px;
  color: #35495e;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
  font-size: 1.5rem;
}

/* 自我介绍 */
.intro-section p {
  color: #666;
  line-height: 1.8;
  margin-bottom: 15px;
}

/* 兴趣爱好 */
.hobby-list, .skill-list {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
}

.hobby-item, .skill-item {
  background-color: #667eea;
  color: white;
  padding: 12px 24px;
  border-radius: 25px;
  font-size: 1rem;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  cursor: default;
}

.hobby-item:hover, .skill-item:hover {
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
}

/* 游戏列表 */
.game-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.game-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 18px;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.game-item:hover {
  background-color: #f0f4ff;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.game-btn {
  background-color: #667eea;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.3s ease;
}

.game-btn:hover {
  background-color: #5a6fd8;
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(102, 126, 234, 0.3);
}

/* 音乐列表 */
.music-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.music-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 18px;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.music-item:hover {
  background-color: #f0f4ff;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.music-btn {
  background-color: #667eea;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.3s ease;
}

.music-btn:hover {
  background-color: #5a6fd8;
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(102, 126, 234, 0.3);
}

/* 联系方式 */
.contact-list {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  justify-content: center;
}

.contact-btn {
  background-color: #764ba2;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: all 0.3s ease;
}

.contact-btn:hover {
  background-color: #6a4091;
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(118, 75, 162, 0.4);
}

/* 返回首页 */
.back-section {
  text-align: center;
  margin-top: 30px;
}

.back-home {
  display: inline-block;
  color: #667eea;
  text-decoration: none;
  font-weight: bold;
  padding: 12px 28px;
  border: 2px solid #667eea;
  border-radius: 25px;
  transition: all 0.3s ease;
  font-size: 1.1rem;
}

.back-home:hover {
  background-color: #667eea;
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(102, 126, 234, 0.3);
}
</style>