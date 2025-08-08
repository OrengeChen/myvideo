<!-- src/App.vue -->
<template>
  <div class="container">
    <h1>井冈山之行</h1>

    <div class="video-section">
      <h2>宣传片</h2>
      <video controls autoplay muted width="800">
        <source src="/videos/宣传.mp4" type="video/mp4" />
        您的浏览器不支持 video 标签。
      </video>
    </div>

    <div class="video-section">
      <h2>炮塔实录</h2>
      <video controls autoplay muted width="800">
        <source src="/videos/炮塔.mp4" type="video/mp4" />
        您的浏览器不支持 video 标签。
      </video>
    </div>
  </div>
</template>

<script setup>
</script>

<style>
.container {
  text-align: center;
  padding: 2rem;
}
.video-section {
  margin-bottom: 3rem;
}
video {
  border: 2px solid #ccc;
  border-radius: 8px;
  margin-top: 1rem;
}
</style>
