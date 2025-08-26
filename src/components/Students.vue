<template>
  <section>
    <h2>Students</h2>
    <ul>
      <li v-for="(n, idx) in names" :key="'n-' + idx">{{ n }}</li>
    </ul>

    <div style="margin: 12px 0;">
      <button @click="showList = !showList">
        {{ showList ? "Hide" : "Show" }} Detailed List
      </button>
    </div>

    <ul v-if="showList">
      <li
        v-for="(s, idx) in students"
        :key="'s-' + idx"
        :class="{ highlight: s.score >= 90 }"
      >
        {{ s.name }} — Score: {{ s.score }}
      </li>
    </ul>

    <p>Passing Students: {{ passingCount }}</p>
  </section>
</template>

<script>
export default {
  name: "Students",
  data() {
    return {
      names: ["Nicole", "Chate", "Justine", "Lenny"],
      showList: true,
      students: [
        { name: "Nicole", score: 95 },
        { name: "Chate", score: 100 },
        { name: "Justine", score: 80 },
        { name: "Lenny", score: 85 },
      ],
    };
  },
  computed: {
    passingCount() {
      return this.students.filter((s) => s.score >= 70).length;
    },
  },
};
</script>

<style>
.highlight {
  color: green;
  font-weight: bold;
}
</style>
