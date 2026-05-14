<template>
  <main class="calculator-container">
    <div class="calculator-card">
      <form class="date-form" @submit.prevent="calculateAge">
        <div class="input-group" :class="{ error: errors.day }">
          <label for="day">DAY</label>
          <input type="text" id="day" v-model="inputs.day" placeholder="DD" />
          <span class="error-msg" v-if="errors.day">{{ errors.day }}</span>
        </div>
        <div class="input-group" :class="{ error: errors.month }">
          <label for="month">MONTH</label>
          <input type="text" id="month" v-model="inputs.month" placeholder="MM" />
          <span class="error-msg" v-if="errors.month">{{ errors.month }}</span>
        </div>
        <div class="input-group" :class="{ error: errors.year }">
          <label for="year">YEAR</label>
          <input type="text" id="year" v-model="inputs.year" placeholder="YYYY" />
          <span class="error-msg" v-if="errors.year">{{ errors.year }}</span>
        </div>
      </form>

      <div class="divider">
        <hr />
        <button class="submit-btn" @click="calculateAge" aria-label="Calculate age">
          <img src="./assets/images/icon-arrow.svg" alt="" />
        </button>
      </div>

      <div class="results">
        <p><span class="highlight">{{ result.year !== null ? result.year : '--' }}</span> years</p>
        <p><span class="highlight">{{ result.month !== null ? result.month : '--' }}</span> months</p>
        <p><span class="highlight">{{ result.day !== null ? result.day : '--' }}</span> days</p>
      </div>
    </div>
  </main>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      inputs: {
        day: '',
        month: '',
        year: ''
      },
      errors: {
        day: null,
        month: null,
        year: null
      },
      result: {
        day: null,
        month: null,
        year: null
      }
    }
  },
  methods: {
    validate() {
      this.errors = { day: null, month: null, year: null };
      let isValid = true;
      const currentDate = new Date();
      const currentYear = currentDate.getFullYear();

      const d = parseInt(this.inputs.day, 10);
      const m = parseInt(this.inputs.month, 10);
      const y = parseInt(this.inputs.year, 10);

      if (!this.inputs.day) { this.errors.day = 'This field is required'; isValid = false; }
      if (!this.inputs.month) { this.errors.month = 'This field is required'; isValid = false; }
      if (!this.inputs.year) { this.errors.year = 'This field is required'; isValid = false; }

      if (!isValid) return false;

      if (isNaN(d) || d < 1 || d > 31) { this.errors.day = 'Must be a valid day'; isValid = false; }
      if (isNaN(m) || m < 1 || m > 12) { this.errors.month = 'Must be a valid month'; isValid = false; }
      if (isNaN(y) || y < 100 || y > currentYear) { this.errors.year = y > currentYear ? 'Must be in the past' : 'Must be a valid year'; isValid = false; }

      if (!isValid) return false;

      const daysInMonth = new Date(y, m, 0).getDate();
      if (d > daysInMonth) {
        this.errors.day = 'Must be a valid date';
        isValid = false;
      }

      const inputDate = new Date(y, m - 1, d);
      if (inputDate > currentDate) {
        this.errors.year = 'Must be in the past';
        isValid = false;
      }

      return isValid;
    },
    calculateAge() {
      if (!this.validate()) {
        this.result = { day: null, month: null, year: null };
        return;
      }

      const d = parseInt(this.inputs.day, 10);
      const m = parseInt(this.inputs.month, 10);
      const y = parseInt(this.inputs.year, 10);

      const currentDate = new Date();
      const cd = currentDate.getDate();
      const cm = currentDate.getMonth() + 1;
      const cy = currentDate.getFullYear();

      let diff_y = cy - y;
      let diff_m = cm - m;
      let diff_d = cd - d;

      if (diff_d < 0) {
        diff_m -= 1;
        const daysInPrevMonth = new Date(cy, cm - 1, 0).getDate();
        diff_d += daysInPrevMonth;
      }
      if (diff_m < 0) {
        diff_y -= 1;
        diff_m += 12;
      }

      this.result.year = diff_y;
      this.result.month = diff_m;
      this.result.day = diff_d;
    }
  }
}
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
body {
  background-color: hsl(0, 0%, 94%);
  font-family: 'Poppins', sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
.calculator-container {
  padding: 1rem;
  width: 100%;
  display: flex;
  justify-content: center;
}
.calculator-card {
  background: hsl(0, 100%, 100%);
  border-radius: 1.5rem;
  border-bottom-right-radius: 6rem;
  padding: 3rem;
  width: 100%;
  max-width: 840px;
  margin: 0 auto;
}
.date-form {
  display: flex;
  gap: 2rem;
  margin-bottom: 2rem;
  width: 100%;
}
.input-group {
  display: flex;
  flex-direction: column;
  flex: 1;
  max-width: 140px;
}
.input-group label {
  color: hsl(0, 1%, 44%);
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.15rem;
  margin-bottom: 0.5rem;
}
.input-group input {
  width: 100%;
  padding: 0.75rem 1rem;
  font-size: 2rem;
  font-weight: 700;
  font-family: 'Poppins', sans-serif;
  border: 1px solid hsl(0, 0%, 86%);
  border-radius: 0.5rem;
  color: hsl(0, 0%, 10%);
  outline: none;
  cursor: pointer;
}
.input-group input:focus {
  border-color: hsl(259, 100%, 65%);
}
.input-group.error label {
  color: hsl(0, 100%, 67%);
}
.input-group.error input {
  border-color: hsl(0, 100%, 67%);
}
.error-msg {
  color: hsl(0, 100%, 67%);
  font-size: 0.75rem;
  font-style: italic;
  margin-top: 0.5rem;
}
.divider {
  position: relative;
  display: flex;
  align-items: center;
  margin: 2rem 0;
}
.divider hr {
  flex-grow: 1;
  border: none;
  border-top: 1px solid hsl(0, 0%, 86%);
}
.submit-btn {
  background-color: hsl(259, 100%, 65%);
  border: none;
  border-radius: 50%;
  width: 6rem;
  height: 6rem;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: pointer;
  transition: background-color 0.2s;
  flex-shrink: 0;
}
.submit-btn:hover {
  background-color: hsl(0, 0%, 10%);
}
.submit-btn img {
  width: 44px;
}
.results {
  font-size: clamp(3rem, 8vw, 5.5rem);
  font-weight: 800;
  font-style: italic;
  line-height: 1.1;
  color: hsl(0, 0%, 10%);
}
.results p {
  margin: 0;
  display: flex;
  flex-wrap: wrap;
  column-gap: 0.5rem;
}
.highlight {
  color: hsl(259, 100%, 65%);
}

@media (max-width: 768px) {
  .calculator-card {
    padding: 2.5rem 1.5rem;
    border-bottom-right-radius: 4rem;
  }
  .date-form {
    gap: 1rem;
  }
  .input-group label {
    font-size: 0.75rem;
    letter-spacing: 0.1rem;
  }
  .input-group input {
    font-size: 1.25rem;
    padding: 0.75rem 0.5rem;
  }
  .divider {
    justify-content: center;
    margin: 3.5rem 0;
  }
  .divider hr {
    position: absolute;
    width: 100%;
    z-index: 1;
  }
  .submit-btn {
    width: 4rem;
    height: 4rem;
    z-index: 2;
  }
  .submit-btn img {
    width: 24px;
  }
}
@media (max-width: 400px) {
  .input-group input {
    padding: 0.5rem;
    font-size: 1rem;
  }
  .calculator-card {
    padding: 2rem 1rem;
  }
}
</style>
