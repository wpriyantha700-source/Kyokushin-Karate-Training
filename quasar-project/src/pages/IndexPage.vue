<template>
  <q-page class="fk-page">
    <!-- Hero Section (Dramatic Full-Bleed Soft Charcoal) -->
    <section class="fk-hero">
      <img :src="heroImage" alt="Kyokushin karate straight punch in dojo" class="fk-hero-bg" />
      <div class="fk-hero-overlay" />

      <div class="fk-container fk-hero-content q-px-md">
        <div class="fk-hero-copy">
          <div class="fk-hero-badge q-mb-md">
            <span class="fk-badge-kanji">極真</span>
            <span>Hämeenlinna • Finland</span>
          </div>

          <h1 class="fk-hero-title q-my-none">
            Fin Kyokushin<br />
            <span class="fk-hero-title-secondary">Karate</span>
          </h1>

          <p class="fk-hero-subtitle q-mt-lg q-mb-xl">
            Traditional full-contact Kyokushin karate built on discipline, quiet strength, and
            relentless perseverance. Dedicated classes for children, youth, and adults in
            Hämeenlinna.
          </p>

          <div class="row items-center q-gutter-sm">
            <q-btn
              unelevated
              no-caps
              size="md"
              class="fk-btn-primary q-px-lg q-py-sm"
              label="Training Schedule"
              icon-right="arrow_forward"
              to="/second"
            />
            <q-btn
              flat
              no-caps
              size="md"
              class="fk-btn-outline q-px-lg q-py-sm"
              label="Explore the Dojo"
              @click="scrollToSection('about-dojo')"
            />
          </div>
        </div>
      </div>

      <div class="fk-hero-bottom-line" />
    </section>

    <!-- Key Highlights Bar -->
    <section class="fk-stats-bar">
      <div class="fk-container">
        <div class="row">
          <div
            v-for="stat in highlights"
            :key="stat.label"
            class="col-6 col-md-3 fk-stat-cell q-pa-lg"
          >
            <div class="fk-stat-value">{{ stat.value }}</div>
            <div class="fk-stat-label">{{ stat.label }}</div>
          </div>
        </div>
      </div>
    </section>

    <!-- About & Dojo Kun -->
    <section id="about-dojo" class="fk-section fk-anchor q-px-md">
      <div class="fk-container">
        <div class="row items-center q-col-gutter-xl">
          <div class="col-12 col-md-6">
            <div class="fk-photo-frame">
              <img
                :src="dojoImage"
                alt="Karate students practicing synchronized kata in a Nordic dojo"
                class="fk-mono-photo full-width fk-aspect-4-3"
              />
              <div class="fk-photo-caption row items-center justify-between q-px-md q-py-sm">
                <span>Hämeenlinna Dojo</span>
                <span class="fk-subtle">Nordic Full-Contact Tradition</span>
              </div>
            </div>
          </div>

          <div class="col-12 col-md-6">
            <div class="fk-eyebrow q-mb-sm">About the Organisation</div>
            <h2 class="fk-section-title q-mt-none q-mb-md">
              Built on character, not just technique.
            </h2>
            <p class="text-body1 fk-body-text q-mb-lg">
              Fin Kyokushin Karate brings the discipline and spirit of Kyokushin to Hämeenlinna.
              Whether you are stepping onto the tatami for the very first time or deepening years of
              martial arts experience, our dojo provides structured, respectful, and physically
              rewarding training for children, youth, and adults alike.
            </p>

            <div class="fk-eyebrow q-mb-sm">Dojo Kun — Guiding Principles</div>
            <div class="row q-col-gutter-sm">
              <div v-for="principle in dojoPrinciples" :key="principle.num" class="col-12 col-sm-6">
                <div class="fk-principle-card q-pa-md full-height">
                  <div class="fk-principle-num q-mb-xs">{{ principle.num }}</div>
                  <div class="text-subtitle2 text-weight-bold text-white q-mb-xs">
                    {{ principle.title }}
                  </div>
                  <div class="text-caption fk-subtle">{{ principle.text }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Core Training Programs -->
    <section id="programs" class="fk-section fk-section-alt fk-anchor q-px-md">
      <div class="fk-container">
        <div class="row items-end justify-between q-mb-xl q-col-gutter-md">
          <div class="col-12 col-md-8">
            <div class="fk-eyebrow q-mb-sm">Training Curriculum</div>
            <h2 class="fk-section-title q-my-none">Three Pillars of Kyokushin</h2>
          </div>
          <div class="col-12 col-md-4 text-left text-md-right">
            <span class="text-body2 fk-subtle"> Progressive methodology for every belt level </span>
          </div>
        </div>

        <div class="row q-col-gutter-lg q-mb-xl">
          <div v-for="pillar in trainingPillars" :key="pillar.title" class="col-12 col-md-4">
            <q-card flat class="fk-program-card full-height column">
              <div class="fk-card-image-wrap">
                <img
                  :src="pillar.image"
                  :alt="pillar.alt"
                  class="fk-mono-photo full-width fk-aspect-4-3 fk-card-img"
                />
                <span class="fk-card-index">{{ pillar.index }}</span>
              </div>

              <q-card-section class="col q-pa-lg">
                <div class="row items-baseline justify-between q-mb-xs">
                  <div class="text-h5 text-weight-bold text-white">{{ pillar.title }}</div>
                  <div class="text-caption fk-subtle text-uppercase">{{ pillar.kanji }}</div>
                </div>
                <div class="text-overline fk-muted q-mb-sm">{{ pillar.subtitle }}</div>
                <p class="text-body2 fk-body-text q-mb-none">{{ pillar.description }}</p>
              </q-card-section>
            </q-card>
          </div>
        </div>

        <!-- Children, Youth & Adult Tracks -->
        <div class="row q-col-gutter-md">
          <div v-for="track in trainingTracks" :key="track.title" class="col-12 col-md-4">
            <div class="fk-surface-card q-pa-lg full-height">
              <div class="row items-center justify-between q-mb-sm">
                <div class="fk-eyebrow">{{ track.tag }}</div>
                <q-icon :name="track.icon" size="22px" color="white" />
              </div>
              <div class="text-h6 text-weight-bold text-white q-mb-sm">{{ track.title }}</div>
              <p class="text-body2 fk-body-text q-mb-md">{{ track.description }}</p>
              <div class="row q-gutter-xs">
                <span v-for="item in track.focus" :key="item" class="fk-chip">
                  {{ item }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Belts & Grading -->
    <section id="belts-grading" class="fk-section fk-anchor q-px-md">
      <div class="fk-container">
        <div class="row items-end justify-between q-mb-xl q-col-gutter-md">
          <div class="col-12 col-md-8">
            <div class="fk-eyebrow q-mb-sm">Belts &amp; Grading</div>
            <h2 class="fk-section-title q-my-none">Kyu to Dan Progression</h2>
          </div>
          <div class="col-12 col-md-4 text-left text-md-right">
            <span class="text-body2 fk-subtle">
              Evaluations in Kihon, Kata, conditioning &amp; Kumite
            </span>
          </div>
        </div>

        <div class="row q-col-gutter-sm q-mb-lg">
          <div v-for="rank in beltRanks" :key="rank.grade" class="col-6 col-sm-4 col-md-2">
            <div class="fk-belt-card q-pa-md full-height">
              <div class="fk-belt-swatch q-mb-md" :class="rank.swatchClass" />
              <div class="text-caption fk-subtle text-uppercase">{{ rank.kyu }}</div>
              <div class="text-subtitle2 text-weight-bold text-white">{{ rank.grade }}</div>
              <div class="text-caption fk-muted q-mt-xs">{{ rank.note }}</div>
            </div>
          </div>
        </div>

        <div class="fk-surface-card q-pa-lg">
          <div class="row items-center q-col-gutter-md">
            <div class="col-12 col-md-9">
              <div class="text-subtitle1 text-weight-bold text-white q-mb-xs">
                Structured, Earned Advancement
              </div>
              <p class="text-body2 fk-body-text q-mb-none">
                Gradings measure technical accuracy, mental composure, physical endurance, and dojo
                etiquette. Advancement follows consistent attendance and readiness across all core
                pillars—not shortcuts.
              </p>
            </div>
            <div class="col-12 col-md-3 text-left text-md-right">
              <q-btn
                flat
                no-caps
                class="fk-btn-outline q-px-md"
                label="See Schedule"
                icon-right="event"
                to="/second"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Dojo Leadership -->
    <section class="fk-section fk-section-alt q-px-md">
      <div class="fk-container">
        <div class="q-mb-xl">
          <div class="fk-eyebrow q-mb-sm">Leadership &amp; Instruction</div>
          <h2 class="fk-section-title q-my-none">Guided by Experience</h2>
          <p class="text-body2 fk-subtle q-mt-sm q-mb-none">
            Dedicated instructors committed to technical excellence, safe progression, and Kyokushin
            spirit.
          </p>
        </div>

        <div class="row q-col-gutter-md">
          <div v-for="leader in leadership" :key="leader.role" class="col-12 col-md-4">
            <div class="fk-surface-card q-pa-lg full-height column">
              <div class="row items-center q-mb-md">
                <div class="fk-monogram flex flex-center q-mr-md">
                  {{ leader.mark }}
                </div>
                <div>
                  <div class="text-subtitle1 text-weight-bold text-white">{{ leader.role }}</div>
                  <div class="text-caption fk-subtle">{{ leader.rank }}</div>
                </div>
              </div>
              <p class="text-body2 fk-body-text q-mb-none col">{{ leader.description }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Schedule CTA Banner -->
    <section class="fk-cta-banner q-px-md">
      <div class="fk-container">
        <div class="row items-center justify-between q-col-gutter-lg">
          <div class="col-12 col-md-8">
            <div class="fk-eyebrow q-mb-sm">Begin Training</div>
            <h2 class="fk-cta-title q-my-none">Step onto the tatami in Hämeenlinna.</h2>
            <p class="text-body1 fk-body-text q-mt-sm q-mb-none">
              Check our class structure and training schedule to find the right session for
              children, youth, beginners, or experienced karateka.
            </p>
          </div>
          <div class="col-12 col-md-4 text-left text-md-right">
            <q-btn
              unelevated
              no-caps
              size="md"
              class="fk-btn-primary q-px-xl q-py-sm"
              label="Go to Training Schedule"
              icon-right="arrow_forward"
              to="/second"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- FAQ -->
    <section id="faq" class="fk-section fk-anchor q-px-md">
      <div class="fk-container">
        <div class="row q-col-gutter-xl">
          <div class="col-12 col-md-4">
            <div class="fk-eyebrow q-mb-sm">New Student Guide</div>
            <h2 class="fk-section-title q-mt-none q-mb-sm">Frequently Asked Questions</h2>
            <p class="text-body2 fk-body-text">
              Quick answers for newcomers, parents, and visiting martial artists joining our dojo.
            </p>
          </div>

          <div class="col-12 col-md-8">
            <q-list class="fk-faq-list">
              <q-expansion-item
                v-for="item in faqs"
                :key="item.question"
                dark
                expand-separator
                header-class="fk-faq-header"
                :label="item.question"
              >
                <div class="q-px-md q-pb-md text-body2 fk-body-text">
                  {{ item.answer }}
                </div>
              </q-expansion-item>
            </q-list>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact / Dojo & Footer -->
    <footer id="contact-dojo" class="fk-footer fk-anchor q-px-md">
      <div class="fk-container">
        <div class="row q-col-gutter-xl q-pb-xl">
          <div class="col-12 col-md-5">
            <div class="row items-center no-wrap q-mb-md">
              <div class="fk-footer-crest flex flex-center q-mr-sm">極</div>
              <div class="text-h6 text-weight-bold text-white text-uppercase">
                Fin Kyokushin Karate
              </div>
            </div>
            <p class="text-body2 fk-subtle fk-footer-desc">
              Traditional full-contact Kyokushin karate training for children, youth, and adults in
              Hämeenlinna, Finland. Perseverance, discipline, and mutual respect.
            </p>
          </div>

          <div class="col-12 col-sm-6 col-md-4">
            <div class="fk-eyebrow q-mb-md">Dojo &amp; Contact</div>
            <div class="column q-gutter-sm text-body2 fk-body-text">
              <div class="row items-center no-wrap">
                <q-icon name="location_on" size="18px" class="q-mr-sm fk-subtle" />
                <span>Hämeenlinna, Finland (add official street address)</span>
              </div>
              <div class="row items-center no-wrap">
                <q-icon name="mail" size="18px" class="q-mr-sm fk-subtle" />
                <span>Add official dojo email</span>
              </div>
              <div class="row items-center no-wrap">
                <q-icon name="phone" size="18px" class="q-mr-sm fk-subtle" />
                <span>Add official contact number</span>
              </div>
              <div class="row items-center no-wrap">
                <q-icon name="schedule" size="18px" class="q-mr-sm fk-subtle" />
                <span>See Training Schedule for class hours</span>
              </div>
            </div>
          </div>

          <div class="col-12 col-sm-6 col-md-3">
            <div class="fk-eyebrow q-mb-md">Navigation</div>
            <div class="column q-gutter-xs">
              <a
                class="fk-footer-link"
                href="#about-dojo"
                @click.prevent="scrollToSection('about-dojo')"
              >
                About &amp; Dojo Kun
              </a>
              <a
                class="fk-footer-link"
                href="#programs"
                @click.prevent="scrollToSection('programs')"
              >
                Training Programs
              </a>
              <router-link class="fk-footer-link" to="/second">Training Schedule</router-link>
              <a
                class="fk-footer-link"
                href="#belts-grading"
                @click.prevent="scrollToSection('belts-grading')"
              >
                Belts &amp; Grading
              </a>
              <a class="fk-footer-link" href="#faq" @click.prevent="scrollToSection('faq')">FAQ</a>
            </div>
          </div>
        </div>

        <q-separator dark class="fk-divider" />

        <div class="row items-center justify-between q-py-lg q-gutter-sm">
          <div class="text-caption fk-subtle">
            © {{ currentYear }} Fin Kyokushin Karate — Hämeenlinna, Finland
          </div>
          <div class="text-caption fk-subtle">OSU • Discipline • Respect • Perseverance</div>
        </div>
      </div>
    </footer>
  </q-page>
</template>

<script setup>
import dojoImage from '@/assets/dojo-training.jpg'
import giBeltImage from '@/assets/gi-belt.jpg'
import heroImage from '@/assets/hero-kyokushin.jpg'
import kumiteImage from '@/assets/kumite-bw.jpg'

const currentYear = new Date().getFullYear()

const highlights = [
  { value: 'All Ages', label: 'Children, youth & adults' },
  { value: '3 Pillars', label: 'Kihon • Kata • Kumite' },
  { value: 'Kyu → Dan', label: 'Structured belt progression' },
  { value: 'Hämeenlinna', label: 'Finland Dojo' },
]

const dojoPrinciples = [
  {
    num: '01',
    title: 'Perseverance',
    text: 'Keep moving forward through effort, patience, and consistent training.',
  },
  {
    num: '02',
    title: 'Respect',
    text: 'Honor instructors, training partners, dojo etiquette, and yourself.',
  },
  {
    num: '03',
    title: 'Discipline',
    text: 'Train mind and body with sharp focus inside and outside the dojo.',
  },
  {
    num: '04',
    title: 'Humility',
    text: 'Leave ego at the door and approach every session ready to learn.',
  },
]

const trainingPillars = [
  {
    index: '01',
    title: 'Kihon',
    kanji: '基本',
    subtitle: 'Fundamentals',
    image: giBeltImage,
    alt: 'Folded white cotton karate gi and worn black belt on dark wood',
    description:
      'Build rock-solid stances, strikes, blocks, and kicks with efficient biomechanics, crisp posture, and repeatable power.',
  },
  {
    index: '02',
    title: 'Kata',
    kanji: '型',
    subtitle: 'Forms & Precision',
    image: dojoImage,
    alt: 'Karate students practicing synchronized kata stances',
    description:
      'Practice traditional sequences that sharpen balance, breathing control, spatial awareness, and unwavering mental focus.',
  },
  {
    index: '03',
    title: 'Kumite',
    kanji: '組手',
    subtitle: 'Sparring & Spirit',
    image: kumiteImage,
    alt: 'Two karateka practicing controlled kumite sparring in black and white',
    description:
      'Test technique safely through progressive partner drills and full-contact sparring that develop timing, stamina, and composure.',
  },
]

const trainingTracks = [
  {
    tag: 'Early Foundations',
    icon: 'directions_run',
    title: "Children's Classes",
    description:
      'Supportive, engaging sessions that introduce coordination, listening skills, respect, and basic karate movements safely.',
    focus: ['Coordination', 'Respect', 'Focus', 'Fun Basics'],
  },
  {
    tag: 'Next Generation',
    icon: 'groups',
    title: 'Youth & Junior Classes',
    description:
      'Age-appropriate training that channels energy into discipline, balance, confidence, and genuine respect for others.',
    focus: ['Confidence', 'Etiquette', 'Agility', 'Safe Technique'],
  },
  {
    tag: 'Beginners to Dan Ranks',
    icon: 'fitness_center',
    title: 'Adult & Open Training',
    description:
      'Challenging yet welcoming sessions for complete newcomers and seasoned martial artists seeking real conditioning and authentic Kyokushin.',
    focus: ['Strength', 'Conditioning', 'Self-Defense', 'Full-Contact Spirit'],
  },
]

const beltRanks = [
  { kyu: 'Beginner', grade: 'White / Orange', note: '10th–9th Kyu', swatchClass: 'belt-white' },
  { kyu: 'Foundation', grade: 'Blue', note: '8th–7th Kyu', swatchClass: 'belt-silver-1' },
  { kyu: 'Intermediate', grade: 'Yellow', note: '6th–5th Kyu', swatchClass: 'belt-silver-2' },
  { kyu: 'Advancing', grade: 'Green', note: '4th–3rd Kyu', swatchClass: 'belt-charcoal-1' },
  { kyu: 'Senior Kyu', grade: 'Brown', note: '2nd–1st Kyu', swatchClass: 'belt-charcoal-2' },
  { kyu: 'Mastery', grade: 'Black (Dan)', note: '1st Dan & above', swatchClass: 'belt-black' },
]

const leadership = [
  {
    mark: 'S',
    role: 'Head Instructor (Sensei)',
    rank: 'Dan Rank — Official Title',
    description:
      'Oversees technical standards, Kyu/Dan grading preparation, and the preservation of Kyokushin spirit within the Hämeenlinna dojo.',
  },
  {
    mark: 'C',
    role: 'Children & Youth Lead',
    rank: 'Instructor / Sempai',
    description:
      'Designs structured, encouraging sessions that help children and young students build discipline, motor skills, and confidence on the mat.',
  },
  {
    mark: 'A',
    role: 'Assistant Instructors (Sempai)',
    rank: 'Senior Students',
    description:
      'Support beginners during fundamentals, guide partner drills safely, and help maintain respectful, focused training sessions.',
  },
]

const faqs = [
  {
    question: 'What should I wear to my first training session?',
    answer:
      'Comfortable athletic clothing (t-shirt and sweatpants) is completely fine for your first classes. Training is done barefoot on the mat. Once you decide to continue regularly, we can guide you on choosing a traditional white Kyokushin dogi.',
  },
  {
    question: 'Do I need prior martial arts experience or high fitness to join?',
    answer:
      'No prior experience is required. Beginners progress step by step alongside supportive instructors and training partners, and your conditioning builds naturally through regular attendance.',
  },
  {
    question: 'Are classes suitable for children, youth, and adults?',
    answer:
      'Yes. Fin Kyokushin Karate runs dedicated training suited for children, youth, and adults in Hämeenlinna, with safe progression tailored to age and experience level.',
  },
  {
    question: 'How does belt grading work in Kyokushin?',
    answer:
      'Students advance from White through Kyu grades toward Black belt (Dan ranks) through periodic gradings assessing Kihon, Kata, physical conditioning, etiquette, and controlled Kumite.',
  },
]

function scrollToSection(id) {
  const target = document.getElementById(id)
  if (target) {
    target.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}
</script>

<style lang="scss" scoped>
.fk-page {
  background: $dark-page;
  color: $fk-offwhite;
}

/* Hero — Soft Charcoal with Luminous Full-Bleed Photo */
.fk-hero {
  position: relative;
  min-height: clamp(540px, 80vh, 740px);
  display: flex;
  align-items: center;
  overflow: hidden;
  background: #222229;
}

.fk-hero-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: 75% center;
  filter: grayscale(100%) contrast(1.02) brightness(1.16);
}

.fk-hero-overlay {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(
      90deg,
      rgba(#202026, 0.88) 0%,
      rgba(#202026, 0.68) 40%,
      rgba(#202026, 0.14) 76%,
      rgba(#202026, 0.28) 100%
    ),
    linear-gradient(180deg, rgba(#202026, 0.22) 0%, transparent 28%, rgba(#18181c, 0.56) 100%);
}

.fk-hero-content {
  position: relative;
  z-index: 2;
  padding-top: clamp(3.5rem, 7vw, 5.5rem);
  padding-bottom: clamp(3.5rem, 7vw, 5.5rem);
}

.fk-hero-copy {
  max-width: 620px;
}

.fk-hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 6px 14px;
  border: 1px solid $fk-border-strong;
  background: rgba(#24242b, 0.65);
  backdrop-filter: blur(6px);
  color: $fk-offwhite;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  border-radius: 2px;
}

.fk-badge-kanji {
  font-weight: 700;
  padding-right: 10px;
  border-right: 1px solid $fk-border-strong;
}

.fk-hero-title {
  font-size: clamp(2.6rem, 6vw, 5rem);
  font-weight: 900;
  line-height: 0.98;
  letter-spacing: -0.035em;
  text-transform: uppercase;
  color: $fk-white;
  text-shadow: 0 4px 24px rgba(0, 0, 0, 0.35);
}

.fk-hero-title-secondary {
  color: $secondary;
}

.fk-hero-subtitle {
  max-width: 520px;
  font-size: clamp(1rem, 1.4vw, 1.15rem);
  line-height: 1.65;
  color: #e4e4ec;
}

.fk-hero-bottom-line {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: $fk-border;
}

/* Highlights Strip */
.fk-stats-bar {
  background: $fk-charcoal;
  border-bottom: 1px solid $fk-border;
}

.fk-stat-cell {
  border-right: 1px solid $fk-border;

  &:last-child {
    border-right: none;
  }
}

.fk-stat-value {
  font-size: 1.05rem;
  font-weight: 800;
  letter-spacing: 0.02em;
  color: $fk-white;
}

.fk-stat-label {
  font-size: 0.78rem;
  color: $fk-subtle;
  margin-top: 2px;
}

/* Sections */
.fk-section {
  padding-top: clamp(3.5rem, 6vw, 5.5rem);
  padding-bottom: clamp(3.5rem, 6vw, 5.5rem);
  background: $dark-page;
}

.fk-section-alt {
  background: $fk-charcoal;
  border-top: 1px solid $fk-border;
  border-bottom: 1px solid $fk-border;
}

.fk-body-text {
  color: $fk-muted;
  line-height: 1.7;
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

/* Photos */
.fk-photo-frame {
  border: 1px solid $fk-border;
  border-radius: $fk-radius;
  overflow: hidden;
  background: $fk-surface;
}

.fk-aspect-4-3 {
  aspect-ratio: 4 / 3;
  object-fit: cover;
}

.fk-photo-caption {
  border-top: 1px solid $fk-border;
  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: $fk-offwhite;
}

/* Dojo Principles */
.fk-principle-card {
  background: $fk-surface;
  border: 1px solid $fk-border;
  border-radius: $fk-radius;
}

.fk-principle-num {
  font-size: 0.72rem;
  font-weight: 800;
  letter-spacing: 0.16em;
  color: $fk-subtle;
}

/* Program Cards */
.fk-program-card {
  background: $fk-surface;
  border: 1px solid $fk-border;
  border-radius: $fk-radius;
  overflow: hidden;
  transition:
    transform 0.25s ease,
    border-color 0.25s ease;

  &:hover {
    transform: translateY(-4px);
    border-color: $fk-border-strong;

    .fk-card-img {
      transform: scale(1.03);
    }
  }
}

.fk-card-image-wrap {
  position: relative;
  overflow: hidden;
  border-bottom: 1px solid $fk-border;
}

.fk-card-img {
  transition: transform 0.45s ease;
}

.fk-card-index {
  position: absolute;
  top: 12px;
  left: 12px;
  padding: 4px 8px;
  font-size: 0.7rem;
  font-weight: 800;
  letter-spacing: 0.14em;
  background: rgba(#1f1f24, 0.85);
  color: $fk-white;
  border: 1px solid $fk-border-strong;
}

.fk-chip {
  display: inline-block;
  padding: 4px 10px;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: $fk-offwhite;
  background: rgba(255, 255, 255, 0.07);
  border: 1px solid $fk-border;
  border-radius: 2px;
}

/* Belt Ladder (Monochrome) */
.fk-belt-card {
  background: $fk-surface;
  border: 1px solid $fk-border;
  border-radius: $fk-radius;
}

.fk-belt-swatch {
  height: 10px;
  width: 100%;
  border-radius: 2px;
  border: 1px solid $fk-border-strong;
}

.belt-white {
  background: linear-gradient(90deg, #ffffff 0%, #e4e4e7 100%);
}

.belt-silver-1 {
  background: #d4d4d8;
}

.belt-silver-2 {
  background: #a1a1aa;
}

.belt-charcoal-1 {
  background: #62626d;
}

.belt-charcoal-2 {
  background: #35353e;
}

.belt-black {
  background: #141418;
  border-color: $fk-white;
}

/* Leadership */
.fk-monogram {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: 1px solid $fk-border-strong;
  background: $fk-surface-elevated;
  color: $fk-white;
  font-size: 1.1rem;
  font-weight: 800;
  flex-shrink: 0;
}

/* CTA Banner */
.fk-cta-banner {
  background: linear-gradient(135deg, #2d2d36 0%, #1d1d23 100%);
  border-top: 1px solid $fk-border;
  border-bottom: 1px solid $fk-border;
  padding-top: clamp(3rem, 5vw, 4.5rem);
  padding-bottom: clamp(3rem, 5vw, 4.5rem);
}

.fk-cta-title {
  font-size: clamp(1.6rem, 3vw, 2.3rem);
  font-weight: 800;
  line-height: 1.15;
  color: $fk-white;
}

/* FAQ */
.fk-faq-list {
  border: 1px solid $fk-border;
  border-radius: $fk-radius;
  background: $fk-surface;
}

:deep(.fk-faq-header) {
  color: $fk-white;
  font-weight: 600;
  padding: 16px;
}

/* Footer */
.fk-footer {
  background: $fk-charcoal;
  border-top: 1px solid $fk-border;
  padding-top: clamp(3.5rem, 6vw, 4.5rem);
}

.fk-footer-crest {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  border: 1px solid $fk-border-strong;
  color: $fk-white;
  font-weight: 700;
  font-size: 0.95rem;
}

.fk-footer-desc {
  max-width: 380px;
  line-height: 1.65;
}

.fk-footer-link {
  color: $fk-muted;
  text-decoration: none;
  font-size: 0.9rem;
  padding: 2px 0;
  transition: color 0.18s ease;

  &:hover {
    color: $fk-white;
  }
}

@media (max-width: 1023px) {
  .fk-stat-cell {
    border-right: none;
    border-bottom: 1px solid $fk-border;
  }
}
</style>
