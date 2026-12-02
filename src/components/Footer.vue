
<script setup lang="ts">
const currentYear = new Date().getFullYear()
</script>

<template>
    <div class="sw-text sw-text-dark footer">
        <br/>
        <div class="footer-line">
            ------------------------------------------------------------------------------------------------------------------------------------------------
        </div>

        <div class="footer-content">
            <span>vladimirkupryukhin@gmail.com</span>
            <a class="link-color" href="https://www.linkedin.com/in/vladimirkup/">https://www.linkedin.com/in/vladimirkup/</a>
        </div>
        <br/>
    </div>
</template>

<style scoped>

.sw-text-dark{
    color: #999;
    font-size: 0.85rem;
}

.footer-line {
    color: #555;
    overflow: hidden;
    white-space: nowrap;
    margin-bottom: 10px;
    justify-content: center;
    display: flex;
}

.footer-content {
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 8px;
}

.link-color {
    text-decoration: none;
    color: #999;
}

</style>
