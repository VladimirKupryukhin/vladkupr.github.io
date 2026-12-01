
<script setup lang="ts">
import AsciiBorder from "../components/AsciiBorder.vue"

interface Project {
    title: string;
    category: string;
    year: string;
    image: string;
    description: string;
    route?: string;
}

const projects: Project[] = [
    {
        title: "Bench Power Supply from a Computer ATX PSU",
        category: "PERSONAL",
        year: "2026",
        image: "/images/atxpsu.jpg",
        description: "A fun project using a leftover ATX PSU to act as an additional bench power supply",
        route: "/projects/atxpsu"
    },
    {
        title: "TrickFire 'Motherboard' PCB",
        category: "ELECTRONICS | PCB",
        year: "2025",
        image: "images/motherboard.jpg",
        description: "A board to host a bunch of motors for the robotics team",
        route: "/projects/tfrmotherboard"
    },
    {
        title: "Crane Aerospace Capstone",
        category: "ELECTRONICS | PCB",
        year: "2024-2025",
        image: "/images/craneaero_front.jpg",
        description: "Capstone about air-burn-in certification feasbility",
        route: "/projects/craneaerospace"
    },

    {
        title: "Robotics Projects",
        category: "ROBOTICS",
        year: "2023",
        image: "/images/robotics.jpg",
        description: "Hardware and software development for robotics."
    }
];


</script>

<template>
<div class="project-page">
    <br/>
    <div class="project-grid">
    <RouterLink
        v-for="project in projects"
        :key="project.title"
        :to="project.route || '#'"
        class="project">
        <div class="project-image">
        <img :src="project.image" :alt="project.title" />
        </div>
        
        <div class="project-info">
        <div class="project-heading">
            <span class="project-title">{{ project.title }}</span>
            <span class="project-year">{{ project.year }}</span>
        </div>

        <div class="project-description">
            {{ project.description }}
        </div>

        <div class="project-category">
            [ {{ project.category }} ]
        </div>
        </div>
    </RouterLink>
    </div>
</div>
</template>

<style scoped>

.project-page {
width: 100%;
font-family: monospace;
color: white;
}

.page-heading {
display: flex;
justify-content: space-between;
color: #999;
border-bottom: 1px solid #444;
padding-bottom: 10px;
margin-bottom: 20px;
}

.project-grid {
display: grid;
grid-template-columns: repeat(2, minmax(0, 1fr));
gap: 28px 20px;
}

.project {
color: inherit;
text-decoration: none;
min-width: 0;
}

.project-image {
width: 100%;
aspect-ratio: 4 / 3;
overflow: hidden;
background: #171717;
}

.project-image img {
width: 100%;
height: 100%;
object-fit: cover;
display: block;
transition: opacity 0.2s ease;
}

.project:hover .project-image img {
opacity: 0.75;
}

.project-info {
padding-top: 10px;
}

.project-heading {
display: flex;
justify-content: space-between;
gap: 10px;
}

.project-title {
font-weight: bold;
}

.project-year {
color: #888;
flex-shrink: 0;
}

.project-description {
color: #aaa;
margin-top: 5px;
font-size: 0.9em;
}

.project-category {
color: #6eaaa0;
margin-top: 8px;
font-size: 0.8em;
}

@media (max-width: 600px) {
.project-grid {
    grid-template-columns: 1fr;
    gap: 24px;
}
}
</style>



<!--script lang="ts">

</script>


<template>
    <div>
        
    </div>
</template-->


<!--script setup lang="ts">
interface Milestone {
  date: string;
  title: string;
  description: string;
  color: string;
}

const milestones: Milestone[] = [
  {
    date: "Nov 2026",
    title: "Started Handheld O-Scope Project",
    description: "Personal electronics project.",
    color: "orange"
  },
  {
    date: "Aug 2026",
    title: "Completed ATX PSU Project",
    description: "Designed and built an ATX power supply.",
    color: "cyan"
  },
  {
    date: "Jun 2026",
    title: "Started ATX PSU Project",
    description: "Began designing a custom ATX power supply.",
    color: "cyan"
  },
  {
    date: "Mar 2025",
    title: "Graduation!",
    description: "Graduated with a Computer Engineering degree.",
    color: "purple"
  },
  {
    date: "Feb 2025",
    title: "Completed TrickFire Motherboard",
    description: "Finished the custom motherboard project.",
    color: "cyan"
  },
  {
    date: "Sep 2023",
    title: "Became President",
    description: "Became president of TrickFire Robotics.",
    color: "green"
  },
  {
    date: "Feb 2023",
    title: "Became Software Lead",
    description: "Started leading software development.",
    color: "green"
  },
  {
    date: "Sep 2021",
    title: "Joined TrickFire Robotics",
    description: "Joined the university robotics organization.",
    color: "green"
  }
];
</script>

