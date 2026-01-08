<template>
  <table>
    <thead>
      <tr>
        <th>Nome</th>
        <th>Matrícula</th>
        <th>E-mail</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="membro in membros" :key="membro.id">
        <td data-label="Nome">{{ membro.nome }}</td>
        <td data-label="Matrícula">{{ membro.matricula }}</td>
        <td data-label="E-mail">{{ membro.email }}</td>
      </tr>
      <tr v-if="membros.length === 0">
        <td colspan="3" class="empty-message">Nenhum membro encontrado</td>
      </tr>
    </tbody>
  </table>
</template>

<script setup>
defineProps({
  membros: {
    type: Array,
    required: true
  }
})
</script>

<style scoped>
table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid #e1e8ed;
}

thead {
  background: #3498db;
  color: white;
}

th, td {
  padding: 1rem;
  text-align: left;
  border-bottom: 1px solid #f0f4f8;
}

th {
  font-weight: 600;
  text-transform: uppercase;
  font-size: 0.85rem;
  letter-spacing: 0.05em;
}

tr:last-child td {
  border-bottom: none;
}

tbody tr:hover {
  background-color: #f8fbff;
}

.empty-message {
  text-align: center;
  padding: 2rem;
  color: #95a5a6;
  font-style: italic;
}

@media (max-width: 600px) {
  table, thead, tbody, th, td, tr {
    display: block;
  }
  thead {
    display: none;
  }
  tr {
    margin-bottom: 1rem;
    border: 1px solid #e1e8ed;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.02);
  }
  td {
    border-bottom: 1px solid #f0f4f8;
    position: relative;
    padding-left: 40%;
    text-align: right;
  }
  td::before {
    content: attr(data-label);
    position: absolute;
    left: 1rem;
    width: 35%;
    text-align: left;
    font-weight: 600;
    color: #34495e;
  }
  td:last-child {
    border-bottom: none;
  }
}
</style>