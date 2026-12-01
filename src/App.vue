<script setup>
import { ref } from "vue";
import ConfirmModal from "./ConfirmModal.vue";

const notes = ref([
  { id: 1, title: "Купити продукти" },
  { id: 2, title: "Зробити домашку з Vue" },
  { id: 3, title: "Зателефонувати Льоші" },
]);

const noteToDelete = ref(null);

const askDelete = (note) => {
  noteToDelete.value = note;
};

const confirmDelete = () => {
  if (noteToDelete.value) {
    notes.value = notes.value.filter((n) => n.id !== noteToDelete.value.id);
    noteToDelete.value = null;
  }
};

const cancelDelete = () => {
  noteToDelete.value = null;
};
</script>

<template>
  <div class="app">
    <h2>Мої нотатки</h2>

    <ul v-if="notes.length" class="notes-list">
      <li v-for="note in notes" :key="note.id" class="note-item">
        <span>{{ note.title }}</span>
        <button type="button" @click="askDelete(note)">Видалити</button>
      </li>
    </ul>
    <p v-else>Нотаток немає</p>

    <ConfirmModal
      v-if="noteToDelete"
      title="Ви впевнені?"
      :message="`Ви дійсно хочете видалити нотатку «${noteToDelete.title}»?`"
      confirm-text="Видалити"
      :danger="true"
      @confirm="confirmDelete"
      @cancel="cancelDelete"
    />
  </div>
</template>

<style scoped>
.app {
  max-width: 400px;
  margin: 40px auto;
  font-family: sans-serif;
}

.notes-list {
  list-style: none;
  padding: 0;
}

.note-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  border-bottom: 1px solid #eee;
}
</style>
