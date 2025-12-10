<template>
  <section class="task-table-card">
    <div class="header-row">
      <div class="tasks-title">Задачи</div>
      <div class="status-title">Статус</div>
    </div>

    <div 
      class="task-row" 
      v-for="task in displayed" 
      :key="task.id"
    >
      <div class="task-text">{{ task.text }}</div>

      <span 
        :class="['badge', task.status]" 
        @click="openPopup(task)"
        style="cursor: pointer;"
      >
        {{ labels[task.status] }}
      </span>
    </div>

    <div class="more-wrap" v-if="canToggle">
      <button class="more-btn" @click="toggleShow">
        {{ showAll ? 'Скрыть' : 'Показать ещё' }}
      </button>
    </div>

    <TaskPopup
      v-if="popupTask"
      :task="popupTask"
      @save="onSave"
      @delete="onDelete"
      @close="popupTask = null"
    />
  </section>
</template>

<script>
import { ref, computed, nextTick } from 'vue';
import TaskPopup from './TaskPopup.vue';

export default {
  props: ['tasks'],
  emits: ['updateTask', 'deleteTask'],
  components: { TaskPopup },

  setup(props, { emit }) {
    const popupTask = ref(null);
    const showAll = ref(false);

    const labels = {
      open: 'Открыт',
      progress: 'В работе',
      closed: 'Закрыт'
    };

    const sorted = computed(() => {
      const order = ['open', 'progress', 'closed'];
      return [...props.tasks].sort((a, b) => order.indexOf(a.status) - order.indexOf(b.status));
    });

    const displayed = computed(() => (showAll.value ? sorted.value : sorted.value.slice(0, 5)));
    const canToggle = computed(() => props.tasks.length > 5);

    const toggleShow = async () => {
      showAll.value = !showAll.value;
      if (!showAll.value) {
        await nextTick();
        document.querySelector('.task-table-card').scrollIntoView({ behavior: 'smooth' });
      }
    };

    const openPopup = (task) => {
      popupTask.value = { ...task };
    };

    const onSave = (task) => emit('updateTask', task);
    const onDelete = (id) => emit('deleteTask', id);

    return {
      labels,
      popupTask,
      displayed,
      showAll,
      canToggle,
      toggleShow,
      openPopup,
      onSave,
      onDelete
    };
  }
};
</script>
