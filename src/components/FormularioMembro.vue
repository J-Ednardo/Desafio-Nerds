<template>
  <form @submit.prevent="submeterFormulario" class="card">
    <h2>Cadastrar Membro</h2>
    <div class="form-group">
      <label>Nome</label>
      <input v-model.trim="formulario.nome" type="text" />
      <small v-if="erros.nome">{{ erros.nome }}</small>
    </div>
    <div class="form-group">
      <label>Matrícula</label>
      <input v-model.trim="formulario.matricula" type="text" @input="limparMatricula" />
      <small v-if="erros.matricula">{{ erros.matricula }}</small>
    </div>
    <div class="form-group">
      <label>E-mail Institucional</label>
      <input v-model.trim="formulario.email" type="email" />
      <small v-if="erros.email">{{ erros.email }}</small>
    </div>
    <button type="submit">Cadastrar</button>
  </form>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['cadastrar'])

const formulario = ref({
  nome: '',
  matricula: '',
  email: ''
})

const erros = ref({})

const limparMatricula = () => {
  formulario.value.matricula = formulario.value.matricula.replace(/\D/g, '')
}

const validarFormulario = () => {
  erros.value = {}

  if (!formulario.value.nome) erros.value.nome = 'Nome é obrigatório'
  if (!formulario.value.matricula) erros.value.matricula = 'Matrícula é obrigatória'
  if (!formulario.value.email) erros.value.email = 'E-mail é obrigatório'

  return Object.keys(erros.value).length === 0
}

const submeterFormulario = () => {
  if (!validarFormulario()) return

  emit('cadastrar', { ...formulario.value })

  formulario.value = { nome: '', matricula: '', email: '' }
}
</script>

<style scoped>
h2 {
  color: #3498db;
  margin-bottom: 1.5rem;
  border-bottom: 2px solid #f0f4f8;
  padding-bottom: 0.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 1.2rem;
}

.form-group label {
  margin-bottom: 0.5rem;
  font-weight: 600;
  color: #34495e;
}

.form-group input {
  padding: 0.8rem;
  border: 1px solid #dce4ec;
  border-radius: 6px;
  font-size: 1rem;
  transition: border-color 0.2s, box-shadow 0.2s;
  box-sizing: border-box;
}

.form-group input:focus {
  outline: none;
  border-color: #3498db;
  box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.2);
}

.form-group small {
  color: #e74c3c;
  margin-top: 0.4rem;
  font-size: 0.85rem;
}

button {
  padding: 0.8rem 1.5rem;
  cursor: pointer;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 600;
  transition: background-color 0.2s;
  width: 100%;
  margin-top: 0.5rem;
  box-sizing: border-box;
}

button:hover {
  background-color: #2980b9;
}
</style>