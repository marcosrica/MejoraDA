<script setup lang="ts">
    import { ref, watch } from 'vue';
    import BaseSelect from './BaseSelect.vue';
    import BaseCheckbox from './BaseCheckbox.vue';

    const department = ref<string>("All");
    const type = ref<string>("All");
    const resolved = ref<boolean>(false);

    const props = defineProps<{
        show: boolean,
        departments: Array<{ value: string, label: string }>,
        types: Array<{ value: string, label: string }>,
    }>();

    const emits = defineEmits<{
        hide: [],
        changeDepartments: [newDepartment: string],
        changeType: [newType: string],
        changeResolved: [newResolved: boolean],
    }>();

    watch(department, (newVal) => emits('changeDepartments', newVal));
    watch(type, (newVal) => emits('changeType', newVal));
    watch(resolved, (newVal) => emits('changeResolved', newVal));
</script>

<template>
    <div :class="['BlackBackground', show ? '' : 'BlackBaground_Hidden']" v-on:click="emits('hide')"/>

    <div :class="['FiltersWrapper', show ? '' : 'hideWrapper']">
        <div class="FilterRow">
            <h2 class="marginless"> Subdelegación: </h2>
            <BaseSelect
                v-model="department"
                custom-class="Home_StatusSelection"
                label=""
                placeholder="Selecciona una opción"
                :options="props.departments"
            />
        </div>

        <div class="FilterRow">
            <h2 class="marginless"> Tipo: </h2>
            <BaseSelect
                v-model="type"
                custom-class="Home_StatusSelection"
                label=""
                placeholder="Selecciona una opción"
                :options="props.types"
            />
        </div>

        <div class="FilterRow" style="flex-direction: row;">
            <h2 class="marginless"> Mostrar también las incidencias resueltas: </h2>
            <BaseCheckbox
                v-model="resolved"
                name="onlyPending"
                customClass="Home_OnlyPendingCheckbox"
            />
        </div>   
    </div>
</template>

<style scoped>
    .marginless {
        margin: 0px;
    }

    .BlackBackground {
        width: 100dvw;
        height: 100dvh;
        
        position: fixed;
        top: 0;
        left: 0;

        background-color: #000000ba;
        backdrop-filter: blur(5px);
    }

    .BlackBaground_Hidden {
        background-color: transparent;
        backdrop-filter: blur(0px);
        pointer-events: none;
    }

    .FiltersWrapper {
        position: absolute;
        bottom: 7dvh;
        right: 3dvw;
        z-index: 200;

        width: 90dvw;
        height: auto;

        background-color: white;
        border: 3px solid black;
        border-radius: 15px;

        overflow: hidden;
        
        transition: width 0.3s ease-in-out;
    }

    .hideWrapper {
        width: 0px;
        visibility: hidden;
        transition: width 0.3s ease-in-out, opacity 0.3s, visibility 0s 0.3s;
    }

    .FilterRow {
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;

        padding: 10px;
        gap: 5px;
        margin: 5px;
        border-radius: 10px;

        background-color: #d3d3d3;
    }
</style>