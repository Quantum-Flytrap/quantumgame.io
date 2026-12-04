<template>
  <Layout>
    <section class="bg-brand-gradient">
      <div
        class="container hero-section flex flex-col mx-auto px-4 flex-row py-6 lg:py-20"
      >
        <g-image
          src="~/imgs/qg_small_logo_text.svg"
          immediate="true"
          class="mx-auto"
        />
        <div class="flex-1"></div>
        <div
          class="flex flex-1 flex-col md:flex-row space-y-10 md:space-y-0 md:space-x-10"
        >
          <div
            class="flex flex-col md:flex-row md:space-y-0 md:space-x-10 lg:space-x-20 items-stretch"
          >
            <div class="flex-1 prose text-white md:p-4 hero-prose">
              <div>
                <h2 class="uppercase text-white font-normal">
                  Play for fun
                  <br />Learn quantum mechanics as a side effect
                </h2>
                <p>
                  A puzzle game with photons, superposition, entanglement and
                  quantum measurement, right in your browser!
                </p>
                <p>
                  Powered by
                  <a href="https://lab.quantumflytrap.com/lab">Virtual Lab</a>
                  by
                  <a href="https://quantumflytrap.com/">Quantum Flytrap</a>.
                  <br />Infinite, generative music by
                  <a href="https://www.paweljanicki.jp/">Pawel Janicki</a>.
                </p>
                <p>
                  More details in our recent publication,<br />
                  Piotr Migdał, Klementyna Jankiewicz, Wiktoria Grabarz,
                  Chiara Decaroli, Philippe Cochin,
                  <a href="https://doi.org/10.1117/1.OE.61.8.081808"
                    >Visualizing quantum mechanics in an interactive simulation
                    - Virtual Lab by Quantum Flytrap</a
                  >, Optical Engineering 61(8), 081808 (2022).
                </p>
              </div>

              <div class="flex flex-col space-y-4 items-start hero-buttons">
                <a
                  href="https://lab.quantumflytrap.com/game"
                  class="bg-intense-violet text-white px-5 py-1"
                  >play QUANTUM GAME!</a
                >
                <a
                  href="https://twitter.com/QuantumFlytrap"
                  class="border border-white text-white px-5 py-1"
                  >follow us on TWITTER</a
                >
                <a
                  href="https://discord.gg/vV8yGMEeSy"
                  class="border border-white text-white px-5 py-1"
                  >join our DISCORD</a
                >
              </div>

              <div>
                <p>
                  An older
                  <a href="https://old.quantumgame.io/"
                    >Quantum Game with Photons</a
                  >
                  (2014-2016) is available for
                  <a href="https://v2016.quantumgame.io/">playing</a> and as
                  <a href="https://github.com/stared/quantum-game"
                    >source code</a
                  >.
                </p>
              </div>
            </div>
          </div>
          <div class="flex flex-1">
            <g-image
              src="~/imgs/pile_xmas.svg"
              immediate="true"
              class="hero-image mx-auto"
            />
          </div>
        </div>
        <p class="md:p-4 support-footnote">
          Supported by
          <a href="https://www.quantumlah.org/">
            CQT | Centre for Quantum Technologies, National University of
            Singapore
          </a>
          and the
          <a href="https://unitary.fund/">Unitary Fund</a>.
        </p>
      </div>
    </section>
  </Layout>
</template>

<script>
export default {
  metaInfo: {
    title: "Quantum Game",
  },
};
</script>

<style>
.bg-dark-violet.text-white .section.prose {
  color: #e5e7eb;
}

.bg-dark-violet.text-white .section.prose a {
  color: #e5e7eb;
}

.prose .text-white {
  color: white;
}

.bg-brand-gradient {
  background: linear-gradient(to bottom, #5d00d3, #5d02d3 14%, #f05);
}

.hero-image {
  width: auto;
  min-width: 200px;
}

.hero-buttons a {
  text-decoration: none;
}

.hero-prose {
  font-weight: 200;
}

.hero-prose h2 {
  font-weight: 200;
}

.hero-prose a {
  font-weight: 200;
  color: white;
}

.hero-section {
  min-height: 100vh;
}

.support-footnote {
  color: white;
  font-size: 0.8rem;
  opacity: 0.7;
}

.support-footnote a {
  text-decoration: underline;
}
</style>
