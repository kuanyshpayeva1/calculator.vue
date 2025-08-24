<template>
  <div class="calculator">
    <div class="display">{{ history }} {{ operator }}</div>
    <div class="display">{{ display }}</div>
    <div class="buttons">
      <button class="btn gray" @click="Delete">C</button>
      <button class="btn gray" @click="tanba">±</button>
      <button class="btn gray" @click="prosent">%</button>
      <button class="btn orange" @click="boly">÷</button>

      <button class="btn" @click="san(7)">7</button>
      <button class="btn" @click="san(8)">8</button>
      <button class="btn" @click="san(9)">9</button>
      <button class="btn orange" @click="kobeity">×</button>

      <button class="btn" @click="san(4)">4</button>
      <button class="btn" @click="san(5)">5</button>
      <button class="btn" @click="san(6)">6</button>
      <button class="btn orange" @click="aly">−</button>

      <button class="btn" @click="san(1)">1</button>
      <button class="btn" @click="san(2)">2</button>
      <button class="btn" @click="san(3)">3</button>
      <button class="btn orange" @click="qosy">+</button>

      <button class="btn zero" @click="san(0)">0</button>
      <button class="btn" @click="nukte">.</button>
      <button class="btn orange" @click="result">=</button>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      display: 0,
      history: "",
      operator: ""
    }
  },
  methods: {
    result() {
      if (this.display == "") {
        return true
      }
      if (this.operator == "+") {
        this.display = parseFloat(this.history) + parseFloat(this.display)
      }
      else if (this.operator == "-") {
        this.display = parseFloat(this.history) - parseFloat(this.display)
      }

      else if (this.operator == "*") {
        this.display = parseFloat(this.history) * parseFloat(this.display)
      }
      else if (this.operator == "/") {
        this.display = parseFloat(this.history) / parseFloat(this.display)
      }
      else if (this.operator == "%") {
        this.display = parseFloat(this.history) % parseFloat(this.display)
      }



      this.history = ""
      this.operator = ""


    },
    nukte() {
      this.display = this.display + "."
    },
    tanba() {
      if (parseFloat(this.display) >= 0) {
        this.display = "-" + this.display
      }
      else {
        this.display = this.display.substring(1);
      }

    },

    prosent() {
      if (this.history == "") {
        this.history = this.display
      }

      this.operator = "%"
      this.display = ""
    },
    boly() {
      if (this.history == "") {
        this.history = this.display
      }
      this.operator = "/"
      this.display = ""

    },
    qosy() {
      if (this.history == "") {
        this.history = this.display
      }
      this.operator = "+"
      this.display = ""
    },
    kobeity() {
      if (this.history == "") {
        this.history = this.display
      }
      this.operator = "*"
      this.display = ""
    },
    aly() {
      if (this.history == "") {
        this.history = this.display
      }
      this.operator = "-"
      this.display = ""
    },
    Delete() {
      // alert("Delete!")
      this.display = 0
      this.history = ""
      this.operator = ""
    },
    san(x) {
      // alert("san basyldy"+ x )
      if (this.display == 0) {
        this.display = x
      }
      else {
        this.display = this.display + String(x)
      }
    }
  }
}
</script>


<style scoped>
.calculator {
  width: 320px;
  margin: 40px auto;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
  background: #222;
  color: #fff;
  font-family: Arial, sans-serif;
}

.display {
  height: 80px;
  padding: 20px;
  font-size: 2rem;
  text-align: right;
  background: #333;
  color: #fff;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
}

.btn {
  padding: 20px;
  font-size: 1.4rem;
  border: 1px solid #333;
  background: #555;
  color: #fff;
  cursor: pointer;
}

.btn:active {
  background: #777;
}

.orange {
  background: #f39c12;
  color: #fff;
}

.gray {
  background: #a5a5a5;
  color: #000;
}

.zero {
  grid-column: span 2;
}
</style>
