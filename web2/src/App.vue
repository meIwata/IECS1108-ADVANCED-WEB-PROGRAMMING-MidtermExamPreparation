<template>
  <div class="container">
    <h1>計時器</h1>
    <CountdownDisplay :time="displayTime" />
    <CountdownControls
      :inputValue="inputValue"
      :isCounting="isCounting"
      @update:inputValue="onInputValue"
      @startPause="onStartPause"
      @reset="onReset"
    />
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue';
import CountdownDisplay from './components/CountdownDisplay.vue';
import CountdownControls from './components/CountdownControls.vue';

const inputValue = ref('');
const isCounting = ref(false);
const targetTime = ref(null);
const remain = ref(0);
let timer = null;

const displayTime = computed(() => remain.value);

function onInputValue(val) {
  inputValue.value = val;
}

function onStartPause() {
  if (!isCounting.value) {
    if (!inputValue.value) {
      window.alert('請先設定目標時間');
      return;
    }
    const t = new Date(inputValue.value.replace('T', ' '));
    if (isNaN(t.getTime())) {
      window.alert('請輸入正確的日期時間格式');
      return;
    }
    const now = new Date();
    if (t <= now) {
      window.alert('目標時間已經過了，請重新設定');
      return;
    }
    targetTime.value = t;
    remain.value = Math.floor((t - now) / 1000);
    startTimer();
    isCounting.value = true;
  } else {
    stopTimer();
    isCounting.value = false;
  }
}

function onReset() {
  stopTimer();
  isCounting.value = false;
  remain.value = 0;
  inputValue.value = '';
  targetTime.value = null;
}

function startTimer() {
  stopTimer();
  timer = setInterval(() => {
    const now = new Date();
    if (targetTime.value) {
      remain.value = Math.max(0, Math.floor((targetTime.value - now) / 1000));
      if (remain.value <= 0) {
        stopTimer();
        isCounting.value = false;
        window.alert('倒數完成！');
      }
    }
  }, 1000);
}

function stopTimer() {
  if (timer) {
    clearInterval(timer);
    timer = null;
  }
}

onUnmounted(stopTimer);
</script>

<style scoped>
.container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  background: #f7f7f7;
}
h1 {
  margin-bottom: 2rem;
  font-size: 2.5rem;
  letter-spacing: 0.1em;
}
</style>

