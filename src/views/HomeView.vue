<template>
  <div class="page">
    <NavBar />

    <!-- HERO -->
    <section id="home" class="hero">
      <div class="hero-top">
        <h1 class="display">
          <span class="line">Backend &amp;</span>
          <span class="line"><em>Magento&nbsp;2</em></span>
          <span class="line">developer.</span>
        </h1>
        <CodeTyper class="typer" />
      </div>
      <div class="hero-foot">
        <p class="intro">
          I'm Bimo, a developer from Malang, Indonesia. I've spent the last few years building
          school systems, POS apps and REST APIs, and now I build and extend Magento 2 stores.
        </p>
        <div class="hero-meta">
          <a href="bimo-resume.pdf" download class="link">Download CV ↓</a>
          <a href="#work" class="link">See work ↘</a>
        </div>
      </div>
    </section>

    <div class="marquee" aria-hidden="true">
      <div class="track">
        <span v-for="n in 2" :key="n">
          <template v-for="s in marquee" :key="s">{{ s }} <b>✳</b> </template>
        </span>
      </div>
    </div>

    <!-- WORK -->
    <section id="work" class="section">
      <header class="sec-head">
        <span class="num">(01)</span>
        <h2>Selected work</h2>
        <span class="count">{{ items.length }} projects</span>
      </header>
      <ol class="rows" @mouseleave="hovered = null" @mousemove="onMove">
        <li v-for="(item, i) in items" :key="item.title" class="row reveal"
            @mouseenter="hovered = item" @click="openProject(item)">
          <span class="idx">{{ String(i + 1).padStart(2, '0') }}</span>
          <span class="title">{{ item.title }}</span>
          <span class="stack">{{ item.stack }}</span>
          <span class="cat">{{ item.category }}</span>
        </li>
      </ol>
      <img v-if="hovered" class="peek" :src="hovered.img" alt=""
           :style="{ transform: `translate(${mouse.x}px, ${mouse.y}px)` }" />
    </section>

    <dialog ref="dialog" class="modal" @close="selectedItem = null" @click="$event.target === $refs.dialog && $refs.dialog.close()">
      <div v-if="selectedItem">
        <button class="close" @click="$refs.dialog.close()">Close ✕</button>
        <img :src="selectedItem.img" :alt="selectedItem.title" />
        <div class="modal-body">
          <div>
            <p class="label">{{ selectedItem.category }} — {{ selectedItem.stack }}</p>
            <h3>{{ selectedItem.title }}</h3>
          </div>
          <div>
            <p>{{ selectedItem.description.trim() }}</p>
            <a v-if="selectedItem.url" :href="selectedItem.url" target="_blank" rel="noopener" class="link">Visit project ↗</a>
            <p v-else class="label">Client project — not public</p>
          </div>
        </div>
      </div>
    </dialog>

    <!-- SERVICES -->
    <section class="section">
      <header class="sec-head">
        <span class="num">(02)</span>
        <h2>What I do</h2>
      </header>
      <div class="services">
        <div v-for="s in services" :key="s.title" class="service reveal">
          <h3>{{ s.title }}</h3>
          <p>{{ s.text }}</p>
          <ul><li v-for="t in s.tools" :key="t">{{ t }}</li></ul>
        </div>
      </div>
    </section>

    <!-- EXPERIENCE -->
    <section id="experience" class="section">
      <header class="sec-head">
        <span class="num">(03)</span>
        <h2>Experience</h2>
      </header>
      <div class="jobs">
        <article v-for="job in jobs" :key="job.company" class="job reveal">
          <span class="when">{{ job.when }}</span>
          <div>
            <h3>{{ job.role }} <span>@ {{ job.company }}</span></h3>
            <ul><li v-for="b in job.points" :key="b">{{ b }}</li></ul>
          </div>
        </article>
        <article class="job reveal">
          <span class="when">2016 — 2021</span>
          <div>
            <h3>B.Sc. Computer Science <span>@ STIKI Malang</span></h3>
            <ul><li>Informatics major, GPA 3.65 / 4.00</li></ul>
          </div>
        </article>
      </div>
    </section>

    <!-- CONTACT -->
    <footer id="contact" class="contact">
      <p class="label">Have a project? Let's talk.</p>
      <a href="mailto:biimoprakosoo@gmail.com" class="big-mail">biimoprakosoo<em>@gmail.com</em></a>
      <div class="foot">
        <span>© {{ new Date().getFullYear() }} Bimo Prakoso — Malang, ID</span>
        <nav>
          <a href="https://github.com/bimprakosoo" target="_blank" rel="noopener">GitHub</a>
          <a href="https://gitlab.com/bimprakosoo" target="_blank" rel="noopener">GitLab</a>
          <a href="https://www.linkedin.com/in/bimooprakosoo/" target="_blank" rel="noopener">LinkedIn</a>
        </nav>
        <a href="#home">Back to top ↑</a>
      </div>
    </footer>
  </div>
