<script setup lang="ts">
import { ref } from 'vue';
import type { Roll, RollInputData } from '@dice-roller/rpg-dice-roller';
import {
  DiceRoller,
  DiceRollerBootstrap,
  DiceRollerTailwind,
  DiceRollerRenderless,
} from '@dice-roller/vue';
const notation = ref('4d6');
const formatFooter = (notation: string, data: RollInputData | undefined) =>
  notation + JSON.stringify(data);
const onRoll = (_expression: string, result: Roll | null) => result;
</script>

<template>
  <DiceRoller
    v-model:notation="notation"
    :labels="{ copy: 'Copy' }"
    @roll="onRoll"
  >
    <template #button>Throw</template>
    <template #footer="{ notation, data }">
      {{ formatFooter(notation, data) }}
    </template>
  </DiceRoller>
  <DiceRollerTailwind :notation="notation" @notation:change="notation = $event">
    <template #footer="{ notation, data }">
      {{ formatFooter(notation, data) }}
    </template>
  </DiceRollerTailwind>
  <DiceRollerBootstrap
    :notation="notation"
    :input-attrs="{ disabled: true }"
    @roll="onRoll"
  >
    <template #footer="{ notation, data }">
      {{ formatFooter(notation, data) }}
    </template>
  </DiceRollerBootstrap>
  <DiceRollerRenderless
    v-slot="{ output, bind, on, copy }"
    :notation="notation"
  >
    <input v-bind="bind" v-on="on" />
    <output>{{ output?.total }}</output>
    <button type="button" @click="copy.copy()">{{ copy.copied }}</button>
  </DiceRollerRenderless>
</template>
