<template>
<div class="app">
<header class="header">ToDo List SCloud</header>
<main>
  <div class="top-zone">
    <div class="top-blocks">
      <TaskCounters :tasks="tasks" />
      <TaskInput @add="addTask" />
    </div>
  </div>

  <div class="bottom-zone">
    <TaskTable
      :tasks="tasks"
      @updateTask="updateTask"
      @deleteTask="deleteTask"
    />

    <TaskBoard
      :tasks="tasks"
      @updateTask="updateTask"
    />
  </div>
</main>
    </div>
    <footer class="app-footer"></footer>
</template>

<style lang="scss" scoped>
.app-wrapper {
  display: flex;
  flex-direction: column;
  min-height: 100vh; 
}

.content {
  flex: 1; 
  padding-bottom: 80px; 
}

.app-footer {
  height: 100px; 
  border-radius: 24px 24px 0 0;
  background: #999595;;
  box-shadow: 0 -4px 12px rgba(0,0,0,0.05);
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  margin-top: 40px;
}
</style>

<script>
import { reactive, watch } from 'vue';
import TaskCounters from './components/TaskCounters.vue';
import TaskInput from './components/TaskInput.vue';
import TaskTable from './components/TaskTable.vue';
import TaskBoard from './components/TaskBoard.vue';


const STORAGE_KEY = 'scloud_tasks_v1';


export default {
components: { TaskCounters, TaskInput, TaskTable, TaskBoard },
setup() {
const tasks = reactive(JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]'));


watch(tasks, () => localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks)), { deep: true });


const addTask = (text) => {
tasks.push({ id: Date.now(), text, status: 'open' });
};


const updateTask = (updated) => {
const i = tasks.findIndex(t => t.id === updated.id);
tasks[i] = updated;
};


const deleteTask = (id) => {
const i = tasks.findIndex(t => t.id === id);
tasks.splice(i, 1);
};


return { tasks, addTask, updateTask, deleteTask };
}
};
</script>