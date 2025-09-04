<template>
  <div class="timer">
    {{ minutes }} : {{ seconds }}
  </div>
</template>

<script>
export default {
  name: 'Timer',
  props: ['time'],
  computed: {
    minutes() {
      return String(Math.floor(this.time / 60)).padStart(2, '0')
    },
    seconds() {
      return String(this.time % 60).padStart(2, '0')
    }
  }
}
</script>

<style>
.timer {
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;

  background: #fff8ef;
  border: 3px solid #8b7765;
  border-radius: 12px;
  box-shadow: 3px 3px 0 #8b7765;
}
</style>