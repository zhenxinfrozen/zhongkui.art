<template>
  <div class="container">
    <header>
      <h1>钟馗艺术 zhongkui.art</h1>
      <p class="subtitle">Zhongkui Art - 现代与传说的融合</p>
    </header>
    <main>
      <section class="intro">
        <h2>项目起源</h2>
        <p>
          看到游科的《黑神话：钟馗》宣传片，正好在调试 Cloudflare R2，顺手注册了 zhongkui.art 域名。梦想有一天钟馗 IP 能火，本站能成为美术设定收集与交流的开源平台。
        </p>
      </section>
      <section class="background">
        <h2>钟馗简介</h2>
        <p>
          钟馗，中国古代传说中的捉鬼大神，象征正气与守护。自唐代以来，钟馗形象广泛出现在民间艺术、年画、戏曲等领域，被视为驱邪避灾的守护神。
        </p>
      </section>
      <section class="gallery">
        <h2>美术设定展示</h2>
        <div class="gallery-list">
          <figure>
            <img src="/img/zhongkui-wp-01.png" alt="钟馗壁纸1" />
            <figcaption>钟馗壁纸1</figcaption>
          </figure>
          <figure>
            <img src="/img/zhongkui-wp-02.jpg" alt="钟馗壁纸2" />
            <figcaption>钟馗壁纸2</figcaption>
          </figure>
          <figure>
            <img src="/img/zhongkui-wp-03.jpg" alt="钟馗壁纸3" />
            <figcaption>钟馗壁纸3</figcaption>
          </figure>
          <figure>
            <img src="/img/zhongkui-wp-04.jpg" alt="钟馗壁纸4" />
            <figcaption>钟馗壁纸4</figcaption>
          </figure>
        </div>
      </section>
      <section class="open-source">
        <h2>开源与部署</h2>
        <p>
          本站源码已开源，欢迎美术、开发者和钟馗文化爱好者参与共建。项目支持一键部署到 GitHub Pages，欢迎 star & fork。
        </p>
        <ul class="links">
          <li>开源地址：<a href="https://github.com/zhenxinfrozen/zhongkui.art" target="_blank">https://github.com/zhenxinfrozen/zhongkui.art</a></li>
          <li>开发者网站：<a href="http://rzx.me" target="_blank">颓废动画人 rzx.me</a></li>
        </ul>
      </section>
    </main>
    <footer>
      <small>© 2025 Zhongkui Art. All rights reserved. | <a href="https://github.com/zhenxinfrozen/zhongkui.art" target="_blank">GitHub</a></small>
    </footer>
  </div>
</template>

<script setup>
// 这里可以添加后续交互逻辑
</script>

<style scoped>
.container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #232526 0%, #414345 100%);
  color: #fff;
  font-family: 'Noto Serif SC', serif;
}
header {
  padding: 2rem 0 1rem 0;
  text-align: center;
}
.subtitle {
  color: #e0b873;
  font-size: 1.2rem;
  margin-top: 0.5rem;
}
main {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
}
.intro, .background, .open-source {
  background: rgba(255,255,255,0.08);
  border-radius: 1rem;
  padding: 2rem;
  max-width: 600px;
  box-shadow: 0 4px 24px rgba(0,0,0,0.2);
  margin-bottom: 1rem;
}
.gallery {
  max-width: 900px;
  width: 100%;
  margin: 0 auto 1rem auto;
}
/* 图集采用原始比例自适应排版 */
.gallery-list {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem;
  justify-content: center;
  align-items: flex-start;
}
.gallery-list figure {
  margin: 0;
  padding: 0;
  background: rgba(255,255,255,0.04);
  border-radius: 0.5rem;
  box-shadow: 0 2px 8px rgba(0,0,0,0.10);
  overflow: hidden;
  text-align: center;
  max-width: 320px;
}
.gallery-list img {
  width: 100%;
  height: auto;
  display: block;
  border-radius: 0.5rem 0.5rem 0 0;
  background: #fff;
}
.gallery-list figcaption {
  color: #e0b873;
  font-size: 1rem;
  padding: 0.5rem 0 0.7rem 0;
}
.links {
  margin-top: 1rem;
  padding-left: 1.2rem;
  color: #e0b873;
  font-size: 1rem;
}
.links a {
  color: #e0b873;
  word-break: break-all;
}
footer {
  text-align: center;
  padding: 1rem 0;
  color: #aaa;
}
a {
  color: #e0b873;
  text-decoration: underline;
}
</style>