</template>

<script>
import { defineComponent } from 'vue';
import ScrollReveal from 'scrollreveal';
import NavBar from '@/components/NavBar.vue';
import CodeTyper from '@/components/CodeTyper.vue';

export default defineComponent({
  name: 'HomeView',
  components: { NavBar, CodeTyper },
  mounted() {
    ScrollReveal().reveal('.reveal', { distance: '30px', duration: 700, interval: 60, origin: 'bottom', easing: 'cubic-bezier(.2,.7,.2,1)' });
  },
  data() {
    return {
      hovered: null,
      selectedItem: null,
      mouse: { x: 0, y: 0 },
      marquee: ['Magento 2', 'PHP', 'Laravel', 'CodeIgniter', 'REST API', 'MySQL', 'Node.js', 'Vue.js', 'Git'],
      services: [
        { title: 'Magento 2', text: 'Custom modules, theme changes, catalog and checkout features, and integrations with payment, shipping or ERP systems.',
          tools: ['PHP', 'Magento 2', 'MySQL'] },
        { title: 'Backend & APIs', text: 'REST APIs and backends that frontend and mobile teams enjoy working with. Clean data models, predictable endpoints.',
          tools: ['Laravel', 'CodeIgniter', 'Node.js'] },
        { title: 'Web systems', text: 'Admin panels, POS and monitoring systems built end to end, from the database up to a usable interface.',
          tools: ['Vue.js', 'JavaScript', 'Git'] },
      ],
      jobs: [
        { when: 'Present', role: 'Magento 2 Developer', company: 'E-commerce company',
          points: ['Building and maintaining Magento 2 stores: custom modules, theme work and integrations.'] },
        { when: '2023', role: 'Freelance Backend Developer', company: 'United Tractors',
          points: ['REST APIs for the navigation system of a house-building app.', 'Endpoints for monitoring and tracking ongoing housing projects.'] },
        { when: '2020 — 2023', role: 'Backend Developer', company: 'PT. Digiponic Maju Jaya',
          points: ['Built Haloteach and Nitromax end to end with CodeIgniter and MySQL.', 'Designed REST APIs for Halokes and the AutoGlaze backend in Laravel.', 'Led an intern team building an HRM application.'] },
        { when: '2019', role: 'Backend Developer', company: 'Vividi Travel',
          points: ['Led the migration of a travel web app from WordPress to CodeIgniter.'] },
      ],
      items: [
        { title: 'Haloteach', stack: 'CodeIgniter, MySQL', img: "haloteach.webp", category : "Web", description: '\n' +
            'Haloteach is a website where teachers and students can engage in online learning. For teachers, there are several features such as creating classes for students to choose from, creating quizzes, ' +
            'and uploading learning materials. As for students, they can select classes they want to take, participate in quizzes provided by teachers, access free materials from the classes they enroll in, and provide ratings for ' +
            'teachers/classes they attend. Additionally, Haloteach collaborates with external tutoring services that wish to enter the world of online learning.',
          url: ""
        },
        { title: 'Halokes', stack: 'CodeIgniter, MySQL', img: "halokes.webp", category : "Web", description: '\n' +
            'Halokes is a website/application for school administration. In this system, the school can perform various tasks such as managing class schedules, the latest curriculum, teacher/student attendance, extracurricular activities, ' +
            'and more. On the other hand, students can submit assignments, view their grade history from past semesters, or check their attendance records.',
          url: ""
        },
        { title: 'Nitromax', stack: 'CodeIgniter, MySQL', img: "nitromax.webp", category : "Web", description: 'Nitromax is a system designed to monitor nitrogen filling stations commonly found at gas stations. In addition to nitrogen filling, the system allows users to view sales data, such as tire repair transactions, ' +
            'oil sales, tire replacement services, and more. Clients can perform various tasks on the Nitromax website, such as viewing sales data, modifying prices for goods/services, adding new services/products, monitoring operator attendance, and more. In addition to the website, ' +
            'Nitromax utilizes a mobile application to connect the nitrogen machine to the Nitromax system.',
          url: ""
        },
        { title: 'Autoglaze POS', stack: 'Laravel, MySQL', img: "autoglaze.webp", category : "Web", description: 'Autoglaze is a POS system for car wash and other transactions. The application utilizes a mobile app and a website to monitor car wash transactions. The car wash service provider can perform various ' +
            'actions using the application, such as inputting the car license plate, selecting services chosen by customers, adding desired extras, and more. Additionally, through the website system, the car wash service provider can monitor sales data, add new products/services, ' +
            'modify prices, create vouchers and promotions, and perform other related tasks.',
          url: ""
        },
        { title: 'United Tractors', stack: 'CodeIgniter, MySQL', img: "united_tractor.webp", category : "Web", description: 'United Tractor is a website designed to monitor construction projects undertaken by United Tractor. It offers several features such as financial expense management, progress tracking for each construction project, a directory system, ' +
            'geolocation services, and more.',
          url: ""
        },
        { title: 'Simple Trello', stack: 'Next.js, Firebase', img: "track-task.webp", category : "Web", description: 'A simple trello clone to track your task.',
          url: "https://simple-trello-theta.vercel.app/"
        },
        { title: 'Article Summarizer', stack: 'React, Vite, RapidAPI', img: "article-summarize.webp", category : "Web", description: 'A simple application to summarize articles and youtube videos.',
          url: "https://article-youtube-summarize.vercel.app/"
        },
        { title: 'Jeruk Emas', stack: 'Unity, C#', img: "jeruk_emas.webp", category : "Game", description: 'Jeruk Emas is a Unity-based game where the player\'s objective is to find the golden orange while avoiding enemy pursuit. The enemy objects utilize two algorithms to chase the player. The first algorithm is A*, which finds the fastest path to the player. ' +
            'The second algorithm is FSM (Finite State Machine), which has multiple states for chasing the player.',
          url: ""
        },
        { title: 'Link Changer Bot', stack: 'Node.js, discord.js', img: "link-changer.webp", category : "Discord bot", description: 'A Discord Bot that has function to automatically modified url video from twitter, tiktok, and instagram so it can be played on discord without click the link because sometimes those url ' +
            'got error and can not be played. It is using existing library from other people github, so the bot only change the url.',
          url: "https://github.com/bimprakosoo/link-changer-bot"
        },
        { title: 'ChatGPT Bot', stack: 'Node.js, OpenAI', img: "chatgpt.webp", category : "Discord bot", description: 'A Discord Bot that can answer your question like chatGPT. Using gpt 3.5 as a model for this bot, now you can ask anything in your server.',
          url: "https://github.com/bimprakosoo/chatGPT-bot"
        },
      ],
    };
  },
  methods: {
    openProject(item) {
      this.selectedItem = item;
      this.$refs.dialog.showModal();
    },
    onMove(e) {
      this.mouse = { x: e.clientX + 24, y: e.clientY - 120 };
    },
  },
});
</script>

