<template>
  <div class="container">
    <div class="logo-container">
      <img src="./assets/imgs/NerdsLogo.png" alt="Logo NERDS" class="logo" />
    </div>
    <h1>Membros do NERDS</h1>

    <FormularioMembro class="card" @cadastrar="registrarNovoMembro" />

    <input
      v-model="busca"
      class="search-input"
      placeholder="Buscar"
    />

    <TabelaMembros :membros="membrosFiltrados" class="card" />
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import FormularioMembro from './components/FormularioMembro.vue'
import TabelaMembros from './components/TabelaMembros.vue'

const apiMock = {
  criarMembro(membro) {
    return Promise.resolve({ ...membro, id: Date.now() })
  },
  listarMembros() {
    return Promise.resolve([])
  }
}

const membros = ref([])
const busca = ref('')

onMounted(async () => {
  membros.value = await apiMock.listarMembros()
})

const registrarNovoMembro = async (dados) => {
  const novoMembro = await apiMock.criarMembro(dados)
  membros.value.push(novoMembro)
}

const membrosFiltrados = computed(() => {
  const termo = busca.value.toLowerCase()

  return membros.value.filter(m =>
    m.nome.toLowerCase().includes(termo) ||
    m.matricula.includes(termo) ||
    m.email.toLowerCase().includes(termo)
  )
})
</script>

<style scoped>
.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 2rem;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #2c3e50;
}

.logo-container {
  text-align: center;
  margin-bottom: 1rem;
}

.logo {
  max-width: 150px;
  height: auto;
}

h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 2rem;
  font-size: 2.5rem;
}

.card {
  background: #fff;
  padding: 2rem;
  margin-bottom: 2rem;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05), 0 1px 3px rgba(0,0,0,0.1);
  border: 1px solid #e1e8ed;
}

.search-input {
  width: 100%;
  padding: 0.8rem;
  margin-bottom: 1.5rem;
  border: 1px solid #dce4ec;
  border-radius: 6px;
  font-size: 1rem;
  box-shadow: 0 2px 4px rgba(0,0,0,0.02);
  box-sizing: border-box;
}

.search-input:focus {
  outline: none;
  border-color: #3498db;
  box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.2);
}
</style>
