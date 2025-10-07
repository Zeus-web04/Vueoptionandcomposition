<template>
  <li :class="{ done: localTodo.completed }" @click="toggle">
    <input type="checkbox" v-model="localTodo.completed" @click.stop />
    <span>{{ localTodo.title }}</span>

    <button @click.stop="startEdit" v-if="!editing">Edit</button>

    <template v-if="editing">
      <input v-model="editedTitle" @keyup.enter="saveEdit" @keyup.esc="cancelEdit" />
      <button @click="saveEdit">Save</button>
      <button @click="cancelEdit">Cancel</button>
    </template>

    <button @click.stop="remove">Remove</button>
  </li>
</template>

<script>
export default {
  name: "TodoItemOptions",
  props: {
    todo: {
      type: Object,
      required: true,
      /* expected shape: { id: Number|String, title: String, completed: Boolean } */
    },
  },
  emits: ["update", "remove"],
  data() {
    return {
      localTodo: { ...this.todo }, // local copy to edit without mutating prop directly
      editing: false,
      editedTitle: "",
    };
  },
  watch: {
    // keep local copy in sync if parent updates the todo prop
    todo: {
      handler(newVal) {
        this.localTodo = { ...newVal };
      },
      deep: true,
    },
    // emit update when localTodo changes (debounced/simple approach here)
    localTodo: {
      handler(newVal) {
        this.$emit("update", { ...newVal });
      },
      deep: true,
    },
  },
  computed: {
    titleLength() {
      return this.localTodo.title.length;
    },
  },
  methods: {
    toggle() {
      this.localTodo.completed = !this.localTodo.completed;
      // watcher will emit update
    },
    startEdit() {
      this.editing = true;
      this.editedTitle = this.localTodo.title;
      this.$nextTick(() => {
        const input = this.$el.querySelector("input[type='text'], input:not([type])");
        if (input) input.focus();
      });
    },
    saveEdit() {
      if (!this.editedTitle.trim()) return;
      this.localTodo.title = this.editedTitle.trim();
      this.editing = false;
      // watcher emits update
    },
    cancelEdit() {
      this.editing = false;
      this.editedTitle = "";
      // reset local copy from prop to discard changes
      this.localTodo = { ...this.todo };
    },
    remove() {
      this.$emit("remove", this.localTodo.id);
    },
  },
  mounted() {
    // example lifecycle hook
    // console.log("TodoItemOptions mounted:", this.localTodo.id);
  },
};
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
