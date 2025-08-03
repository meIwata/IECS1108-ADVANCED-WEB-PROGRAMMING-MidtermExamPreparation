<template>
  <div class="timer-container">
    <h1>計時器</h1>
    <div class="timer-display">{{ formattedTime }}</div>
    <div class="controls">
      <input
        v-model="targetInput"
        type="datetime-local"
        class="datetime-input"
        :placeholder="'yyyy-mm-dd --:--'"
        @change="onInputChange"
      />
      <button @click="toggleTimer">{{ isCounting ? '暫停' : '開始' }}</button>
      <button @click="resetTimer">重置</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CountdownTimer',
  data() {
    return {
      timer: null,
      isCounting: false,
      targetInput: '',
      targetTime: null,
      remaining: 0,
    };
  },
  computed: {
    formattedTime() {
      const t = this.remaining > 0 ? this.remaining : 0;
      const h = String(Math.floor(t / 3600)).padStart(2, '0');
      const m = String(Math.floor((t % 3600) / 60)).padStart(2, '0');
      const s = String(t % 60).padStart(2, '0');
      return `${h}:${m}:${s}`;
    },
  },
  methods: {
    onInputChange() {
      if (this.targetInput) {
        this.targetTime = new Date(this.targetInput.replace('T', ' '));
      } else {
        this.targetTime = null;
      }
    },
    toggleTimer() {
      if (!this.targetTime) {
        alert('請先設定目標時間');
        return;
      }
      const now = new Date();
      if (this.targetTime <= now) {
        alert('目標時間已經過了，請重新設定');
        return;
      }
      if (!this.isCounting) {
        this.startCountdown();
      } else {
        this.pauseCountdown();
      }
    },
    startCountdown() {
      this.isCounting = true;
      this.updateRemaining();
      this.timer = setInterval(() => {
        this.updateRemaining();
        if (this.remaining <= 0) {
          this.finishCountdown();
        }
      }, 1000);
    },
    pauseCountdown() {
      this.isCounting = false;
      clearInterval(this.timer);
    },
    updateRemaining() {
      if (this.targetTime) {
        const now = new Date();
        this.remaining = Math.max(0, Math.floor((this.targetTime - now) / 1000));
      } else {
        this.remaining = 0;
      }
    },
    finishCountdown() {
      this.pauseCountdown();
      alert('倒數完成！');
    },
    resetTimer() {
      this.pauseCountdown();
      this.targetInput = '';
      this.targetTime = null;
      this.remaining = 0;
    },
  },
  mounted() {
    this.resetTimer();
  },
  beforeUnmount() {
    clearInterval(this.timer);
  },
};
</script>

<style scoped>
.timer-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  background: #f8f9fa;
}

h1 {
  margin-bottom: 32px;
  font-size: 2.5rem;
  letter-spacing: 0.1em;
}

.timer-display {
  font-size: 3rem;
  font-weight: bold;
  margin-bottom: 32px;
  letter-spacing: 0.1em;
}

.controls {
  display: flex;
  gap: 16px;
  align-items: center;
  justify-content: center;
}

.datetime-input {
  padding: 8px 12px;
  font-size: 1rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  text-align: center;
}

button {
  padding: 8px 24px;
  font-size: 1rem;
  border: none;
  border-radius: 4px;
  background: #007bff;
  color: #fff;
  cursor: pointer;
  transition: background 0.2s;
}

button:hover {
  background: #0056b3;
}
</style>

