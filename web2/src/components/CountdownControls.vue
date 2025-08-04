<template>
  <div class="controls">
    <input
      type="datetime-local"
      :value="inputValue"
      @input="onInput($event.target.value)"
      placeholder="yyyy-mm-dd --:--"
      class="datetime-input"
    />
    <button @click="$emit('startPause')" class="btn start">{{ isCounting ? '暫停' : '開始' }}</button>
    <button @click="$emit('reset')" class="btn reset">重置</button>
  </div>
</template>

<script setup>
const props = defineProps({
  inputValue: String,
  isCounting: Boolean
});
const emit = defineEmits(['update:inputValue', 'startPause', 'reset']);
function onInput(val) {
  emit('update:inputValue', val);
}
</script>

<style scoped>
.controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  margin-bottom: 2rem;
}
.datetime-input {
  padding: 0.5rem 1rem;
  font-size: 1rem;
  border-radius: 4px;
  border: 1px solid #ccc;
  min-width: 220px;
  text-align: center;
}
.btn {
  padding: 0.5rem 1.5rem;
  font-size: 1rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin-left: 0.5rem;
}
.start {
  background: #4caf50;
  color: #fff;
}
.reset {
  background: #f44336;
  color: #fff;
}
</style>