<style scoped>
.page {
  --paper: #efece6;
  --ink: #141414;
  --soft: #6b6862;
  --rule: #141414;
  --accent: #e8471c;
  background: var(--paper);
  color: var(--ink);
  font-family: 'Inter Tight', system-ui, sans-serif;
  --pad: clamp(20px, 4vw, 48px);
}
em { font-family: 'Instrument Serif', Georgia, serif; font-style: italic; font-weight: 400; }
.label { font-size: .8rem; text-transform: uppercase; letter-spacing: .05em; color: var(--soft); }
.link {
  color: var(--ink); text-decoration: none; font-weight: 500;
  border-bottom: 1px solid var(--ink); padding-bottom: 2px;
}
.link:hover { color: var(--accent); border-color: var(--accent); }

/* hero */
.hero {
  padding: clamp(110px, 18vh, 200px) var(--pad) 48px;
}
.display {
  font-size: clamp(3.4rem, 11.5vw, 13rem);
  font-weight: 800;
  line-height: .88;
  letter-spacing: -.045em;
  text-transform: uppercase;
}
.display .line { display: block; }
.display em {
  display: inline-block; line-height: 1; padding-bottom: .12em;
  text-transform: none; color: var(--accent); letter-spacing: -.02em;
}
.hero-top { display: flex; justify-content: space-between; align-items: flex-end; gap: 48px; }
.typer { flex: 1; min-width: 320px; max-width: 640px; margin-bottom: .6rem; }
@media (max-width: 1279px) { .typer { display: none; } }
.hero-foot {
  display: flex; justify-content: space-between; align-items: flex-end; gap: 32px;
  margin-top: 48px; padding-top: 20px;
  border-top: 1px solid var(--rule);
}
.intro { max-width: 440px; font-size: 1.1rem; line-height: 1.5; }
.hero-meta { display: flex; gap: 28px; }

