<template>
  <UApp>
    <div class="grid grid-cols-1 gap-2 w-xs">
      <UButton>No color prop</UButton>
      <UButton color="secondary">Secondary</UButton>
      <UButton color="info">Info</UButton>
      <UButton color="success">Success</UButton>
      <UButton color="warning">Warning</UButton>
      <UButton color="neutral">Neutral</UButton>
      <!-- color="tertiary" does not work. -->
      <UButton color="tertiary">Tertiary</UButton>
    </div>
  </UApp>
</template>
