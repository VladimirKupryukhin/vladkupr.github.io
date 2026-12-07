<script setup lang="ts">
import { ref, onMounted, onUnmounted, nextTick, useTemplateRef } from 'vue'

const slotWrapper = useTemplateRef<HTMLElement>('slotWrapper')

const topborderText = ref('')
const heightBorderText = ref('')

function recalcBorder() {
    if (!slotWrapper.value) return

    // Get body font size
    const bodyFontSize = parseFloat(
        getComputedStyle(document.body).fontSize
    )

    // Calculate character dimensions relative to font size
    const dashWidthPx = bodyFontSize * 0.54
    const pipeHeightPx = bodyFontSize * 0.9

    const rect = slotWrapper.value.getBoundingClientRect()

    const dashQuantity = Math.floor(rect.width / dashWidthPx)
    topborderText.value = "+" + '-'.repeat(dashQuantity) + "+"

    const pipeQuantity = Math.floor(rect.height / pipeHeightPx)
    heightBorderText.value = '|\n'.repeat(pipeQuantity)
}

onMounted(async () => {
    await nextTick()

    if (!slotWrapper.value) return

    const images = Array.from(
        slotWrapper.value.querySelectorAll('img')
    )

    await Promise.all(
        images.map(img => img.decode().catch(() => {}))
    )

    await new Promise(resolve => requestAnimationFrame(resolve))

    recalcBorder()
})

onMounted(() => window.addEventListener('resize', recalcBorder))
onUnmounted(() => window.removeEventListener('resize', recalcBorder))
</script>


<template>
    <div class="ddebug-div-border master-container">
        <div class="master-center">
            <pre ref="topborder">{{ topborderText }}</pre>
        </div>

        <div ref="middle" class="horizontal-div master-center">
            <div class="master-center side-middle-align">
                <pre ref="leftvertical">{{ heightBorderText }}</pre>
            </div>
            <div ref="slotWrapper">
                <slot></slot>
            </div>
            <div class="master-center side-middle-align">
                <pre  ref="rightvertical">{{ heightBorderText }}</pre>
            </div>
        </div>

        <div class="master-center">
            <pre ref="bottomborder">{{ topborderText }}</pre>
        </div>


    </div>
</template>



<style scoped>
.master-container {
    /* display: inline-block; */
    /* width: fit-content; */
    /* height: fit-content; */
}

.side-middle-align{
    align-items: center;
}


.horizontal-div
{
    align-items: center;
}

pre {
    margin: 0;
    padding: 0;
    line-height: 1;
    font-family: monospace;
    white-space: pre;
}

</style>