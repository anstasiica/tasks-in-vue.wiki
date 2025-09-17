Welcome to the tasks-in-vue wiki!

# Стили - Options API и Composition API

# Options API

логика компонента определяется с помощью объекта опций: `data, methods, mounted`
Свойства, определенные в опциях, доступны через `this` внутри функции и указывают на экземпляр компонента

```
<script>
export default {
  // Свойства возвращаемые из data() становятся реактивным
  // состоянием компонента и к ним можно обращаться через `this`.
  data() {
    return {
      count: 0
    }
  },

  // Методы это функции, которые мутируют состояние и вызывают обновления.
  // Они могут быть привязаны в качестве обработчиков событий в шаблонах.
  methods: {
    increment() {
      this.count++
    }
  },

  // Хуки жизненного цикла вызываются на разных этапах
  // жизненного цикла компонента.
  // Эта функция будет вызвана после монтирования компонента.
  mounted() {
    console.log(`Стартовое значение счётчика — ${this.count}.`)
  }
}
</script>

<template>
  <button @click="increment">Счётчик: {{ count }}</button>
</template>
```

# Composition API

```
<script setup>
import { ref, onMounted } from 'vue'

// реактивное состояние
const count = ref(0)

// функции которые мутируют состояние и вызывают обновления
function increment() {
  count.value++
}

// хуки жизненного цикла
onMounted(() => {
  console.log(`Стартовое значение счётчика — ${count.value}.`)
})
</script>

<template>
  <button @click="increment">Счётчик: {{ count }}</button>
</template>
```