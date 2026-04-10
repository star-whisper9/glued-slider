<template>
  <div class="slider-container" ref="containerRef">
    <div
      class="slider-track"
      @mousedown="onTrackMouseDown"
      @touchstart.prevent="onTrackTouchStart"
    >
      <!-- 调试模式：显示磁吸区域与中心点 -->
      <template v-if="debug">
        <div
          v-for="(zone, index) in magneticZones"
          :key="'zone-' + index"
          class="magnetic-zone"
          :style="{
            left: `${((zone.center - zone.radius - min) / (max - min)) * 100}%`,
            width: `${((zone.radius * 2) / (max - min)) * 100}%`,
          }"
        ></div>
        <div
          v-for="(zone, index) in magneticZones"
          :key="'center-' + index"
          class="magnetic-center"
          :style="{
            left: `${((zone.center - min) / (max - min)) * 100}%`,
          }"
        ></div>
      </template>

      <!-- 滑块手柄 -->
      <div
        class="slider-thumb"
        :class="{ dragging: isDragging }"
        :style="{ left: `${thumbPosition}%` }"
        @mousedown.stop="onThumbMouseDown"
        @touchstart.stop="onThumbTouchStart"
      >
        <span class="thumb-value">{{ Math.round(currentValue) }}</span>
      </div>
    </div>

    <!-- 调试面板 -->
    <div v-if="debug" class="debug-panel">
      <h4>调试模式</h4>
      <p><strong>当前值：</strong> {{ currentValue.toFixed(2) }}</p>
      <p><strong>原始输入值：</strong> {{ rawValue.toFixed(2) }}</p>
      <p><strong>磁力点数量：</strong> {{ pointCount }}</p>
      <ul>
        <li v-for="(zone, index) in magneticZones" :key="index">
          点 {{ index + 1 }} ➜ 中心: {{ zone.center.toFixed(1) }} | 吸引范围:
          {{ (zone.center - zone.radius).toFixed(1) }} 至
          {{ (zone.center + zone.radius).toFixed(1) }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, watch } from "vue";

const props = defineProps({
  min: { type: Number, default: 0 },
  max: { type: Number, default: 100 },
  pointCount: { type: Number, default: 3 },
  debug: { type: Boolean, default: false },
});

const emit = defineEmits(["update:modelValue"]);

// 组件状态
const containerRef = ref<HTMLElement | null>(null);
const rawValue = ref((props.max + props.min) / 2);
const currentValue = ref(rawValue.value);
const isDragging = ref(false);

interface MagneticZone {
  center: number;
  radius: number;
}
const magneticZones = ref<MagneticZone[]>([]);

// 随机生成互不重叠的磁力点
const initZones = () => {
  const zones: MagneticZone[] = [];
  const range = props.max - props.min;

  // 问题 3 (A策略): 校验数量是否过多，如果超过理论极限给出警告
  const minRequiredRadiusRatio = 0.05;
  if (props.pointCount * minRequiredRadiusRatio * 2 > 1) {
    console.warn(
      `[Slider] 警告：pointCount (${props.pointCount}) 过多，无法满足最小 5% 互不重叠半径要求，半径将被强制压缩。`,
    );
  }

  // 问题 1 (B策略): 均分区间随机，确保点散布均匀且天然有序
  const interval = range / props.pointCount;
  const centers = [];
  for (let i = 0; i < props.pointCount; i++) {
    const intervalMin = props.min + i * interval;
    const intervalMax = props.min + (i + 1) * interval;
    // 在对应的均分区间内部随机产生一个中心点
    centers.push(intervalMin + Math.random() * (intervalMax - intervalMin));
  }

  // 2. 为每个中心点分配半径，并限制以防重叠
  for (let i = 0; i < centers.length; i++) {
    const center = centers[i];
    // 期望的随机半径：总长的 5%~15%
    let radius = range * (0.05 + Math.random() * 0.1);

    // 计算允许的最大半径限制
    let maxRadiusAllowed = range;

    // 与左侧点的距离限制
    if (i > 0) {
      const prevCenter = centers[i - 1];
      const distToPrev = center - prevCenter;
      maxRadiusAllowed = Math.min(maxRadiusAllowed, distToPrev / 2);
    }
    // 与右侧点的距离限制
    if (i < centers.length - 1) {
      const nextCenter = centers[i + 1];
      const distToNext = nextCenter - center;
      maxRadiusAllowed = Math.min(maxRadiusAllowed, distToNext / 2);
    }

    // 问题 2 (B策略): 增加与整个滑轨边界的距离约束，防止超出两端边界
    maxRadiusAllowed = Math.min(
      maxRadiusAllowed,
      center - props.min,
      props.max - center,
    );

    // 实际半径取期望与限制中的较小值
    radius = Math.min(radius, maxRadiusAllowed);
    zones.push({ center, radius });
  }

  magneticZones.value = zones;
};

watch(() => props.pointCount, initZones);

