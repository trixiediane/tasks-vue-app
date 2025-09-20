<script lang="ts" setup>
import type { Task } from '../types';

const props = defineProps<{
    tasks: Task[]
}>();

const emits = defineEmits<{
    toggleDone: [id: string];
    removeTask: [id: string];
}>();
</script>

<template>
    <TransitionGroup name="task-list" tag="div" class="task-list">
        <article v-for="task in props.tasks" class="task" :key="task.id">
        <!-- use : like in :key or :invalid-helper so it can be seen or evaluated as an expression -->
            <label>
                <!-- while we can use v-model, the right practice is to only modify state kung saan naka define yun. -->
                <!-- yung tasks kasi naka define sa App.vue -->
                <!-- <input v-model="task.done" type="checkbox"> -->

                <input @input="emits('toggleDone', task.id)" :checked="task.done" type="checkbox">
                <span :class="{ done: task.done }">{{ task.title }}</span>
            </label>

            <button @click="emits('removeTask', task.id)" class="outline">Remove</button>
        </article>
    </TransitionGroup>
</template>

<style>
.task-list {
    margin-top: 1rem;
}

.task {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.done {
    text-decoration: line-through;
}

.task-list-enter-active,
.task-list-leave-active {
  transition: all 0.5s ease;
}
.task-list-enter-from,
.task-list-leave-to {
  opacity: 0;
  transform: translateX(300px);
}
</style>