<script lang="ts" setup>
    // #region imports
    import { onUnmounted, ref } from 'vue';
    import { onMounted } from 'vue';
  
    import BaseAlert from '../BaseComponents/BaseAlert.vue'; 
    import PetitionMaker from '../../Utilities/PetitionMaker'
    import BaseButton from '../BaseComponents/BaseButton.vue'; 
    import BaseSelect from '../BaseComponents/BaseSelect.vue';
    import BaseCheckbox from '../BaseComponents/BaseCheckbox.vue';
    import BaseCard from '../BaseComponents/BaseCard.vue';
    import BasePage from '../BuildingBlocks/BasePage.vue';
    import type Petition from '../../interfaces/Petition';
    import type ReviewFilters from '../../interfaces/ReviewFilters';
    import type PetitionID from '../../interfaces/PetitionID';
    import type TypeInfo from './../../interfaces/TypesInfo';
    import BaseSearchComponent from '../BaseComponents/BaseSearchComponent.vue';
    import BaseFilters from '../BaseComponents/BaseFilters.vue';
    // #endregion imports

    // #region variables
    //Class that holds the method to make petitions to the backend
    const petitionMaker:PetitionMaker = new PetitionMaker();
    
    //Auth controller
    const showContent = ref(false);
    const isAdmin = ref(false);

    const showMobileFilters = ref(false);
    
    //Variables for the alert
    const displayAlert = ref(false);
    const alertMessage = ref('');
    const alertType = ref<'success' | 'error' | 'info'>('success');
    
    //Fields that are completed in the filters form, and accedes in the handleSubmit function
    const department = ref('All');
    const type = ref('All');
    const showResolved = ref(false);

    //Group of last applied filters for whenever reloading is needed
    let lastDept:string;
    let lastType:string;
    let lastRes:boolean;
    
    //Variable containing the forms retrieved from the backend
    const petitions = ref<(Petition & { expanded: boolean })[]>([]);
    const allPetitions = ref<(Petition & { expanded: boolean })[]>([]);
    const horizontalFilterText = ref<string>("");
    
    //Storing the different possible departments
    const departments = ref<Array<{value:string, label:string}>>([{value: "0", label: "Todas"}]);
    //Storing the different possible types
    const types = ref<Array<{ value: string, label: string }>>([{ value: "0", label: "Todos" }]);
    
    const isOnMobile = ref<boolean>(false);
    // #endregion variables
    
    // #region functions
    //Handle the alert showing
    const showAlert = (type:'success' | 'error' | 'info', message:string) => {
        alertType.value = type;
        alertMessage.value = message;
        displayAlert.value = true;
    }

    //Request the forms that comply with the new filters
    const handleSubmit = async () => {
        const filters = {
            department: department.value,
            type: type.value,
            showResolved: showResolved.value,
        };

        console.log(filters);

        await fetchForms(department.value, type.value, showResolved.value);
    }

    //Retrieve the forms answers from the server with the applied filters
    const fetchForms = async (department:string, type:string, showResolved:boolean) => {
        const data:ReviewFilters = {
            department: department,
            type: type,
            showResolved: showResolved,
        };

        const response = await petitionMaker.makePetition('/api/review/filter', 'POST', data);
        if(!response.error) {
            allPetitions.value = []
            allPetitions.value = response.data.map((p: Petition) => ({
                ...p,
                expanded: false,
            }));

            lastDept = data.department;
            lastType = data.type;
            lastRes = data.showResolved;

            filterPetitions(horizontalFilterText.value);
        }
        else {
            showAlert("error", "Ha ocurrido un error al aplicar los filtros");
        }
    }
  
    //Mark a certain form as resolved after analisis
    const markAsResolved = async (type:string, petitionId:number) => {
        const data:PetitionID = {
            id: petitionId,
            type: type,
        };

        const response = await petitionMaker.makePetition("/api/review/markAsResolved", "POST", data);
        console.log(response);

        if(response.status == 200) {
            showAlert("success", "La solicitud ha sido marcada como resuelta");
            fetchForms(lastDept, lastType, lastRes);
        }
        else {
            showAlert("error", "Ha habido un error al marcar la solicitud como resuelta");
        }
    }

    //Delete a certain petition from the database
    const deletePetition = async (type:string, petitionId:number) => {
        const data:PetitionID = {
            id: petitionId,
            type: type,
        };

        console.log("Petition deleted. Data: " + petitionId);
        const response = await petitionMaker.makePetition("/api/review/deleteForm", "DELETE", data);
        console.log(response);

        if(response.status == 200) {
            showAlert("success", "La solicitud ha sido eliminada correctamente");
            fetchForms(lastDept, lastType, lastRes);
        }
        else {
            showAlert("error", "Ha habido un error al eliminar la solicitud");
        }
    }

    //Filter out departments
    const filterPetitions = (filter: string) => {
        const query = filter.trim().toLowerCase();

        const filtered = allPetitions.value.filter((pet) => {
            const subject = (pet?.subject ?? "").toLowerCase();
            // empty query → keep everything
            return query === "" || subject.includes(query);
        });

        petitions.value = filtered.map((pet) => ({
            ...pet,
            expanded: false,
        }));
    }

    const horizontalFilteringInputChanged = (e: any) => {
        if (e == null) { return; }
        horizontalFilterText.value = e.target?.value;
    }
    
    //Get all the possible departments
    const getDepartments = async () => {
        const response = await petitionMaker.makePetition("/api/general/currentDepartments", "GET");
        if(response.status == 200) {
            const data = response.data;
      
            for(const dept of data.departments) {
                departments.value.push({value: dept.innerID, label: dept.name});
            }
        }
    }

    const getTypes = async () => {
        const response = await petitionMaker.makePetition("/api/general/currentTypes", "GET");
        if(response.status == 200) {
            console.log("Data: " + response.data.types );
            const data:TypeInfo[] = response.data.types;
            for(const type of data) {
                types.value.push({value:String(type.inner_id), label:type.name})
            }
        }
    }

    const handleMobile = () => {
        isOnMobile.value = (window.innerWidth < 1130) && (window.innerWidth <= window.innerHeight);
    };
    // #endregion functions

    // #region onMounted
    //Fetch all the forms that aren't resolved
    onMounted(async () => {
        handleMobile();
        const isAuth = await petitionMaker.makePetition('/api/auth/amIPrivileged', 'GET');
        showContent.value = isAuth.status == 200;
        
        if (showContent.value) {
            const admin = await petitionMaker.makePetition('/api/auth/amIAdmin', 'GET');
            isAdmin.value = (admin.status == 200);
            
            await getDepartments();
            await getTypes();
            
            department.value = departments.value[0]?.value || "";
            type.value = types.value[0]?.value || "";
          
            fetchForms(department.value, type.value, showResolved.value);  
        }

        window.addEventListener('resize', handleMobile);
    });
    // #endregion onMounted
    
    onUnmounted(() => {
        window.removeEventListener('resize', handleMobile);
    });