<template>
  <div class="timeline">
    <div
      v-for="(item, index) in milestones"
      :key="item.title"
      class="milestone"
    >
      <div class="timeline-line">
        <span :style="{ color: item.color }">●</span>
        <span v-if="index !== milestones.length - 1">│</span>
      </div>

      <div class="milestone-content">
        <span class="date">{{ item.date }}</span>
        <span :style="{ color: item.color }">
          {{ item.title }}
        </span>
        <p>{{ item.description }}</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.timeline {
  font-family: monospace;
  color: white;
}

.milestone {
  display: flex;
  gap: 12px;
  min-height: 75px;
}

.timeline-line {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 14px;
  flex-shrink: 0;
  white-space: pre;
}

.timeline-line span:first-child {
  font-size: 12px;
}

.timeline-line span:last-child {
  color: gray;
  flex: 1;
}

.milestone-content {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.date {
  color: gray;
  font-size: 0.85em;
}

.milestone-content p {
  margin: 0 0 20px;
  color: #ccc;
}
</style-->




<!--script setup lang="ts">
// import { ref } from "vue";
// import GenericMarkdownRender from "../components/GenericMarkdownRender.vue";

// const popupVisible = ref(false);
// const popupDescription = ref("");

// function handleTimelineClick(event: MouseEvent) {
//     const target = event.target as HTMLElement;

//     const timelineEvent = target.closest(".timeline-event") as HTMLElement | null;

//     if (!timelineEvent) {
//         console.log("No timeline event found");
//         return;
//     }

//     console.log("Timeline event clicked:", timelineEvent);

//     popupDescription.value =
//         timelineEvent.dataset.description || timelineEvent.innerText;

//     popupVisible.value = true;
// }

// function closePopup() {
//     popupVisible.value = false;
// }

import { ref } from "vue";

let anArray = ["hello", "world", "it", "is", "a", "nice", "day"]
</script>

<template>
    <div class="sw-text grid-wrapper">
    </div>
</template>

<style scoped>
.grid-wrapper{
    display: grid;
    grid-gap: 10px;
    border: 2px solid red;
}


</style-->


<!--template>
    <div class="container sw-text reactive-font" @click="handleTimelineClick">

        <div class="left div-border">
            <GenericMarkdownRender
                markdownfilesource="/markdown/projects/left.md"
                breaks="true"
            />
        </div>

        <div class="middle div-border">
            <GenericMarkdownRender
                markdownfilesource="/markdown/projects/divider.md"
                breaks="true"
            />
        </div>

        <div class="right div-border">
            <GenericMarkdownRender
                markdownfilesource="/markdown/projects/right.md"
                breaks="true"
            />
        </div>

    </div>


    <div v-if="popupVisible" class="popup-overlay" @click.self="closePopup">
        <div class="popup">
            <button class="popup-close" @click="closePopup">×</button>

            <div class="popup-description">
                {{ popupDescription }}
            </div>
        </div>
    </div>
</template-->

<!--style scoped>
.container {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr);
    width: 100%;
    min-width: 0;
    align-items: stretch;
    gap: 1rem;
}

.left {
    min-width: 0;
    overflow: hidden;
    text-align: right;
}

.middle {
    justify-self: center;
    white-space: nowrap;
}

.right {
    min-width: 0;
    overflow: hidden;
    text-align: left;
}

.reactive-font {
    font-size: clamp(5px, 5vw, 20px);
}

/* Popup */
.popup-overlay {
    position: fixed;
    inset: 0;
    z-index: 1000;
    background: rgba(0, 0, 0, 0.7);

    display: flex;
    justify-content: center;
    align-items: center;

    padding: 20px;
}

.popup {
    position: relative;
    background: #181818;
    color: white;
    border: 1px solid #777;
    padding: 30px;
    width: min(500px, 100%);
    max-height: 80vh;
    overflow-y: auto;
}

.popup-close {
    position: absolute;
    top: 5px;
    right: 10px;
    background: none;
    border: none;
    color: white;
    font-size: 28px;
    cursor: pointer;
}

.popup-description {
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}
</style-->
