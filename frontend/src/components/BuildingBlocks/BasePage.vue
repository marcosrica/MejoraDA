<script setup lang="ts">
    import { onMounted, ref } from 'vue';
    import Header from './Header.vue';
    import PetitionMaker from '../../Utilities/PetitionMaker';
    import BaseNotAuth from '../BaseComponents/BaseNotAuth.vue';

    const props = defineProps<{
        showContent: boolean,
        customWidthMax?: string,
        customWidthMed?: string,
        customWidthMin?: string,
    }>()

    const petitionMaker:PetitionMaker = new PetitionMaker();

    //Tracks wether the user is privileged, to know if it should show the menu
    const allowedUser = ref(false); 
    const adminUser = ref(false);
    const showHamburgerMenu = ref(false);

    const showHideHamburgerMenu = ():void => {
        showHamburgerMenu.value = !showHamburgerMenu.value;
    }

    const getPrivileged = async () => {
        const response = await petitionMaker.makeGetPetition("/api/auth/amIPrivileged");
        allowedUser.value = response.status == 200;

        if (allowedUser.value) {
            const adminResponse = await petitionMaker.makeGetPetition("/api/auth/amIAdmin");
            adminUser.value = adminResponse.status == 200;
        }
    };

    onMounted(async () => {
        await getPrivileged();
        console.log(allowedUser);
    });
</script>

<template>
    <div class="Home_background">
        <Header :isAuth="allowedUser" :isAdmin="adminUser" :showHamburgerMenu="showHamburgerMenu" :enableHamburguerMenu="showHideHamburgerMenu"/>

        <div class="Home_content_wrapper" 
            :style="{
                '--custom-width-max': (customWidthMax != '' ? customWidthMax : '60%'),
                '--custom-width-med': (customWidthMed != '' ? customWidthMed : '80%'), // 80%
                '--custom-width-min': (customWidthMin != '' ? customWidthMin : '90%'), // 90%
            }"
        >
            <div class="HamburgerMenuBlackout" v-if="showHamburgerMenu" v-on:click="showHideHamburgerMenu" />

            <!-- Content area -->
            <div class="Home_content">
                <slot v-if="props.showContent" />
                <BaseNotAuth v-else />
            </div>

            <!-- Toggle menu that sits on top of the content -->
            
            <!--
            <BaseMenu :visible="allowedUser" :privileged="allowedUser" :admin="true"/>
            
            
            <LoginMenuFloating :visible="!loggedIn"></LoginMenuFloating>
            -->
        </div>
    </div>
</template>

<style scoped>
    .Home_background {
        height: 100dvh;
        width: 100dvw;
        
        display: flex;
        flex-direction: column;
        
        background-color: var(--page-background);
    }

    .Home_content_wrapper {
        box-sizing: border-box;
        width: 100%;
        padding-top: 10dvh;
        box-sizing: border-box;
        height: 100dvh;
        
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: flex-start;
        
        overflow-y: auto;
    }

    .Home_content {
        /* Width and height */
        box-sizing: border-box;
        height: auto;
        
        /* Margins */
        padding-top: 20px;
        padding-left: 5px;
        padding-right: 5px;
        padding-bottom: 80px;

        display: flex;
        flex-direction: column;
        justify-content: flex-start;
        align-items: center;
        
        @media (orientation: landscape) {
            @media (max-width: 1000px) {
                width: var(--custom-width-min);
            }
            @media (max-width: 1450px) {
                width: var(--custom-width-med);
            }
            @media (min-width: 1451px) {
                width: var(--custom-width-max);
            }
        }
        @media (orientation: portrait) {
            width: 100%;
            padding-left: 0px;
            padding-right: 0px;
        }
    }

    .HamburgerMenuBlackout {
        width: 100%;
        height: 100%;
        
        position: fixed;
        bottom: 0px;
        
        background-color: rgba(0, 0, 0, 0.663);
        backdrop-filter: blur(5px);
        animation: 0.5s ease-in;
        
        z-index: 10;
    }
</style>