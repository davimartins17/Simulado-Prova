<template>
  <!--
    TODO: Monte um card Bootstrap que exiba as seguintes informações
    da ordem recebida pela prop:
      - Placa e modelo do veículo
      - Descrição do serviço
      - Status (utilize o componente StatusBadge)
      - Data de abertura (utilize a função formatarData)
      - Botão "Ver detalhes" que navegue para /ordens/:id via RouterLink
    https://getbootstrap.com/docs/5.3/components/card/#about
  -->
  <div class="card" style="width: 18rem;">
  <div class="card-body">
    <h5 class="card-title">{{ ordemDetalhes.status }}</h5>
    <h6 class="card-subtitle mb-2 text-body-secondary">{{ ordemDetalhes.clienteId }}</h6>
    <h6>{{ ordemDetalhes.veiculoId }}</h6>
    <h6>{{ ordemDetalhes.descricao }}</h6>
  </div>
</div>
</template>

<script setup lang="ts">
import StatusBadge from './StatusBadge.vue'
import type { OrdemDetalhes } from '@/interfaces/Ordem'
import { type PropType } from 'vue'
import { Ordem } from '@/interfaces/Ordem'

// TODO: Declare a prop 'ordem' do tipo OrdemDetalhes usando defineProps.
// https://vuejs.org/api/sfc-script-setup.html#type-only-props-emit-declarations
defineProps({
  ordemDetalhes:{
    type: Object as PropType<Ordem>,
      required: true
    }

})
// TODO: Implemente a função que converte a data
// do formato AAAA-MM-DD para DD/MM/AAAA.
function formatarData(data: string): string {
  // IMPLEMENTE AQUI
  return ''
}
</script>