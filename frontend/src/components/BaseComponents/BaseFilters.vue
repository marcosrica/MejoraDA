<script setup lang="ts">
    const props = defineProps<{
        show: boolean;
    }>();

    const emits = defineEmits<{
        hide: [],
    }>();
</script>

<template>
    <div class="BlackBackground" v-if="show" v-on:click="emits('hide')"/>

    <div :class="['FiltersWrapper', show ? '' : 'hideWrapper']">
        
    </div>
</template>

<style scoped>
    .BlackBackground {
        width: 100dvw;
        height: 100dvh;
        
        position: fixed;
        top: 0;
        left: 0;

        background-color: #000000ba;
        backdrop-filter: blur(5px);
    }

    .FiltersWrapper {
        position: absolute;
        bottom: 7dvh;
        right: 3dvw;
        z-index: 200;

        width: 50dvw;
        height: 50dvh;

        background-color: orange;

        transition: 0.3s ease-in-out;
    }

    .hideWrapper {
        right: -50dvw;
        width: 0px;
    }
</style>