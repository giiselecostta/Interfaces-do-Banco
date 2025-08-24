<template>
  <v-container class="d-flex justify-center align-center fill-height">
    <v-card class="pa-4" width="400">
      <v-card-title class="text-h6">Login</v-card-title>

      <v-text-field
        v-model="email"
        label="E-mail"
        :rules="[v => !!v || 'Campo obrigatório']"
        required
      ></v-text-field>

      <v-text-field
        v-model="senha"
        label="Senha"
        type="password"
        :rules="[v => !!v || 'Campo obrigatório']"
        required
      ></v-text-field>

      <v-btn block class="mt-4" color="primary" @click="entrar">ENTRAR</v-btn>
      <v-btn block class="mt-2" variant="text" @click="criarConta">CRIAR CONTA</v-btn>
    </v-card>
  </v-container>
</template>

<script setup>
import { ref } from 'vue';

const email = ref('');
const senha = ref('');

const entrar = () => {
  if (!email.value || !senha.value) {
    alert('Preencha todos os campos!');
  } else {
    alert('Entrando...');
  }
};

const criarConta = () => {
  alert('Redirecionar para criação de conta...');
};
</script>