</script>

<template>
    <BasePage :show-content="showContent" customWidthMax="95%" customWidthMed="95%" customWidthMin="95%">
        <!-- Alert for user feedback -->
        <BaseAlert
            :show="displayAlert"
            :type="alertType"
            :message="alertMessage"
        
            @close="displayAlert = false" 
        />

        <!-- Form correctly submitted mobile -->
        <div class="FormOK_portrait">
            
        </div>
        
        <!-- Outer div to display filters as horizontal on desktop -->
        <div class="FormWrapper">
            <!-- Filters Section -->
            <BaseCard customClass="Home_Filters Home_Filters_Horizontal" top bottom v-if="!isOnMobile">
                <p class="Home_Big_Text"> Filtrar solicitudes </p>
                <form class="Filters_Form"  @submit.prevent="handleSubmit">
                    <div class="Home_Department">
                        <label for="status">Subdelegación:</label>
                        <BaseSelect
                        v-model="department"
                        custom-class="Home_StatusSelection"
                        label=""
                        placeholder="Selecciona una opción"
                        :options="departments"
                        />
                    </div>
                    <div class="Home_Type">
                        <label for="status">Tipo:</label>
                        <BaseSelect
                        v-model="type"
                        label=""
                        placeholder="Selecciona una opción"
                        :options="types"
                        />
                    </div>  
                    <div class="Home_OnlyPending">
                        <label for="status">Mostrar también las incidencias resueltas</label>
                        <BaseCheckbox
                            v-model="showResolved"
                            name="onlyPending"
                            customClass="Home_OnlyPendingCheckbox"
                        />
                    </div>

                    <input type="search" class="InputField" placeholder="Filtrar asuntos…" @input="horizontalFilteringInputChanged"/>
                    
                    <div class="Home_Submit">
                        <BaseButton type="submit" variant="primary"> Aplicar filtros </BaseButton>
                    </div>
                </form>
            </BaseCard>
            
            <!-- Retrieved Forms Section -->
            <div class="Home_Forms" top bottom>
                <BaseCard customClass="Home_Forms_ExpandableHeader" top>
                    <p class="Home_Big_Text" style="margin:0px"> Se han encontrado {{ petitions.length }} solicitudes </p>
                </BaseCard>

                <BaseCard
                        v-for="petition, index in petitions"
                        :key="petition.id || petition.request_id"
                        class="PetitionCard"
                        style="width: 100%;"
                        :bottom="index == (petitions.length - 1)"
                    >

                    <!-- Header: Subject -->
                    <div class="PetitionHeader" @click="petition.expanded = !petition.expanded">
                        <div class="FormTitleWrapper"> 
                            <h3 class="PetitionSubject">{{ petition.subject }}</h3>
                            <p class="PetitionDepartment"> {{petition.department}} </p>
                        </div>
                        <span class="ToggleIndicator">
                            {{ petition.expanded ? '▲' : '▼' }}
                        </span>
                    </div>

                    <transition name="collapse">
                        <div class="PetitionDescription" v-if="petition.expanded">
                            <p style="margin: 0px; margin-top: 10px; overflow-wrap: break-word; word-break: break-word; hyphens: auto;">{{ petition.description }}</p>
                        </div>
                    </transition>

                    <div class="ResolvePetitionDiv">
                        <BaseButton v-if="isAdmin" variant="danger" v-on:click="deletePetition(petition.type, parseInt(petition.request_id))"> Eliminar solicitud </BaseButton>
                        <BaseButton v-if="!petition.solved" variant="primary" v-on:click="markAsResolved(petition.type, parseInt(petition.request_id))"> Marcar como resuelta </BaseButton>
                    </div>
                </BaseCard>
            </div>
        </div>

        <div class="BottomSearch" v-if="isOnMobile">
            <BaseSearchComponent style="z-index: 999999999;" :inputChanged="filterPetitions" :showMobileSettings="(data: boolean) => { showMobileFilters = data; }"></BaseSearchComponent>

            <BaseFilters
                :show="showMobileFilters" 
                @hide="() => { showMobileFilters = false; }" 
                :departments="departments" :types="types"
                @changeDepartments="(val) => { department = val; handleSubmit(); }"
                @changeResolved="(val) => { showResolved = val; handleSubmit(); }"
                @changeType="(val) => { type = val; handleSubmit(); }"/>
        </div>
    </BasePage>
