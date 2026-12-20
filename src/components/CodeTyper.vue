<template>
  <div class="editor" aria-hidden="true">
    <div class="bar">
      <span>FreeShipping.php</span>
      <span>Magento 2</span>
    </div>
    <pre><template v-for="(s, i) in visible" :key="i"><span :class="s.c">{{ s.t }}</span></template><i class="caret"></i></pre>
  </div>
</template>

<script>
// Each segment: [text, class]. Classes colour keywords, strings, comments, terminal output.
const SEGMENTS = [
  ['// app/code/Bimo/Shipping/Plugin\n', 'cm'],
  ['class ', 'kw'], ['FreeShipping\n{\n', ''],
  ['  public function ', 'kw'], ['afterGetPrice', 'fn'], ['(\n    $subject, $price\n  ) {\n', ''],
  ['    if ', 'kw'], ['($this->cart->total() > ', ''], ['500', 'nu'], [')\n', ''],
  ['      return ', 'kw'], ['0', 'nu'], [';\n', ''],
  ['    return ', 'kw'], ['$price;\n  }\n}\n\n', ''],
  ['$ ', 'pr'], ['bin/magento cache:flush\n', ''],
  ['Flushed cache types ✔', 'ok'],
];
const TOTAL = SEGMENTS.reduce((n, [t]) => n + t.length, 0);

export default {
  data: () => ({ typed: 0 }),
  computed: {
    visible() {
      let left = this.typed;
      const out = [];
      for (const [t, c] of SEGMENTS) {
        if (left <= 0) break;
        out.push({ t: t.slice(0, left), c });
        left -= t.length;
      }
      return out;
    },
  },
  mounted() {
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      this.typed = TOTAL;
      return;
    }
    this.tick();
  },
  unmounted() {
    clearTimeout(this.timer);
  },
  methods: {
    tick() {
      if (this.typed >= TOTAL) {
        this.timer = setTimeout(() => { this.typed = 0; this.tick(); }, 3500);
        return;
      }
      this.typed++;
      // pause a little at line ends so it reads like a person typing
      const ch = this.flatChar(this.typed - 1);
      this.timer = setTimeout(() => this.tick(), ch === '\n' ? 220 : 28 + Math.random() * 40);
    },
    flatChar(i) {
      for (const [t] of SEGMENTS) {
        if (i < t.length) return t[i];
        i -= t.length;
      }
      return '';
    },
  },
};
</script>

<style scoped>
.editor {
  background: #141414;
  color: #efece6;
  font-family: 'JetBrains Mono', ui-monospace, Consolas, monospace;
  font-size: clamp(12.5px, .95vw, 18px);
  line-height: 1.6;
}
.bar {
  display: flex; justify-content: space-between;
  padding: .8em 1.4em;
  border-bottom: 1px solid #2c2c2c;
  font-size: .75em; color: #8a877f;
  text-transform: uppercase; letter-spacing: .05em;
}
pre {
  margin: 0; padding: 1.2em;
  height: 25em; overflow: hidden;
  white-space: pre; font: inherit;
}
.cm { color: #6f6c66; }
.kw { color: #e8471c; }
.fn { color: #f2c46d; }
.nu { color: #9fc5a8; }
.pr { color: #e8471c; }
.ok { color: #3ddc84; }
.caret {
  display: inline-block; width: 7px; height: 1.1em;
  background: #e8471c; vertical-align: text-bottom;
  animation: blink 1s steps(1) infinite;
}
@keyframes blink { 50% { opacity: 0; } }
</style>