// 核心吸附算法：映射原始值到显示值
const calculateValue = (raw: number) => {
  // 仅在属于任意一个吸附范围内时进行位置干预
  const activeZone = magneticZones.value.find(
    (z) => Math.abs(raw - z.center) <= z.radius,
  );

  if (activeZone) {
    const distance = raw - activeZone.center;
    const normalizedDist = distance / activeZone.radius;
    // 使用3次方作为吸附阻尼。当非常靠近中心时，结果趋近于0移动（非常牢固），
    // 稍微向外拉动时，由于三次方增长，用户即使很小心也能改变选值（满足"精细操作可突破"）。
    return activeZone.center + activeZone.radius * Math.pow(normalizedDist, 3);
  }

  return raw;
};

// 工具方法：触点转原始数值
const getValueFromMouseX = (clientX: number) => {
  if (!containerRef.value) return props.min;
  const rect = containerRef.value.getBoundingClientRect();
  const percentage = Math.max(
    0,
    Math.min(1, (clientX - rect.left) / rect.width),
  );
  return props.min + percentage * (props.max - props.min);
};

const updateValueFromEvent = (clientX: number) => {
  const raw = getValueFromMouseX(clientX);
  rawValue.value = raw;
  currentValue.value = calculateValue(raw);
  emit("update:modelValue", currentValue.value);
};

// 各事件处理器
const onDrag = (e: MouseEvent | TouchEvent) => {
  if (!isDragging.value) return;
  const clientX = "touches" in e ? e.touches[0].clientX : e.clientX;
  updateValueFromEvent(clientX);
};

const stopDrag = () => {
  isDragging.value = false;
  document.removeEventListener("mousemove", onDrag);
  document.removeEventListener("touchmove", onDrag);
  document.removeEventListener("mouseup", stopDrag);
  document.removeEventListener("touchend", stopDrag);
};

const startDrag = (clientX: number) => {
  isDragging.value = true;
  updateValueFromEvent(clientX);
  document.addEventListener("mousemove", onDrag);
  document.addEventListener("touchmove", onDrag, { passive: false });
  document.addEventListener("mouseup", stopDrag);
  document.addEventListener("touchend", stopDrag);
};

const onTrackMouseDown = (e: MouseEvent) => startDrag(e.clientX);
const onTrackTouchStart = (e: TouchEvent) => startDrag(e.touches[0].clientX);
const onThumbMouseDown = (e: MouseEvent) => startDrag(e.clientX);
const onThumbTouchStart = (e: TouchEvent) => startDrag(e.touches[0].clientX);

const thumbPosition = computed(() => {
  return ((currentValue.value - props.min) / (props.max - props.min)) * 100;
});

onMounted(initZones);
onUnmounted(stopDrag);
</script>

<style scoped>
.slider-container {
  width: 100%;
  padding: 30px 10px;
  user-select: none;
  box-sizing: border-box;
}

.slider-track {
  position: relative;
  width: 100%;
  height: 10px;
  background: #e2e8f0;
  border-radius: 5px;
  cursor: pointer;
  box-shadow: inset 0 1px 3px rgba(0, 0, 0, 0.1);
}

.magnetic-zone {
  position: absolute;
  height: 100%;
  /* 从两边到中心渐变的渐变色来表征距离越远吸力越小的特征 */
  background: linear-gradient(
    90deg,
    transparent 0%,
    rgba(99, 179, 237, 0.7) 50%,
    transparent 100%
  );
  border-radius: 4px;
  pointer-events: none;
}

.magnetic-center {
  position: absolute;
  width: 4px;
  height: 18px;
  top: -4px;
  background: #3182ce;
  pointer-events: none;
  transform: translateX(-50%);
  border-radius: 2px;
}

.slider-thumb {
  position: absolute;
  top: 50%;
  width: 24px;
  height: 24px;
  background: #ffffff;
  border: 3px solid #3182ce;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  cursor: grab;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  transition:
    box-shadow 0.2s,
    transform 0.1s;
  z-index: 2;
}

.slider-thumb:active,
.slider-thumb.dragging {
  cursor: grabbing;
  transform: translate(-50%, -50%) scale(1.1);
  box-shadow: 0 0 0 6px rgba(49, 130, 206, 0.2);
}

.thumb-value {
  position: absolute;
  top: -30px;
  background: #2d3748;
  color: white;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: bold;
  pointer-events: none;
}
.thumb-value::after {
  content: "";
  position: absolute;
  bottom: -4px;
  left: 50%;
  transform: translateX(-50%);
  border-width: 4px 4px 0;
  border-style: solid;
  border-color: #2d3748 transparent transparent transparent;
}

.debug-panel {
  margin-top: 30px;
  padding: 15px;
  background: #f7fafc;
  border: 1px dashed #a0aec0;
  border-radius: 8px;
  font-family: inherit;
  font-size: 14px;
  color: #4a5568;
}

.debug-panel h4 {
  margin: 0 0 10px 0;
  color: #1a202c;
  font-size: 16px;
}

.debug-panel p {
  margin: 6px 0;
}

.debug-panel ul {
  margin: 10px 0 0 0;
  padding-left: 20px;
}
.debug-panel li {
  margin-bottom: 4px;
}
</style>
