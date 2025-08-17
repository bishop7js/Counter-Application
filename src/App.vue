<template>
  <div id="app" style="text-align:center; margin-top:50px;">
    <h1>🔢 Counter App</h1>
    <p>Count: {{ count }}</p>

    <input type="number" v-model="count" />

    <br /><br />
    <button @click="count++">+1</button>
    <button @click="reset">Reset</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      count: 0
    };
  },
  methods: {
    reset() {
      this.count = 0;
    }
  }
};
</script>

<style>
button {
  margin: 5px;
  padding: 8px 12px;
  font-size: 16px;
}
</style>
