<template>
<div class="card-block">
  <div class="card-title">Текущие задачи</div>
  <div class="counters">
    <div class="counter open">
      <div class="icon">ⓘ</div>
      <div class="title">Открыто -</div>
      <div class="count">{{counts.open }}</div>
    </div>
    <div class="counter progress">
      <div class="icon">ⓘ</div>
      <div class="title">В работе -</div>
      <div class="count">{{counts.progress }}</div>
    </div>
    <div class="counter closed">
      <div class="icon">ⓘ</div>
      <div class="title">Закрыто -</div>
      <div class="count">{{counts.closed }}</div>
    </div>
  </div>
</div>

</template>


<script>
export default {
props: ['tasks'],
computed: {
counts() {
return this.tasks.reduce((acc, t) => {
acc[t.status] = (acc[t.status] || 0) + 1;
return acc;
}, { open: 0, progress: 0, closed: 0 });
}
}
};
</script>