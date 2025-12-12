<template>
<div class="card-block">
  <div class="card-title">Добавить задачу</div>
  <div class="task-input">
<button class="add" @click="submit">+</button>
<div class="input-wrap">
<input
        ref="inp"
        v-model="text"
        @keydown.enter.prevent="submit"
        @focus="focused = true"
        @blur="focused = false"
        placeholder="Введите задачу"/>
    <button
      v-show="text && focused"
      class="clear"
      @mousedown.prevent="clear"
      >×</button>

      <div v-if="error" class="error">{{error}}</div>
    </div>
  <button class="add-btn" @click="submit">Добавить задачу</button>
</div>
</div>

</template>


<script>
import { ref, computed } from 'vue';


export default {
  emits: ['add'],
  setup(_, { emit }) {
    const text = ref('');
    const focused = ref(false);
    const inp = ref(null);
    const error = ref('');

    const showClear = computed(() => text.value && focused.value);

    const clear = (e) => {
      text.value = '';
      error.value = '';
      inp.value?.focus();
    };

    const submit = () => {
      if (!text.value.trim()) {
        error.value = 'Пожалуйста, введите название задачи';
        return;
      }
      emit('add', text.value.trim());
      text.value = '';
      error.value = '';
      inp.value?.focus();
    };

    return { text, focused, showClear, submit, clear, inp, error };
  }
};
</script>