<template>
  <div class="app">
    <h1>Cozy Pomodoro</h1>

    <Timer :time="time" />

    <Controls
      :isRunning="isRunning"
      @Start="startTimer"
      @Pause="pauseTimer"
      @Reset="resetTimer"
    />  
  </div>  
</template>

<script>
import Timer from './components/Timer.vue'
import Controls from './components/Controls.vue'


export default {
  name: 'App',
  components: { Timer, Controls },
  data() {
    return {
      time: 25 * 60, 
      timer: null,
      isRunning: false
    }
  },
  methods: {
    startTimer() {
      if (!this.isRunning) {
        this.isRunning = true
        this.timer = setInterval(() => {
          if (this.time > 0) {
            this.time--
          } else {
            clearInterval(this.timer)
            this.isRunning = false
            this.playSound()
          }
        }, 1000)
      }
    },
    pauseTimer() {
      clearInterval(this.timer)
      this.isRunning = false
    },
    resetTimer() {
      clearInterval(this.timer)
      this.time = 25 * 60
      this.isRunning = false
    }
  }
}
</script>