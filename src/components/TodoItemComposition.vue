<template>
  <li :class="{ done: todoState.completed }" @click="toggle">
    <input type="checkbox" v-model="todoState.completed" @click.stop />
    <span>{{ todoState.title }}</span>

    <button @click.stop="startEdit" v-if="!editing">Edit</button>

    <template v-if="editing">
      <input v-model="editedTitle" @keyup.enter="saveEdit" @keyup.esc="cancelEdit" />
      <button @click="saveEdit">Save</button>
      <button @click="cancelEdit">Cancel</button>
    </template>

    <button @click.stop="remove">Remove</button>
  </li>
</template>

<script setup>
import { reactive, ref, watch, toRefs, onMounted } from "vue";

const props = defineProps({
  todo: {
    type: Object,
    required: true,
  },
});
const emit = defineEmits(["update", "remove"]);

// local reactive copy so we don't mutate prop directly
const todoState = reactive({ ...props.todo });

const editing = ref(false);
const editedTitle = ref("");

// keep local copy in sync if parent updates prop
watch(
  () => props.todo,
  (newTodo) => {
    Object.assign(todoState, newTodo);
  },
  { deep: true }
);

// emit updates when local state changes
watch(
  todoState,
  (newVal) => {
    emit("update", { ...newVal });
  },
  { deep: true }
);

const toggle = () => {
  todoState.completed = !todoState.completed;
};

const startEdit = () => {
  editing.value = true;
  editedTitle.value = todoState.title;
  // focus after DOM update
  // we could use nextTick if we wanted to focus a particular element
};

const saveEdit = () => {
  if (!editedTitle.value.trim()) return;
  todoState.title = editedTitle.value.trim();
  editing.value = false;
};

const cancelEdit = () => {
  editing.value = false;
  editedTitle.value = "";
  Object.assign(todoState, props.todo); // revert
};

const remove = () => {
  emit("remove", todoState.id);
};

onMounted(() => {
  // console.log("TodoItemComposition mounted:", todoState.id);
});
</script>

<style scoped>
li {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px;
}
li.done span {
  text-decoration: line-through;
  opacity: 0.6;
}
button {
  font-size: 0.9rem;
}
</style>
