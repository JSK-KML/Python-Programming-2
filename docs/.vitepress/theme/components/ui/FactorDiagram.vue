<template>
  <figure class="fd">
    <div class="fd__frame">
      <div class="fd__panels">
        <section class="fd__panel">
          <div class="fd__title">In maths</div>
          <div class="fd__label">Before</div>
          <div class="fd__box fd__math">
            <span class="same">4</span><span class="diff">x</span> + <span class="same">4</span><span class="diff">y</span> + <span class="same">4</span><span class="diff">z</span>
          </div>
          <div class="fd__arrow"><span aria-hidden="true">↓</span> take the common factor out</div>
          <div class="fd__label">After</div>
          <div class="fd__box fd__math">
            <span class="same">4</span>(<span class="diff">x</span> + <span class="diff">y</span> + <span class="diff">z</span>)
          </div>
        </section>

        <section class="fd__panel">
          <div class="fd__title">In code</div>
          <div class="fd__label">Before</div>
          <pre class="fd__box fd__code"><span class="same">3.14159 *</span> <span class="diff">5</span> <span class="same">*</span> <span class="diff">5</span>
<span class="same">3.14159 *</span> <span class="diff">10</span> <span class="same">*</span> <span class="diff">10</span>
<span class="same">3.14159 *</span> <span class="diff">7</span> <span class="same">*</span> <span class="diff">7</span></pre>
          <div class="fd__arrow"><span aria-hidden="true">↓</span> take the repeated code out</div>
          <div class="fd__label">After</div>
          <pre class="fd__box fd__code"><span class="kw">def</span> calculate_circle_area(<span class="diff">radius</span>):
    <span class="kw">return</span> <span class="same">3.14159 *</span> <span class="diff">radius</span> <span class="same">*</span> <span class="diff">radius</span>

calculate_circle_area(<span class="diff">5</span>)
calculate_circle_area(<span class="diff">10</span>)
calculate_circle_area(<span class="diff">7</span>)</pre>
        </section>
      </div>

      <div class="fd__legend">
        <span><span class="fd__key same">same</span> the same every time: written <strong>once</strong></span>
        <span><span class="fd__key diff">diff</span> different each time: stays inside the brackets</span>
      </div>
    </div>
    <figcaption v-if="caption || num" class="fd__caption"><strong v-if="num">Figure {{ num }}.</strong> {{ caption }}</figcaption>
  </figure>
</template>

<script setup>
// Figure for Lab 2: factorising in maths next to factorising code.
// Drawn in HTML so it uses the site's fonts and colours in light and dark mode.
//   <FactorDiagram num="2.1" caption="..." />
defineProps({
  num: { type: String, default: '' },
  caption: { type: String, default: '' }
})
</script>

<style scoped>
.fd { margin: 24px 0; }
.fd__frame {
  padding: 18px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  background: var(--vp-c-bg-soft);
}
.fd__panels {
  display: grid;
  grid-template-columns: 2fr 3fr;
  gap: 18px;
}
@media (max-width: 640px) { .fd__panels { grid-template-columns: 1fr; } }
.fd__panel { min-width: 0; }

.fd__title {
  margin-bottom: 10px;
  font-size: 15px;
  font-weight: 700;
  color: var(--vp-c-text-1);
}
.fd__label {
  margin: 0 0 4px;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--vp-c-text-3);
}
.fd__box {
  margin: 0;
  padding: 12px;
  border-radius: 8px;
  border: 1px solid var(--vp-c-divider);
  background: var(--vp-c-bg);
  font-family: var(--vp-font-family-mono);
  font-size: 13px;
  line-height: 1.7;
  color: var(--vp-c-text-1);
  overflow-x: auto;
}
.fd__math { font-size: 19px; text-align: center; white-space: nowrap; }
@media (max-width: 640px) { .fd__code { font-size: 12px; padding: 10px; } .fd__frame { padding: 14px; } }
.fd__code { white-space: pre; }
.fd__arrow {
  margin: 8px 0;
  font-size: 13px;
  font-weight: 600;
  text-align: center;
  color: var(--vp-c-text-2);
}
.fd__arrow span { display: block; font-size: 18px; line-height: 1; }

.same, .diff {
  padding: 1px 3px;
  border-radius: 4px;
  font-weight: 600;
}
.same { color: var(--c-blue); background: color-mix(in srgb, var(--c-blue) 14%, transparent); }
.diff { color: var(--c-red); background: color-mix(in srgb, var(--c-red) 14%, transparent); }
.kw { color: var(--vp-c-text-2); }
.fd__code .same, .fd__code .diff { padding: 1px 1px; }

.fd__legend {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 24px;
  margin-top: 16px;
  font-size: 13px;
  color: var(--vp-c-text-2);
}
.fd__key {
  display: inline-block;
  min-width: 38px;
  margin-right: 6px;
  font-family: var(--vp-font-family-mono);
  font-size: 12px;
  text-align: center;
}

.fd__caption {
  margin-top: 8px;
  font-size: 13px;
  line-height: 1.6;
  text-align: center;
  color: var(--vp-c-text-2);
}
.fd__caption strong { color: var(--vp-c-text-1); }
</style>
