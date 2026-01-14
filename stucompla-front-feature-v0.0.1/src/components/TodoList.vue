<template>
  <div class="todo-container">
    <h1>Todo List</h1>
    <el-input
      v-model="newTodo"
      placeholder="添加新任务"
      @keyup.enter.native="addTodo"
      class="todo-input"
    >
      <el-button slot="append" icon="el-icon-plus" @click="addTodo"></el-button>
    </el-input>
    <ul class="todo-list">
      <li v-for="(todo, index) in todos" :key="index" class="todo-item">
        <el-checkbox v-model="todo.done" @change="toggleTodo(index)">
          <span :class="{ done: todo.done }">{{ todo.text }}</span>
        </el-checkbox>
        <el-button
          type="danger"
          icon="el-icon-delete"
          size="mini"
          circle
          @click="removeTodo(index)"
        ></el-button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  name: 'TodoList',
  data() {
    return {
      newTodo: '',
      todos: []
    }
  },
  methods: {
    addTodo() {
      if (this.newTodo.trim()) {
        this.todos.push({
          text: this.newTodo.trim(),
          done: false
        })
        this.newTodo = ''
      }
    },
    removeTodo(index) {
      this.todos.splice(index, 1)
    },
    toggleTodo(index) {
      this.todos[index].done = !this.todos[index].done
    }
  }
}
</script>

<style scoped>
.todo-container {
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
}

.todo-input {
  margin-bottom: 20px;
}

.todo-list {
  list-style: none;
  padding: 0;
}

.todo-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  border-bottom: 1px solid #eee;
}

.done {
  text-decoration: line-through;
  color: #999;
}
</style>
