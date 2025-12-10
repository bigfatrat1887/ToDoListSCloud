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
placeholder="Введите задачу"
/>
<button v-if="showClear" class="clear" @click="clear">×</button>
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


const showClear = computed(() => text.value && focused.value);


const clear = () => {
text.value = '';
inp.value?.focus();
};


const submit = () => {
if (!text.value.trim()) return;
emit('add', text.value.trim());
text.value = '';
};


return { text, focused, showClear, submit, clear, inp };
}
};
</script>