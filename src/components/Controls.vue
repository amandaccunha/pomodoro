<template>
  <div class="controls">
    <button class="btn start" @click="$emit('start')">Start</button>
    <button class="btn pause" @click="$emit('pause')">Pause</button>
    <button class="btn reset" @click="$emit('reset')">Reset</button>    
  </div>
</template>

<script>
export default {
  name: 'Controls',
  props: ['isRunning']
}
</script>

<style>
button {
  margin-top: 20px;
}
.btn {
  margin: 10px;
  padding: 12px 25px;
  font-size: 1.2rem;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  font-family: 'Lucida Sans', 'Lucida Sans Regular', 'Lucida Grande', 'Lucida Sans Unicode', Geneva, Verdana, sans-serif;
  font-weight: bold;
  transition: transform 0.2s;
}

.btn:hover {
  transform: scale(1.05);
}

.start {
  background: #8fa382;
  color: #fff
}

.pause{
  background: #f4d9ae;
  color: #3e2c1c;
}

.reset {
  background: #a68b6d;
  color: #fff
}
</style>