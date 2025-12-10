<template>
  <section class="board">
    <div class="col" v-for="col in columns" :key="col.key">
      <h4>{{ col.label }}</h4>

      <div
        class="col-body"
        @dragover.prevent="onDragOver"
        @dragleave="onDragLeave"
        @drop="onDrop($event, col.key)"
      >
        <div
          class="card"
          v-for="task in tasks.filter(t => t.status === col.key)"
          :key="task.id"
          draggable="true"
          @dragstart="onDrag($event, task)"
        >
          {{ task.text }}
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  props: ["tasks"],
  emits: ["updateTask"],

  data() {
    return {
      dragTask: null
    };
  },

  computed: {
    columns() {
      return [
        { key: "open", label: "Открыто" },
        { key: "progress", label: "В работе" },
        { key: "closed", label: "Закрыто" }
      ];
    }
  },

  methods: {
    onDrag(event, task) {
      this.dragTask = task;
    },

    onDragOver(event) {
      event.currentTarget.classList.add("dragover");
    },

    onDragLeave(event) {
      event.currentTarget.classList.remove("dragover");
    },

    onDrop(event, status) {
      event.currentTarget.classList.remove("dragover");
      if (!this.dragTask) return;

      this.$emit("updateTask", { ...this.dragTask, status });
      this.dragTask = null;
    }
  }
};
</script>
