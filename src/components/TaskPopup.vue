<template>
  <div class="popup-overlay" @click.self="close">
    <div class="popup">
      <div class="popup-header">
        <h3>Изменение задачи</h3>
        <button class="close-x" @click="close">×</button>
      </div>
      <div class="popup-body">
        <div class="input-wrap">
          <input
            v-model="local.text"
            type="text"
            placeholder="Текст задачи, который можно изменить"
          />
        </div>
        <div class="status-list">
          <button
            v-for="(label, key) in available"
            :key="key"
            :class="{ active: local.status === key }"
            @click="setStatus(key)"
          >
            {{ label }}
          </button>
        </div>
      </div>
      <div class="popup-actions">
        <button class="apply" @click="apply">Применить</button>
        <button class="delete" @click="confirmDelete">Удалить задачу</button>

      </div>
    </div>
  </div>
</template>

<script>
import { reactive, computed } from 'vue';

export default {
  props: ['task'],
  emits: ['save', 'delete', 'close'],
  setup(props, { emit }) {
    const local = reactive({ ...props.task });

    const available = computed(() => {
      if (local.status === 'open') return { progress: 'В работу', closed: 'Закрыть' };
      if (local.status === 'progress') return { open: 'Отложить', closed: 'Закрыть' };
      if (local.status === 'closed') return { open: 'Переоткрыть' };
    });

    const setStatus = (s) => {
      if (local.status === 'progress' && s === 'open') local.status = 'open';
      else local.status = s;
    };

    const apply = () => {
  emit('save', { ...local });
  emit('close'); // закрываем попап после применения изменений
};

    const confirmDelete = () => {
      emit('delete', local.id); // сообщаем родителю удалить
      emit('close');            // сразу закрываем попап
    };

    const close = () => emit('close');

    return { local, available, setStatus, apply, confirmDelete, close };
  },
};
</script>
