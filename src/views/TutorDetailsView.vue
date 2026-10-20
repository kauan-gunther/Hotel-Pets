<script setup>
import { onMounted, ref, watch } from 'vue';
import { useRoute, RouterLink } from 'vue-router';

const route = useRoute();
const API_URL = 'http://localhost:3000';

const tutor = ref({});
const meusPets = ref([]);
const nomePet = ref('');
const especiePet = ref('');

async function carregarTudoDoTutor() {
  const tutorIdAtual = route.params.id;
  if (!tutorIdAtual) return;

  // Busca os dados do tutor correspondente ao ID da rota
  const respostaTutor = await fetch(`${API_URL}/tutores/${tutorIdAtual}`);
  if (respostaTutor.ok) {
    tutor.value = await respostaTutor.json();
  }

  // Busca todos os pets e filtra usando estritamente o ID atual da rota
  const respostaPets = await fetch(`${API_URL}/pets`);
  const todosOsPets = await respostaPets.json();

  meusPets.value = todosOsPets.filter(
    pet => String(pet.tutorId) === String(tutorIdAtual)
  );
}

async function cadastrarPetVinculado() {
  if (!nomePet.value || !especiePet.value) {
    alert('Preencha nome e espécie do pet!');
    return;
  }

  // Garante que o tutorId enviado seja exatamente o ID da URL atual da página
  const petNovo = {
    nome: nomePet.value,
    especie: especiePet.value,
    tutorId: String(route.params.id)
  };

  await fetch(`${API_URL}/pets`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(petNovo),
  });

  nomePet.value = '';
  especiePet.value = '';

  await carregarTudoDoTutor();
}

// Atualiza os dados automaticamente caso mude de tutor na rota
watch(() => route.params.id, () => {
  carregarTudoDoTutor();
});

onMounted(() => {
  carregarTudoDoTutor();
});
</script>

<template>
  <div class="p-4 bg-white">
    <div class="d-flex justify-content-between align-items-center mb-4">
      <div>
        <h1 class="text-2xl font-bold">Detalhes do Tutor</h1>
        <p class="text-body-secondary mb-0">Visualize os dados do tutor e cadastre pets vinculados.</p>
      </div>
      <RouterLink class="btn btn-outline-secondary" to="/tutores">
        Voltar para Tutores
      </RouterLink>
    </div>

    <!-- Informações do Tutor -->
    <div class="card mb-4 p-3 shadow-sm">
      <h4 class="mb-3">Informações do Tutor</h4>
      <div class="row mt-2">
        <div class="col-md-4"><strong>ID:</strong> {{ tutor.id }}</div>
        <div class="col-md-4"><strong>Nome Completo:</strong> {{ tutor.nome }}</div>
        <div class="col-md-4"><strong>CPF / CNPJ:</strong> {{ tutor.cpfCnpj || '---' }}</div>
        <div class="col-md-4 mt-2"><strong>Telefone / Celular / WhatsApp:</strong> {{ tutor.telefone }}</div>
        <div class="col-md-4 mt-2"><strong>E-mail:</strong> {{ tutor.email || '---' }}</div>
        <div class="col-md-4 mt-2"><strong>Data de Nascimento:</strong> {{ tutor.dataNascimento || '---' }}</div>
      </div>
    </div>

    <!-- Endereço -->
    <div class="card mb-4 p-3 shadow-sm" v-if="tutor.rua || tutor.cidade">
      <h4 class="mb-3">Endereço</h4>
      <div class="row mt-2">
        <div class="col-md-6"><strong>Rua:</strong> {{ tutor.rua || '---' }}</div>
        <div class="col-md-2"><strong>Número:</strong> {{ tutor.numero || '---' }}</div>
        <div class="col-md-4"><strong>Bairro:</strong> {{ tutor.bairro || '---' }}</div>
        <div class="col-md-4 mt-2"><strong>Cidade:</strong> {{ tutor.cidade || '---' }}</div>
        <div class="col-md-4 mt-2"><strong>Estado:</strong> {{ tutor.estado || '---' }}</div>
        <div class="col-md-4 mt-2"><strong>CEP:</strong> {{ tutor.cep || '---' }}</div>
      </div>
    </div>

    <!-- Seção de Pets e Cadastro -->
    <div class="row">
      <div class="col-md-7">
        <div class="d-flex align-items-center gap-2 mb-3">
          <h4 class="mb-0">Pets do Tutor</h4>
          <span class="badge bg-primary" v-if="meusPets.length > 0">{{ meusPets.length }} pets</span>
        </div>

        <table class="table table-striped table-hover align-middle" v-if="meusPets.length > 0">
          <thead>
            <tr>
              <th>ID</th>
              <th>Nome</th>
              <th>Espécie</th>
              <th>Ações</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="pet in meusPets" :key="pet.id">
              <td>{{ pet.id }}</td>
              <td>{{ pet.nome }}</td>
              <td>{{ pet.especie }}</td>
              <td>
                <RouterLink class="btn btn-sm btn-outline-primary" :to="`/pets/${pet.id}`">
                  Visualizar
                </RouterLink>
              </td>
            </tr>
          </tbody>
        </table>

        <p v-else class="text-muted mt-3">Nenhum pet vinculado a este tutor.</p>
      </div>

      <div class="col-md-5">
        <div class="card p-3 shadow-sm bg-light">
          <h4 class="mb-2">Cadastrar novo pet</h4>
          <p class="text-muted small">O pet será vinculado automaticamente a {{ tutor.nome }}.</p>

          <div class="mb-3">
            <label class="form-label">Nome do pet</label>
            <input type="text" class="form-control" v-model="nomePet" placeholder="Digite o nome do pet" />
          </div>

          <div class="mb-3">
            <label class="form-label">Espécie</label>
            <select class="form-select" v-model="especiePet">
              <option value="" disabled>Selecione</option>
              <option value="Cachorro">Cachorro</option>
              <option value="Gato">Gato</option>
              <option value="Coelho">Coelho</option>
              <option value="Tartaruga">Tartaruga</option>
              <option value="Hamster">Hamster</option>
              <option value="Cavalo">Cavalo</option>
            </select>
          </div>

          <button class="btn btn-success w-100" @click="cadastrarPetVinculado">Cadastrar pet</button>
        </div>
      </div>
    </div>
  </div>
</template>
