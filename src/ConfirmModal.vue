<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },
  message: {
    type: String,
    default: "",
  },
  confirmText: {
    type: String,
    default: "Так",
  },
  danger: {
    type: Boolean,
    default: false,
  },
});

const emit = defineEmits(["confirm", "cancel"]);
</script>

<template>
  <div class="modal-backdrop" @click.self="emit('cancel')">
    <div class="modal-window">
      <h3>{{ title }}</h3>
      <p v-if="message">{{ message }}</p>

      <div class="modal-actions">
        <button type="button" @click="emit('cancel')">Скасувати</button>
        <button
          type="button"
          :class="{ 'btn-danger': danger }"
          @click="emit('confirm')"
        >
          {{ confirmText }}
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
}

.modal-window {
  background: #fff;
  padding: 20px;
  border-radius: 8px;
  max-width: 350px;
  width: 100%;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 20px;
}

.btn-danger {
  background-color: #dc3545;
  color: white;
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
}
</style>