/* marquee */
.marquee {
  overflow: hidden; background: var(--ink); color: var(--paper);
  padding: 18px 0; white-space: nowrap;
}
.track { display: inline-flex; animation: scroll 30s linear infinite; }
.track span { font-size: clamp(1.4rem, 3vw, 2.2rem); font-weight: 500; padding-right: .5em; }
.track b { color: var(--accent); font-weight: 400; margin: 0 .4em; }
@keyframes scroll { to { transform: translateX(-50%); } }

/* sections */
.section { padding: 120px var(--pad) 0; }
.sec-head {
  display: flex; align-items: baseline; gap: 24px;
  padding-bottom: 16px; border-bottom: 1px solid var(--rule);
}
.sec-head h2 { font-size: clamp(2rem, 5vw, 3.6rem); font-weight: 600; letter-spacing: -.03em; }
.num, .count { font-size: .9rem; color: var(--soft); }
.count { margin-left: auto; }

/* work rows */
.rows { list-style: none; padding: 0; }
.row {
  display: grid; grid-template-columns: 60px 1fr 1fr 140px; align-items: baseline;
  gap: 16px; padding: 22px 0; border-bottom: 1px solid rgba(20, 20, 20, .2);
  cursor: pointer; transition: padding .3s, color .3s;
}
.row:hover { padding-left: 16px; color: var(--accent); }
.idx, .cat { font-size: .85rem; color: var(--soft); }
.cat { text-align: right; text-transform: uppercase; letter-spacing: .04em; }
.title { font-size: clamp(1.5rem, 3.4vw, 2.6rem); font-weight: 600; letter-spacing: -.03em; }
.stack { color: var(--soft); }
.peek {
  position: fixed; top: 0; left: 0; z-index: 50; pointer-events: none;
  width: 320px; height: 220px; object-fit: cover;
  box-shadow: 0 20px 40px rgba(0, 0, 0, .2);
}
@media (hover: none) { .peek { display: none; } }

