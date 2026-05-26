<template>
  <div>
    <!--
      TODO: Enquanto os dados ainda não foram carregados (ordem === null),
      exiba uma mensagem como "Carregando...".
      Após carregados, exiba as informações completas da ordem:
        - Dados da ordem: descrição, status (use StatusBadge), data de abertura
        - Dados do veículo: placa, modelo, ano
        - Dados do cliente: nome, telefone
      Inclua um botão "Voltar" que retorne para /ordens.
    -->
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import StatusBadge from '../components/StatusBadge.vue'
import type { Ordem } from '@/interfaces/Ordem'
import type Veiculo from '@/interfaces/Veiculo'
import type Cliente from '@/interfaces/Cliente'

// TODO: Importe getOrdemById, getVeiculoById e getClienteById
// do arquivo de serviços.

const route = useRoute()

// Variáveis reativas inicializadas como null.
// O v-if do template usará esses valores para controlar
// o que é exibido enquanto os dados estão sendo carregados.
const ordem   = ref({} as Ordem)
const veiculo = ref({} as Veiculo)
const cliente = ref({} as Cliente)

// TODO: Use onMounted para buscar os dados da ordem usando o id da rota.
// O id está disponível em route.params.id.
// Em seguida, use os ids retornados na ordem para buscar
// o veículo e o cliente correspondentes.
async function buscarDadosOrdem() {
    
}

onMounted(buscarDadosOrdem)

// TODO: Implemente a função que converte a data
// do formato AAAA-MM-DD para DD/MM/AAAA.
function formatarData(data: string): string {
  // IMPLEMENTE AQUI
  return ''
}
</script>