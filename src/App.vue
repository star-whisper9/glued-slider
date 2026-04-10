<script setup lang="ts">
import Slider from "./Slider.vue";
</script>

<template>
  <div class="app-container">
    <!-- 组件说明块 -->
    <section class="demo-section intro-section">
      <h1>黏黏滑条</h1>
      <p>
        带“磁力吸附”效果的滑条组件，当滑块接近磁力点时，会有磁吸的手感，自动被吸附并减弱你在当前周围的输入反应，在吸力点停留更稳固，但是你依然可以输入其他值，不是硬性吸附。
      </p>
      <p>我的朋友，它的诞生就是为了恶心所有人！</p>
    </section>

    <!-- 调试模式块 -->
    <section class="demo-section debug-section">
      <h2>调试模式</h2>
      <p class="desc">背景高亮区域为磁吸范围，红线为吸附中心点。</p>
      <div class="slider-wrapper">
        <Slider :min="0" :max="100" :debug="true" :point-count="4" />
      </div>
    </section>

    <!-- 正常模式块 -->
    <section class="demo-section normal-section">
      <h2>生产模式</h2>
      <div class="slider-wrapper shadow-wrapper">
        <Slider :min="0" :max="100" :debug="false" :point-count="4" />
      </div>
    </section>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family:
    system-ui,
    -apple-system,
    sans-serif;
  color: #333;
}

.demo-section {
  margin-bottom: 40px;
  padding: 30px;
  border-radius: 12px;
}

.intro-section {
  background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
  border: 1px solid #bae6fd;
}

.intro-section h1 {
  margin-top: 0;
  color: #0369a1;
  font-size: 28px;
}

.intro-section p {
  color: #0f172a;
  line-height: 1.6;
  margin-bottom: 0;
}

.debug-section {
  background-color: #f8fafc;
  border: 2px dashed #cbd5e1;
}

.normal-section {
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
}

h2 {
  margin-top: 0;
  color: #1e293b;
  font-size: 20px;
}

.desc {
  color: #64748b;
  font-size: 14px;
  margin-bottom: 24px;
}

.slider-wrapper {
  padding: 20px;
  background: #fff;
  border-radius: 8px;
}

.debug-section .slider-wrapper {
  border: 1px solid #e2e8f0;
}

.shadow-wrapper {
  box-shadow: inset 0 2px 4px 0 rgba(0, 0, 0, 0.02);
  background: #f8fafc;
}
</style>