/* services */
.services { display: grid; grid-template-columns: repeat(3, 1fr); }
.service { padding: 32px 32px 32px 0; border-right: 1px solid rgba(20, 20, 20, .2); }
.service + .service { padding-left: 32px; }
.service:last-child { border-right: 0; }
.service h3 { font-size: 1.6rem; font-weight: 600; letter-spacing: -.02em; margin-bottom: 12px; }
.service p { color: var(--soft); line-height: 1.6; margin-bottom: 20px; }
.service ul { list-style: none; padding: 0; display: flex; flex-wrap: wrap; gap: 6px; }
.service li { border: 1px solid var(--ink); border-radius: 999px; padding: 3px 12px; font-size: .85rem; }

/* experience */
.job {
  display: grid; grid-template-columns: 200px 1fr; gap: 24px;
  padding: 28px 0; border-bottom: 1px solid rgba(20, 20, 20, .2);
}
.when { color: var(--soft); font-variant-numeric: tabular-nums; }
.job h3 { font-size: 1.5rem; font-weight: 600; letter-spacing: -.02em; margin-bottom: 10px; }
.job h3 span { font-weight: 400; color: var(--soft); }
.job ul { padding-left: 18px; color: var(--soft); line-height: 1.7; }

/* contact */
.contact {
  margin-top: 140px; background: var(--ink); color: var(--paper);
  padding: 100px var(--pad) 32px;
}
.contact .label { color: #a5a29c; }
.big-mail {
  display: block; margin: 16px 0 100px;
  font-size: clamp(2rem, 7.5vw, 7.5rem); font-weight: 600; letter-spacing: -.04em;
  color: var(--paper); text-decoration: none; word-break: break-all;
  transition: color .3s;
}
.big-mail:hover { color: var(--accent); }
.foot {
  display: flex; justify-content: space-between; flex-wrap: wrap; gap: 16px;
  padding-top: 20px; border-top: 1px solid #3a3a3a; font-size: .85rem;
}
.foot a { color: var(--paper); text-decoration: none; }
.foot a:hover { color: var(--accent); }
.foot nav { display: flex; gap: 24px; }

/* modal */
.modal {
  width: min(960px, 92vw); max-height: 90vh; overflow-y: auto;
  margin: auto; padding: 0; border: 0;
  background: #efece6; color: #141414;
}
.modal::backdrop { background: rgba(20, 20, 20, .7); }
.modal > div { position: relative; }
.modal img { width: 100%; max-height: 460px; object-fit: contain; background: #dedad2; display: block; }
.modal-body { display: grid; grid-template-columns: 1fr 1.4fr; gap: 32px; padding: 32px; }
.modal-body h3 { font-size: 2.4rem; font-weight: 600; letter-spacing: -.03em; margin-top: 6px; }
.modal-body p { line-height: 1.65; margin-bottom: 20px; }
.close {
  position: absolute; top: 14px; right: 14px;
  background: #141414; color: #efece6; padding: 6px 14px; font-size: .8rem;
  text-transform: uppercase; letter-spacing: .05em;
}

@media (max-width: 800px) {
  .hero-foot { flex-direction: column; align-items: flex-start; }
  .row { grid-template-columns: 36px 1fr; }
  .stack { grid-column: 2; }
  .cat { display: none; }
  .services { grid-template-columns: 1fr; }
  .service, .service + .service { padding: 28px 0; border-right: 0; border-bottom: 1px solid rgba(20, 20, 20, .2); }
  .job { grid-template-columns: 1fr; gap: 8px; }
  .modal-body { grid-template-columns: 1fr; }
}
</style>
