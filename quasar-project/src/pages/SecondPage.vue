<template>
  <q-page class="fk-schedule-page q-px-md q-py-xl">
    <div class="fk-container">
      <div class="q-mb-xl">
        <div class="fk-eyebrow q-mb-sm">Hämeenlinna Dojo</div>
        <h1 class="fk-section-title q-my-none">Training Schedule</h1>
        <p class="text-body1 fk-muted q-mt-sm q-mb-none">
          Overview of our weekly class structure. Contact the dojo to confirm current session times,
          seasonal adjustments, and trial class availability.
        </p>
      </div>

      <div class="row q-col-gutter-md q-mb-xl">
        <div v-for="group in classGroups" :key="group.title" class="col-12 col-sm-6 col-lg-3">
          <q-card flat class="fk-surface-card full-height q-pa-lg">
            <div class="text-overline fk-subtle q-mb-xs">{{ group.level }}</div>
            <div class="text-h6 text-weight-bold text-white q-mb-sm">{{ group.title }}</div>
            <p class="text-body2 fk-muted q-mb-md">{{ group.description }}</p>
            <q-separator dark class="q-mb-md fk-divider" />
            <div class="text-caption fk-subtle">Focus: {{ group.focus }}</div>
          </q-card>
        </div>
      </div>

      <q-btn
        unelevated
        no-caps
        class="fk-btn-primary q-px-lg"
        to="/"
        icon="arrow_back"
        label="Back to Home"
      />
    </div>
  </q-page>
</template>

<script setup>
const classGroups = [
  {
    level: 'Children Program',
    title: "Children's Karate",
    description:
      'Engaging, structured classes introducing basic karate stances, balance, coordination, and dojo etiquette in a safe environment.',
    focus: 'Motor skills, respect, listening & fun basics',
  },
  {
    level: 'Youth Program',
    title: 'Youth & Juniors',
    description:
      'Progressive karate classes emphasizing discipline, confidence, physical fitness, and controlled partner technique.',
    focus: 'Kihon, Kata, agility & partner drills',
  },
  {
    level: 'Open Level',
    title: 'Beginners & Fundamentals',
    description:
      'Ideal starting point for adults and newcomers learning stances, strikes, blocks, and dojo discipline from day one.',
    focus: 'Kihon, balance, conditioning & introductory Kata',
  },
  {
    level: 'General / Advanced',
    title: 'All Ranks & Kumite',
    description:
      'Higher-intensity sessions refining traditional Kata, power generation, stamina, and controlled sparring.',
    focus: 'Kata, combinations, conditioning & Kumite',
  },
]
</script>

<style lang="scss" scoped>
.fk-schedule-page {
  background: $dark-page;
  color: $fk-offwhite;
  min-height: inherit;
}

.fk-muted {
  color: $fk-muted;
}

.fk-subtle {
  color: $fk-subtle;
}

.fk-divider {
  background: $fk-border;
}
</style>
