<template>
  <q-layout view="lHh Lpr lFf">
    <q-header class="fk-header">
      <q-toolbar class="q-px-md">
        <q-btn
          flat
          dense
          round
          icon="menu"
          aria-label="Toggle navigation"
          class="fk-menu-btn"
          @click="toggleLeftDrawer"
        />

        <div class="row items-center no-wrap q-ml-sm cursor-pointer" @click="goHome">
          <div class="fk-crest flex flex-center q-mr-sm">
            <span class="fk-crest-kanji">極</span>
          </div>
          <q-toolbar-title class="fk-brand-title text-weight-bold">
            Fin Kyokushin Karate
          </q-toolbar-title>
        </div>

        <q-space />

        <div class="row items-center q-gutter-sm gt-sm">
          <q-btn
            v-for="item in headerLinks"
            :key="item.label"
            flat
            dense
            no-caps
            :label="item.label"
            class="fk-header-link"
            @click="handleNavClick(item)"
          />
        </div>

        <q-btn
          unelevated
          no-caps
          dense
          label="Join / Schedule"
          to="/second"
          class="fk-btn-primary q-ml-md q-px-md gt-xs"
        />
      </q-toolbar>
    </q-header>

    <q-drawer v-model="leftDrawerOpen" show-if-above dark bordered class="fk-drawer">
      <div class="fk-drawer-brand q-pa-lg">
        <div class="row items-center no-wrap q-mb-sm">
          <div class="fk-crest fk-crest-lg flex flex-center q-mr-md">
            <span class="fk-crest-kanji">極</span>
          </div>
          <div>
            <div class="text-overline fk-drawer-overline">OSU • FINLAND</div>
            <div class="text-subtitle1 text-weight-bold fk-drawer-title">Fin Kyokushin</div>
          </div>
        </div>
        <div class="text-caption fk-drawer-subtitle">
          Children, Youth &amp; Adults • Hämeenlinna
        </div>
      </div>

      <q-separator dark class="fk-divider" />

      <q-list padding class="q-mt-sm">
        <q-item-label header class="fk-drawer-section-label"> Organisation </q-item-label>

        <q-item
          v-for="item in navLinks"
          :key="item.label"
          clickable
          v-ripple
          :to="item.to"
          :exact="item.exact"
          :active="isActiveItem(item)"
          active-class="fk-nav-active"
          class="fk-nav-item q-mx-sm q-mb-xs"
          @click="handleNavClick(item)"
        >
          <q-item-section avatar>
            <q-icon :name="item.icon" size="20px" />
          </q-item-section>

          <q-item-section>
            <q-item-label class="text-weight-medium">{{ item.label }}</q-item-label>
            <q-item-label caption class="fk-nav-caption">{{ item.caption }}</q-item-label>
          </q-item-section>
        </q-item>
      </q-list>

      <div class="fk-drawer-footer q-pa-md q-mt-auto">
        <q-separator dark class="fk-divider q-mb-md" />
        <div class="text-caption fk-drawer-subtitle q-mb-sm">Ready to step onto the tatami?</div>
        <q-btn
          unelevated
          no-caps
          class="fk-btn-primary full-width"
          label="View Training Schedule"
          icon-right="arrow_forward"
          to="/second"
        />
      </div>
    </q-drawer>

    <q-page-container class="fk-page-container">
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { nextTick, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

const navLinks = [
  {
    label: 'Home',
    caption: 'Dojo overview',
    icon: 'home',
    to: '/',
    exact: true,
  },
  {
    label: 'About & Dojo Kun',
    caption: 'Philosophy & values',
    icon: 'menu_book',
    sectionId: 'about-dojo',
  },
  {
    label: 'Programs',
    caption: 'Kihon, Kata & Kumite',
    icon: 'sports_martial_arts',
    sectionId: 'programs',
  },
  {
    label: 'Training Schedule',
    caption: 'Classes & timetable',
    icon: 'event',
    to: '/second',
    exact: true,
  },
  {
    label: 'Belts & Grading',
    caption: 'Kyu & Dan progression',
    icon: 'military_tech',
    sectionId: 'belts-grading',
  },
  {
    label: 'FAQ',
    caption: 'New student guide',
    icon: 'help_outline',
    sectionId: 'faq',
  },
  {
    label: 'Contact / Dojo',
    caption: 'Hämeenlinna location & info',
    icon: 'location_on',
    sectionId: 'contact-dojo',
  },
]

const headerLinks = [
  { label: 'About', sectionId: 'about-dojo' },
  { label: 'Programs', sectionId: 'programs' },
  { label: 'Grading', sectionId: 'belts-grading' },
  { label: 'Contact', sectionId: 'contact-dojo' },
]

const leftDrawerOpen = ref(false)
const activeSection = ref('')

function toggleLeftDrawer() {
  leftDrawerOpen.value = !leftDrawerOpen.value
}

function goHome() {
  activeSection.value = ''
  if (route.path !== '/') {
    router.push('/')
  } else {
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}

function isActiveItem(item) {
  if (item.sectionId) {
    return route.path === '/' && activeSection.value === item.sectionId
  }
  if (item.to === '/') {
    return route.path === '/' && !activeSection.value
  }
  return route.path === item.to
}

async function handleNavClick(item) {
  if (!item.sectionId) {
    activeSection.value = ''
    return
  }

  activeSection.value = item.sectionId
  if (route.path !== '/') {
    await router.push('/')
    await nextTick()
  }

  const target = document.getElementById(item.sectionId)
  if (target) {
    target.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}
</script>

<style lang="scss" scoped>
.fk-header {
  background: rgba($fk-charcoal, 0.92);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid $fk-border;
  color: $fk-white;
}

.fk-menu-btn {
  color: $fk-white;
}

.fk-brand-title {
  letter-spacing: 0.04em;
  text-transform: uppercase;
  font-size: 0.98rem;
  color: $fk-white;
}

.fk-crest {
  width: 30px;
  height: 30px;
  border: 1px solid $fk-border-strong;
  background: $fk-surface-elevated;
  border-radius: 50%;
  flex-shrink: 0;
}

.fk-crest-lg {
  width: 40px;
  height: 40px;
}

.fk-crest-kanji {
  font-size: 0.95rem;
  font-weight: 700;
  color: $fk-white;
  line-height: 1;
}

.fk-header-link {
  color: $fk-muted;
  font-size: 0.85rem;
  font-weight: 500;
  letter-spacing: 0.03em;
  padding: 4px 10px;
  transition: color 0.2s ease;

  &:hover {
    color: $fk-white;
  }
}

.fk-page-container {
  background: $dark-page;
}

:deep(.q-drawer),
:deep(.fk-drawer) {
  background: $fk-charcoal;
  color: $fk-offwhite;
  display: flex;
  flex-direction: column;
}

:deep(.q-drawer--bordered) {
  border-right: 1px solid $fk-border;
}

.fk-drawer-brand {
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.06) 0%, transparent 100%);
}

.fk-drawer-overline {
  color: $fk-muted;
  letter-spacing: 0.16em;
  line-height: 1.2;
}

.fk-drawer-title {
  color: $fk-white;
}

.fk-drawer-subtitle {
  color: $fk-subtle;
  line-height: 1.45;
}

.fk-drawer-section-label {
  color: $fk-subtle;
  font-size: 0.68rem;
  font-weight: 700;
  letter-spacing: 0.18em;
  text-transform: uppercase;
}

.fk-divider {
  background: $fk-border;
}

.fk-nav-item {
  color: $fk-muted;
  border-radius: 4px;
  border-left: 2px solid transparent;
  transition:
    background-color 0.18s ease,
    color 0.18s ease,
    border-color 0.18s ease;

  :deep(.q-icon) {
    color: $fk-muted;
  }

  &:hover {
    background: rgba(255, 255, 255, 0.08);
    color: $fk-white;

    :deep(.q-icon) {
      color: $fk-white;
    }
  }
}

.fk-nav-caption {
  color: $fk-subtle;
}

.fk-nav-active {
  background: rgba(255, 255, 255, 0.13);
  color: $fk-white;
  border-left-color: $fk-white;

  :deep(.q-icon) {
    color: $fk-white;
  }

  .fk-nav-caption {
    color: $fk-offwhite;
  }
}

.fk-drawer-footer {
  margin-top: auto;
}
</style>
