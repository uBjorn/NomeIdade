<script setup lang="ts">
import { ref, computed } from 'vue'

// Dados do formulário
const nome = ref('')
const anoNascimento = ref<number | null>(null)

// Controla a exibição (false = formulário, true = card)
const enviado = ref(false)

// Pega o ano atual do sistema automaticamente
const anoAtual = new Date().getFullYear()

// Propriedade computada que calcula a idade automaticamente
const idade = computed(() => {
  if (!anoNascimento.value) return 0
  return anoAtual - anoNascimento.value
})

const enviarDados = () => {
  // Validações básicas (campos preenchidos e ano de nascimento válido)
  if (
    nome.value.trim() !== '' && 
    anoNascimento.value !== null && 
    anoNascimento.value > 1900 && 
    anoNascimento.value <= anoAtual
  ) {
    enviado.value = true
  }
}

const voltarAoFormulario = () => {
  enviado.value = false
}
</script>

<template>
  <main class="container">
    <h1>Cadastro do Usuário</h1>

    <!-- FORMULÁRIO (Exibido quando 'enviado' for FALSE) -->
    <div v-if="!enviado" class="form-container">
      <div class="field">
        <label for="nome">Nome:</label>
        <input 
          id="nome" 
          v-model="nome" 
          type="text" 
          placeholder="Digite seu nome" 
        />
      </div>

      <div class="field">
        <label for="anoNascimento">Ano de Nascimento:</label>
        <input 
          id="anoNascimento" 
          v-model.number="anoNascimento" 
          type="number" 
          :max="anoAtual"
          placeholder="Ex: 1998" 
        />
      </div>

      <button @click="enviarDados" class="btn-principal">Gerar Card</button>
    </div>

    <!-- CARD (Exibido quando 'enviado' for TRUE) -->
    <div v-else class="card">
      <div class="card-header">
        <h2>Perfil do Usuário</h2>
      </div>

      <div class="card-body">
        <p><strong>Nome:</strong> {{ nome }}</p>
        <p><strong>Ano de Nascimento:</strong> {{ anoNascimento }}</p>
        <p><strong>Idade Calculada:</strong> {{ idade }} anos</p>
      </div>

      <!-- BOTÃO DE VOLTAR -->
      <button @click="voltarAoFormulario" class="btn-voltar">
        ⬅ Voltar ao Formulário
      </button>
    </div>
  </main>
</template>

<style scoped></style>