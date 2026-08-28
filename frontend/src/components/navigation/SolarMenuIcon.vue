<template>
  <span class="solar-menu-icon" aria-hidden="true" v-html="iconMarkup"></span>
</template>

<script setup>
import { computed } from 'vue'
import chartSquare from '../../assets/icons/solar-bold/chart-square.svg?raw'
import clipboardCheck from '../../assets/icons/solar-bold/clipboard-check.svg?raw'
import notebookBookmark from '../../assets/icons/solar-bold/notebook-bookmark.svg?raw'
import questionSquare from '../../assets/icons/solar-bold/question-square.svg?raw'
import settings from '../../assets/icons/solar-bold/settings.svg?raw'
import shieldUser from '../../assets/icons/solar-bold/shield-user.svg?raw'
import structure from '../../assets/icons/solar-bold/structure.svg?raw'
import userId from '../../assets/icons/solar-bold/user-id.svg?raw'
import usersGroupRounded from '../../assets/icons/solar-bold/users-group-rounded.svg?raw'
import videoLibrary from '../../assets/icons/solar-bold/video-library.svg?raw'
import widgetFive from '../../assets/icons/solar-bold/widget-5.svg?raw'

const props = defineProps({
  name: {
    type: String,
    required: true
  }
})

const icons = {
  dashboard: widgetFive,
  academic: structure,
  courses: notebookBookmark,
  videos: videoLibrary,
  questions: questionSquare,
  students: usersGroupRounded,
  assignments: clipboardCheck,
  reports: chartSquare,
  users: userId,
  roles: shieldUser,
  settings
}

const iconMarkup = computed(() => icons[props.name] || widgetFive)
</script>