</template>

<style scoped> 
    .Home_Big_Text {
        font-family: 'Montserrat', sans-serif;
        font-size: large;
        font-weight: bold;
    }

    /* Filters div */
    .Home_Filters {
        box-sizing: border-box;
        
        color: black;
        text-align: center;
        padding: 20px;
        
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: flex-start;

        height: 340px;
        min-width: 400px;
        width: auto;
        
    }

    .Filters_Form {
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        min-width: 80%;
        gap: 5px
    }
    
    .Home_Department {
        width: 100%;
        
        display: flex;
        flex-direction: row;
        justify-content: space-between;
        align-items: center;
        gap: 10px;
        
        margin-bottom: 10px;
    }

    .Home_Type {
        width: 100%;
        
        display: flex;
        flex-direction: row;
        justify-content: space-between;
        align-items: center;
        gap: 10px;
        
        margin-bottom: 10px;
    }

    .Home_StatusSelection {
        width: 50%;
        margin-left: 5px;
        gap: 10px;
    }
    
    .Home_OnlyPending {
        width: 100%;
        
        display: flex;
        flex-direction: row;
        justify-content: space-between;
        align-items: center;
        gap: 10px;
        
        margin-bottom: 10px;
    }

    /* Filtered forms */
    .Home_Forms_ExpandableHeader{
        width: 100%;
        display: flex;
        flex-direction: row;
        justify-content: center;
        align-items: center;
        margin-bottom: 10px;
        box-sizing: border-box;
        
        cursor: pointer;
    }
    
    .Home_Forms {
        box-sizing: border-box;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        
        margin-bottom: 20px;
        flex: 1;
        max-width: 100%;
        box-sizing: border-box;
    }

    .Home_Filters_Horizontal {
        position: sticky;
        top: 20px;
    }
    
    .Home_PetitionsList {
        width: 100%;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
    }

    @media (orientation: portrait) {
        .PetitionCard {
            flex-direction: column;
        }
    }
    @media (orientation: landscape) {
        .PetitionCard {
            flex-direction: row;
        }
    }

    .PetitionCard {
        display: flex;
        flex-direction: column;
        padding: 15px;
        margin-bottom: 15px;
        width: 90%;
        box-sizing: border-box;
    }

    .PetitionHeader {
        display: flex;
        justify-content: space-between;
        align-items: center;
        cursor: pointer;
    }

    .FormTitleWrapper {
        width: 90%;
    }
    
    .PetitionSubject {
        font-size: 1.2em;
        font-weight: bold;
        margin: 0px;

        white-space: nowrap; 
        overflow: hidden;
        text-overflow: ellipsis;
    }

    .ToggleIndicator {
        font-size: 1em;
    }
    
    .PetitionSubtitle {
        font-size: 0.9em;
        color: var(--text-secondary);
        margin-top: 5px;
        margin-bottom: 0px;
    }

    .PetitionDescription {
        margin-top: 0px;
        font-size: 0.95em;
        color: var(--text-primary);

        border-top: 2px solid grey;
    }
    
    .DescriptionHeader {
        margin-top: 0px;
    }
    
    .Cards_SubtitleText {
        margin-top: 0px;
        margin-bottom: 2px;
    }

    .FormWrapper {
        width: 90%;
        height: 100%;
        display:flex;
        flex-direction: row;
        gap: 20px;

        box-sizing: border-box;

        @media(orientation: portrait) {
            width: 95%;
        }
    }
    
    /* Description transition */
    .collapse-enter-from,
    .collapse-leave-to {
        max-height: 0;
        opacity: 0;
        overflow: hidden;
    }
    
    .collapse-enter-to,
    .collapse-leave-from {
        max-height: 500px; /* max expected height of description */
        opacity: 1;
    }
    
    .collapse-enter-active,
    .collapse-leave-active {
        transition: all 0.3s ease;
    }

    .ResolvePetitionDiv {
        display: flex;
        flex-direction: row-reverse;
        justify-content: space-between;
        
        @media (orientation: portrait) and (max-width: 500px) {
            flex-direction: column-reverse;
            gap: 10px;
        }
    }
    
    .BottomSearch {
        position: absolute;
        bottom: 2dvh;
        left: 0px;
        width: 100dvw;
        height: 6dvh;
    }

    .PetitionDepartment {
        margin: 0px;
        font-style: italic;
        font-size: 12px;
    }

    .InputField {
        margin-bottom: 10px;
        border: 1px solid #ccc;
        background-color: white;
        border-radius: 8px;
        width: 100%;
        padding-top: 5px;
        padding-bottom: 5px;
        color: black;
    }
</style>