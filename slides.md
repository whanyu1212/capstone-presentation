---
# try also 'default' to start simple
theme: default
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: ./assets/image-1740445773465.jpeg
# some information about your slides (markdown enabled)
title: Welcome to Slidev
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# duration of the presentation
duration: 35min
hideInToc: true
---


## The Quant's sandbox: 
<br>

### A Reinforcement learning trading testbed and playground


<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Press Space for next page <carbon:arrow-right />
</div>

<div class="abs-br m-6 text-xl">
  <button @click="$slidev.nav.openInEditor()" title="Open in Editor" class="slidev-icon-btn">
    <carbon:edit />
  </button>
  <a href="https://github.com/slidevjs/slidev" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
</div>

<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->

---
transition: slide-right
hideInToc: true
layoutClass: gap-4
---


# Table of contents
Flow of the presentation

<div v-motion :initial="{ y: 30, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 300, duration: 500 } }">
<Toc text-sm minDepth="1" maxDepth="3" columns="2" class="toc-left-heavy"/>
</div>

<style>
.toc-left-heavy {
  column-fill: auto !important;
  height: 400px !important;
}

h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-right
---

# Motivation

What drives me to work on this topic

<div v-motion :initial="{ y: 50, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 400, duration: 300 } }">

<div class="space-y-3">
  <div class="flex items-start p-3 rounded-lg bg-gradient-to-r from-blue-50 to-transparent border-l-4 border-blue-400">
    <div class="text-2xl mr-3 mt-1">📊</div>
    <div>Reinforcement Learning in finance has been a topic of enduring interest</div>
  </div>

  <div class="flex items-start p-3 rounded-lg bg-gradient-to-r from-purple-50 to-transparent border-l-4 border-purple-400">
    <div class="text-2xl mr-3 mt-1">⏳</div>
    <div>Yet, it hasn't seen its "AlphaGo moment" – a breakthrough that proves its transformative potential</div>
  </div>

  <div class="p-3 rounded-lg bg-gradient-to-r from-amber-50 to-transparent border-l-4 border-amber-400">
    <div class="flex items-start">
      <div class="text-2xl mr-3 mt-1">🛠️</div>
      <div>
        <div class="font-semibold mb-2">Existing open-source frameworks fall short for systematic study:</div>
        <div class="ml-6 space-y-1.5 text-sm">
          <div class="flex items-center">
            <div class="i-carbon-cube text-amber-600 mr-2"></div>
            <div>Monolithic design patterns</div>
          </div>
          <div class="flex items-center">
            <div class="i-carbon-warning-hex text-amber-600 mr-2"></div>
            <div>Naive implementations (reward functions, evaluation metrics etc)</div>
          </div>
          <div class="flex items-center">
            <div class="i-carbon-time text-amber-600 mr-2"></div>
            <div>Lack of maintenance over the years</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

</div>

<br>

<div v-motion :initial="{ y: 50, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 1100, duration: 300 } }">
  <h4 
      class="text-blue-600 mb-2 flex items-center text-base"
      v-motion
      :initial="{ opacity: 0 }"
      :enter="{ opacity: 1, transition: { delay: 1100, duration: 300 } }"
    >
      <div class="i-carbon-catalog mr-2"></div> Some examples:
    </h4>

  <div class="flex flex-wrap gap-2 text-xs">
    <div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 1200, duration: 200 } }">
      <a href="https://github.com/AminHP/gym-anytrading" target="_blank" class="inline-flex items-center px-2 py-0.5 rounded-full bg-gray-100 hover:bg-blue-100 transition-colors border border-gray-200 hover:border-blue-300">
        <carbon:logo-github class="mr-1 text-blue-600 text-xs" /> <span class="font-medium">Gym-AnyTrading</span>
      </a>
    </div>
    <div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 1300, duration: 200 } }">
      <a href="https://github.com/AI4Finance-Foundation/FinRL" target="_blank" class="inline-flex items-center px-2 py-0.5 rounded-full bg-gray-100 hover:bg-blue-100 transition-colors border border-gray-200 hover:border-blue-300">
        <carbon:logo-github class="mr-1 text-blue-600 text-xs" /> <span class="font-medium">FinRL</span>
      </a>
    </div>
    <div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 1400, duration: 200 } }">
      <a href="https://github.com/ClementPerroud/Gym-Trading-Env" target="_blank" class="inline-flex items-center px-2 py-0.5 rounded-full bg-gray-100 hover:bg-blue-100 transition-colors border border-gray-200 hover:border-blue-300">
        <carbon:logo-github class="mr-1 text-blue-600 text-xs" /> <span class="font-medium">Gym-Trading-Env</span>
      </a>
    </div>
    <div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 1500, duration: 200 } }">
      <a href="https://github.com/TradeMaster-NTU/TradeMaster" target="_blank" class="inline-flex items-center px-2 py-0.5 rounded-full bg-gray-100 hover:bg-blue-100 transition-colors border border-gray-200 hover:border-blue-300">
        <carbon:logo-github class="mr-1 text-blue-600 text-xs" /> <span class="font-medium">TradeMaster</span>
      </a>
    </div>
    <div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 1600, duration: 200 } }">
      <a href="https://github.com/tensortrade-org/tensortrade" target="_blank" class="inline-flex items-center px-2 py-0.5 rounded-full bg-gray-100 hover:bg-blue-100 transition-colors border border-gray-200 hover:border-blue-300">
        <carbon:logo-github class="mr-1 text-blue-600 text-xs" /> <span class="font-medium">TensorTrade</span>
      </a>
    </div>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-right
level: 1
---

# Observation
findings and gaps from literature review (non-exhaustive)

<div class="grid grid-cols-2 gap-8 mt-6">
  <!-- Left side: Text content -->
  <div class="grid grid-cols-1 gap-3 text-sm">
    <div v-motion :initial="{ x: -50, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 400, duration: 400 } }" 
         class="p-3 bg-gradient-to-r from-blue-50 to-transparent border-l-4 border-blue-500 rounded-r-lg">
      <div class="flex items-start">
        <div class="i-carbon-checkmark-filled text-blue-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
        <div>
          <span class="font-semibold">Composite reward singals can help to address reward noise</span>
          <span class="text-xs text-gray-500 ml-2">[Pippas et al., 2024]</span>
        </div>
      </div>
    </div>
    <div v-motion :initial="{ x: -50, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 600, duration: 400 } }" 
         class="p-3 bg-gradient-to-r from-green-50 to-transparent border-l-4 border-green-500 rounded-r-lg">
      <div class="flex items-start">
        <div class="i-carbon-checkmark-filled text-green-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
        <div>
          <span class="font-semibold">Feature dimensionality exhibits tangible impact on model performance</span>
          <span class="text-xs text-gray-500 ml-2">[Bai et al., 2024]</span>
        </div>
      </div>
    </div>
    <div v-motion :initial="{ x: -50, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 800, duration: 400 } }" 
         class="p-3 bg-gradient-to-r from-amber-50 to-transparent border-l-4 border-amber-500 rounded-r-lg">
      <div class="flex items-start">
        <div class="i-carbon-warning-alt text-amber-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
        <div>
          <span class="font-semibold">No clear winner among algorithms, though critic-only methods most frequently employed</span>
          <span class="text-xs text-gray-500 ml-2">[Fischer, 2018]</span>
        </div>
      </div>
    </div>
    <div v-motion :initial="{ x: -50, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 1000, duration: 400 } }" 
         class="p-3 bg-gradient-to-r from-purple-50 to-transparent border-l-4 border-purple-500 rounded-r-lg">
      <div class="flex items-start">
        <div class="i-carbon-warning-alt text-purple-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
        <div>
          <span class="font-semibold">Transaction costs and slippage frequently omitted from experimental setups</span>
          <span class="text-xs text-gray-500 ml-2">[Pippas et al., 2024]</span>
        </div>
      </div>
    </div>
  </div>

  <!-- Right side: Scattered images -->
  <div class="relative h-full">
    <img
      v-motion
      :initial="{ scale: 0, rotate: -15, opacity: 0, y: -30 }"
      :enter="{ scale: 1, rotate: -5, opacity: 1, y: 0, transition: { type: 'spring', stiffness: 120, damping: 10, delay: 500 } }"
      src="/assets/feature_dimension.png"
      alt="Feature Dimension Impact"
      class="absolute top-2 left-0 w-56 rounded-lg shadow-2xl border-3 border-white"
    />
    <img
      v-motion
      :initial="{ scale: 0, rotate: 15, opacity: 0, x: 50 }"
      :enter="{ scale: 1, rotate: 5, opacity: 1, x: 0, transition: { type: 'spring', stiffness: 130, damping: 11, delay: 700 } }"
      src="/assets/transaction_slippage.png"
      alt="Transaction Costs & Slippage"
      class="absolute top-28 right-2 w-52 rounded-lg shadow-2xl border-3 border-white"
    />
    <img
      v-motion
      :initial="{ scale: 0, rotate: -12, opacity: 0, y: 40 }"
      :enter="{ scale: 1, rotate: -3, opacity: 1, y: 0, transition: { type: 'spring', stiffness: 110, damping: 9, delay: 900 } }"
      src="/assets/algorithm_distribution.png"
      alt="Algorithm Distribution"
      class="absolute bottom-4 left-8 w-60 rounded-lg shadow-2xl border-3 border-white"
    />
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>



---
transition: slide-right
layoutClass: gap-2
level: 1
---

# Deliverables

<div class="text-sm opacity-80 mb-4">A published Python library for first-class, reproducible RL trading environments</div>

<div class="flex gap-6">
  <div class="flex items-center justify-center" style="flex: 0 0 48%;">
    <div class="relative w-full">
      <div v-motion :initial="{ opacity: 0, scale: 0.8 }" :enter="{ opacity: 0.3, scale: 1, transition: { delay: 200, duration: 500 } }" class="absolute -inset-3 bg-gradient-to-r from-blue-500 to-purple-500 rounded-2xl blur-xl"></div>
      <img
        v-motion
        :initial="{ x: -100, scale: 0.5, opacity: 0, rotate: -5 }"
        :enter="{ x: 0, scale: 1, opacity: 1, rotate: 0, transition: { type: 'spring', stiffness: 120, damping: 15, delay: 300 } }"
        src="/assets/pypi_screenshot.png"
        alt="PyPI Screenshot"
        class="relative rounded-xl shadow-2xl w-full border-2 border-white/20"
      />
    </div>
  </div>

  <div class="space-y-3" style="flex: 0 0 48%;">
    <div v-motion :initial="{ x: 50, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 600, duration: 300 } }" class="flex items-center p-2 rounded-lg bg-gradient-to-r from-blue-500/10 to-transparent hover:from-blue-500/20 transition-all">
      <div class="flex-shrink-0 h-10 w-10 flex items-center justify-center rounded-lg bg-gradient-to-br from-blue-500 to-blue-600 text-white mr-3 shadow-lg">
        <div class="i-carbon-assembly-reference text-lg"></div>
      </div>
      <div class="text-sm">End-to-end framework with superior design</div>
    </div>
    <div v-motion :initial="{ x: 50, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 750, duration: 300 } }" class="flex items-center p-2 rounded-lg bg-gradient-to-r from-purple-500/10 to-transparent hover:from-purple-500/20 transition-all">
      <div class="flex-shrink-0 h-10 w-10 flex items-center justify-center rounded-lg bg-gradient-to-br from-purple-500 to-purple-600 text-white mr-3 shadow-lg">
        <div class="i-carbon-plug text-lg"></div>
      </div>
      <div class="text-sm">Decoupled & interchangeable components</div>
    </div>
    <div v-motion :initial="{ x: 50, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 900, duration: 300 } }" class="flex items-center p-2 rounded-lg bg-gradient-to-r from-green-500/10 to-transparent hover:from-green-500/20 transition-all">
      <div class="flex-shrink-0 h-10 w-10 flex items-center justify-center rounded-lg bg-gradient-to-br from-green-500 to-green-600 text-white mr-3 shadow-lg">
        <div class="i-carbon-user-favorite text-lg"></div>
      </div>
      <div class="text-sm">User friendly API interface</div>
    </div>
    <div v-motion :initial="{ x: 50, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 1050, duration: 300 } }" class="flex items-center p-2 rounded-lg bg-gradient-to-r from-orange-500/10 to-transparent hover:from-orange-500/20 transition-all">
      <div class="flex-shrink-0 h-10 w-10 flex items-center justify-center rounded-lg bg-gradient-to-br from-orange-500 to-orange-600 text-white mr-3 shadow-lg">
        <div class="i-carbon-box text-lg"></div>
      </div>
      <div class="text-sm">Prebuilt components for quick start</div>
    </div>
    <div v-motion :initial="{ x: 50, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 1200, duration: 300 } }" class="flex items-center p-2 rounded-lg bg-gradient-to-r from-pink-500/10 to-transparent hover:from-pink-500/20 transition-all">
      <div class="flex-shrink-0 h-10 w-10 flex items-center justify-center rounded-lg bg-gradient-to-br from-pink-500 to-pink-600 text-white mr-3 shadow-lg">
        <div class="i-carbon-code text-lg"></div>
      </div>
      <div class="text-sm">Easily extensible for custom components</div>
    </div>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-right
level: 1
---

# Proposed Framework
<div class="text-sm opacity-70 -mt-2 mb-2">High Level Architecture and Workflow</div>

<div class="framework-flow">
  <div class="flow-grid">
    <!-- Column 1: Data -->
    <div v-motion :initial="{ y: 50, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 200, duration: 400 } }" class="flow-column">
      <div class="column-header data-header">
        <span class="header-icon">📊</span> Data
      </div>
      <div class="mini-box data-mini">
        <div class="box-title">Market Data</div>
        <small>Multi-provider</small>
      </div>
      <div class="flow-arrow animated-arrow">↓</div>
      <div class="mini-box data-mini">
        <div class="box-title">Features</div>
        <small>Indicators</small>
      </div>
    </div>
    <div v-motion :initial="{ scale: 0, opacity: 0 }" :enter="{ scale: 1, opacity: 1, transition: { delay: 400, duration: 300 } }" class="connector-col">
      <span class="connector-arrow">→</span>
    </div>
    <!-- Column 2: Environment -->
    <div v-motion :initial="{ y: 50, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 500, duration: 400 } }" class="flow-column">
      <div class="column-header env-header">
        <span class="header-icon">🏪</span> Environment
      </div>
      <div class="mini-box env-mini-special">
        <strong class="env-title">Gymnasium Trading Env</strong>
        <div class="env-subtitle">Standard RL Interface</div>
        <div class="env-divider"></div>
        <strong class="strategy-title">Pluggable Strategies:</strong>
        <div class="strategy-list">
          <span>⚡ Action</span>
          <span>👁️ Observation</span>
          <span>🎯 Reward</span>
        </div>
      </div>
    </div>
    <div v-motion :initial="{ scale: 0, opacity: 0 }" :enter="{ scale: 1, opacity: 1, transition: { delay: 700, duration: 300 } }" class="connector-col">
      <span class="connector-arrow bidirectional">⇄</span>
    </div>
    <!-- Column 3: Training -->
    <div v-motion :initial="{ y: 50, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 800, duration: 400 } }" class="flow-column">
      <div class="column-header train-header">
        <span class="header-icon">🤖</span> Training
      </div>
      <div class="mini-box train-mini">
        <div class="box-title">Agents</div>
        <small>Stable-Baselines3</small>
      </div>
      <div class="flow-arrow animated-arrow">↓</div>
      <div class="mini-box train-mini-optional">
        <div class="box-title">Tune</div>
        <small>Optional</small>
      </div>
      <div class="flow-arrow animated-arrow">↓</div>
      <div class="mini-box train-mini">
        <div class="box-title">Backtest</div>
        <small>Analyze</small>
      </div>
    </div>
    <div v-motion :initial="{ scale: 0, opacity: 0 }" :enter="{ scale: 1, opacity: 1, transition: { delay: 1000, duration: 300 } }" class="connector-col">
      <span class="connector-arrow">→</span>
    </div>
    <!-- Column 4: Deploy -->
    <div v-motion :initial="{ y: 50, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 1100, duration: 400 } }" class="flow-column">
      <div class="column-header deploy-header">
        <span class="header-icon">🚀</span> Output
      </div>
      <div class="decision-mini">
        <span class="decision-text">Iterate?</span>
      </div>
      <div class="decision-options">
        <div class="option-yes">✓ Yes: Loop</div>
        <div class="option-no">✗ No: Deploy</div>
      </div>
    </div>
  </div>
</div>

<div v-motion :initial="{ opacity: 0 }" :enter="{ opacity: 1, transition: { delay: 1300, duration: 400 } }" class="text-xs text-gray-400 mt-3 text-center italic">
  * Tuning is optional — SB3's default hyperparameters often work well for modern algorithms (PPO, SAC, TD3)
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}

.framework-flow {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 0.5rem;
  max-height: 400px;
}

.flow-grid {
  display: flex;
  align-items: stretch;
  gap: 0.5rem;
  max-width: 100%;
}

.flow-column {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.4rem;
  min-width: 140px;
}

.column-header {
  font-weight: bold;
  font-size: 0.85rem;
  padding: 0.5rem 0.8rem;
  border-radius: 10px;
  text-align: center;
  width: 100%;
  color: white;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  position: relative;
  overflow: hidden;
}

.column-header::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
  animation: shimmer 3s infinite;
}

@keyframes shimmer {
  0% { left: -100%; }
  100% { left: 100%; }
}

.header-icon {
  margin-right: 0.3rem;
}

.data-header {
  background: linear-gradient(135deg, #1e88e5, #64b5f6);
  box-shadow: 0 4px 20px rgba(30, 136, 229, 0.4);
}

.env-header {
  background: linear-gradient(135deg, #43a047, #81c784);
  box-shadow: 0 4px 20px rgba(67, 160, 71, 0.4);
}

.train-header {
  background: linear-gradient(135deg, #d81b60, #f06292);
  box-shadow: 0 4px 20px rgba(216, 27, 96, 0.4);
}

.deploy-header {
  background: linear-gradient(135deg, #fb8c00, #ffb74d);
  box-shadow: 0 4px 20px rgba(251, 140, 0, 0.4);
}

.mini-box {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  border: 2px solid;
  border-radius: 8px;
  padding: 0.5rem 0.7rem;
  text-align: center;
  font-size: 0.75rem;
  width: 100%;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.mini-box:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
}

.box-title {
  font-weight: 600;
  font-size: 0.8rem;
  margin-bottom: 0.1rem;
}

.data-mini {
  border-color: #1e88e5;
  background: linear-gradient(135deg, rgba(30, 136, 229, 0.05), rgba(100, 181, 246, 0.1));
}

.env-mini {
  border-color: #43a047;
}

.env-mini-special {
  background: linear-gradient(135deg, rgba(67, 160, 71, 0.05), rgba(129, 199, 132, 0.15));
  border: 2px solid #43a047;
  border-radius: 8px;
  padding: 0.5rem;
  text-align: left;
  font-size: 0.7rem;
  width: 100%;
  box-shadow: 0 4px 15px rgba(67, 160, 71, 0.2);
  backdrop-filter: blur(10px);
}

.env-title {
  font-size: 0.8rem;
  display: block;
}

.env-subtitle {
  font-size: 0.65rem;
  margin-top: 0.2rem;
  color: #666;
}

.env-divider {
  border-top: 1px solid rgba(67, 160, 71, 0.3);
  margin: 0.3rem 0;
}

.strategy-title {
  font-size: 0.7rem;
  display: block;
  margin-bottom: 0.2rem;
}

.strategy-list {
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
  font-size: 0.65rem;
}

.train-mini {
  border-color: #d81b60;
  background: linear-gradient(135deg, rgba(216, 27, 96, 0.05), rgba(240, 98, 146, 0.1));
}

.train-mini-optional {
  border-color: #d81b60;
  border-style: dashed;
  opacity: 0.7;
  background: linear-gradient(135deg, rgba(216, 27, 96, 0.02), rgba(240, 98, 146, 0.05));
}

.decision-mini {
  background: linear-gradient(135deg, rgba(251, 140, 0, 0.1), rgba(255, 183, 77, 0.2));
  border: 2px solid #fb8c00;
  border-radius: 20px;
  padding: 0.5rem;
  text-align: center;
  box-shadow: 0 4px 15px rgba(251, 140, 0, 0.3);
}

.decision-text {
  font-size: 0.8rem;
  font-weight: bold;
  background: linear-gradient(135deg, #fb8c00, #f57c00);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.decision-options {
  font-size: 0.65rem;
  margin-top: 0.4rem;
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.option-yes {
  color: #fb8c00;
  font-weight: 500;
}

.option-no {
  color: #43a047;
  font-weight: 500;
}

.flow-arrow {
  font-size: 1rem;
  padding: 0.1rem 0;
}

.animated-arrow {
  color: #999;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 0.5; }
  50% { opacity: 1; }
}

.connector-col {
  display: flex;
  align-items: center;
  padding: 0 0.2rem;
}

.connector-arrow {
  font-size: 1.3rem;
  font-weight: bold;
  background: linear-gradient(135deg, #667eea, #764ba2);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  filter: drop-shadow(0 2px 4px rgba(102, 126, 234, 0.3));
}

.connector-arrow.bidirectional {
  background: linear-gradient(135deg, #43a047, #d81b60);
  -webkit-background-clip: text;
  animation: glow 2s ease-in-out infinite alternate;
}

@keyframes glow {
  from { filter: drop-shadow(0 0 5px rgba(67, 160, 71, 0.5)); }
  to { filter: drop-shadow(0 0 10px rgba(216, 27, 96, 0.5)); }
}

small {
  font-size: 0.65rem;
  color: #888;
}
</style>

<!--
Notes can also sync with clicks

[click] This will be highlighted after the first click

[click] Highlighted with `count = ref(0)`

[click:3] Last click (skip two clicks)
-->

---
transition: slide-right
level: 1
---

# Core Design Patterns

<div class="grid grid-cols-3 gap-6 mt-8">
  <!-- Protocol Pattern -->
  <div v-motion :initial="{ y: 50, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 400, duration: 400 } }" 
       class="flex flex-col h-full">
    <div class="p-4 bg-gradient-to-br from-blue-50 to-blue-100 rounded-t-lg border-t-4 border-blue-500">
      <div class="flex items-center mb-3">
        <div class="i-carbon-document text-2xl text-blue-600 mr-3"></div>
        <h3 class="text-xl font-bold text-blue-700">Protocol Pattern</h3>
      </div>
      <p class="text-sm text-gray-700 leading-relaxed">
        Defines type-safe contracts for integrating diverse data sources and enables seamless extensibility across asset classes and trading environments.
      </p>
    </div>
    <div class="p-4 bg-white border-l-4 border-r-4 border-b-4 border-blue-200 rounded-b-lg flex-grow">
      <div class="space-y-2 text-sm">
        <div class="flex items-start">
          <div class="i-carbon-checkmark-outline text-blue-500 mr-2 mt-0.5 flex-shrink-0"></div>
          <span>Composition over inheritance</span>
        </div>
        <div class="flex items-start">
          <div class="i-carbon-checkmark-outline text-blue-500 mr-2 mt-0.5 flex-shrink-0"></div>
          <span>Runtime capability detection</span>
        </div>
        <div class="flex items-start">
          <div class="i-carbon-checkmark-outline text-blue-500 mr-2 mt-0.5 flex-shrink-0"></div>
          <span>Partial protocol implementation</span>
        </div>
      </div>
    </div>
  </div>

  <!-- Registry Pattern -->
  <div v-motion :initial="{ y: 50, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 600, duration: 400 } }" 
       class="flex flex-col h-full">
    <div class="p-4 bg-gradient-to-br from-green-50 to-green-100 rounded-t-lg border-t-4 border-green-500">
      <div class="flex items-center mb-3">
        <div class="i-carbon-catalog text-2xl text-green-600 mr-3"></div>
        <h3 class="text-xl font-bold text-green-700">Registry Pattern</h3>
      </div>
      <p class="text-sm text-gray-700 leading-relaxed">
        Centralizes indicator management with dynamic discovery and integration capabilities, enabling custom indicators without modifying the core system.
      </p>
    </div>
    <div class="p-4 bg-white border-l-4 border-r-4 border-b-4 border-green-200 rounded-b-lg flex-grow">
      <div class="space-y-2 text-sm">
        <div class="flex items-start">
          <div class="i-carbon-checkmark-outline text-green-500 mr-2 mt-0.5 flex-shrink-0"></div>
          <span>Decorator-based registration</span>
        </div>
        <div class="flex items-start">
          <div class="i-carbon-checkmark-outline text-green-500 mr-2 mt-0.5 flex-shrink-0"></div>
          <span>Config-driven discovery</span>
        </div>
        <div class="flex items-start">
          <div class="i-carbon-checkmark-outline text-green-500 mr-2 mt-0.5 flex-shrink-0"></div>
          <span>Zero-friction extension</span>
        </div>
      </div>
    </div>
  </div>

  <!-- Strategy Pattern -->
  <div v-motion :initial="{ y: 50, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 800, duration: 400 } }" 
       class="flex flex-col h-full">
    <div class="p-4 bg-gradient-to-br from-purple-50 to-purple-100 rounded-t-lg border-t-4 border-purple-500">
      <div class="flex items-center mb-3">
        <div class="i-carbon-network-3 text-2xl text-purple-600 mr-3"></div>
        <h3 class="text-xl font-bold text-purple-700">Strategy Pattern</h3>
      </div>
      <p class="text-sm text-gray-700 leading-relaxed">
        Encapsulates interchangeable algorithms for actions, observations, and rewards, enabling runtime selection and flexible behavior customization.
      </p>
    </div>
    <div class="p-4 bg-white border-l-4 border-r-4 border-b-4 border-purple-200 rounded-b-lg flex-grow">
      <div class="space-y-2 text-sm">
        <div class="flex items-start">
          <div class="i-carbon-checkmark-outline text-purple-500 mr-2 mt-0.5 flex-shrink-0"></div>
          <span>ABC-based interfaces</span>
        </div>
        <div class="flex items-start">
          <div class="i-carbon-checkmark-outline text-purple-500 mr-2 mt-0.5 flex-shrink-0"></div>
          <span>Constructor injection</span>
        </div>
        <div class="flex items-start">
          <div class="i-carbon-checkmark-outline text-purple-500 mr-2 mt-0.5 flex-shrink-0"></div>
          <span>Self-contained strategies</span>
        </div>
      </div>
    </div>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-up
level: 2
---

# Protocol
Composition over inheritance for flexible data source integration

<div class="grid grid-cols-2 gap-6 mt-4">
  <!-- Left side: Benefits narrative -->
  <div class="space-y-3">
    <p v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 300, duration: 400 } }" class="text-sm text-gray-600 leading-relaxed">
      Python's <span class="font-semibold text-blue-600">Protocol</span> (structural subtyping) enables <span class="font-semibold text-purple-600">capability-based composition</span> without rigid inheritance. Data sources implement only the protocols they support. Dynamic feature detection via <code class="text-xs bg-gray-100 px-1 rounded">isinstance()</code> enables runtime capability checking.
    </p>
    <div class="space-y-2 text-sm">
      <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 400, duration: 400 } }" class="flex items-start">
        <div class="i-carbon-layers text-blue-600 mr-2 mt-0.5 flex-shrink-0"></div>
        <div><span class="font-bold">Composition Freedom:</span> Mix protocols freely—no forced inheritance hierarchy</div>
      </div>
      <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 500, duration: 400 } }" class="flex items-start">
        <div class="i-carbon-connect text-green-600 mr-2 mt-0.5 flex-shrink-0"></div>
        <div><span class="font-bold">Partial Implementation:</span> Implement only supported capabilities—no stub methods</div>
      </div>
      <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 600, duration: 400 } }" class="flex items-start">
        <div class="i-carbon-catalog text-purple-600 mr-2 mt-0.5 flex-shrink-0"></div>
        <div><span class="font-bold">Runtime Detection:</span> <code class="bg-gray-100 px-1 rounded">supported_features</code> property dynamically discovers capabilities</div>
      </div>
      <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 700, duration: 400 } }" class="flex items-start">
        <div class="i-carbon-add text-amber-600 mr-2 mt-0.5 flex-shrink-0"></div>
        <div><span class="font-bold">Forward Compatible:</span> New protocols added without breaking existing sources</div>
      </div>
    </div>
  </div>

  <!-- Right side: Code example -->
  <div>
    <div class="text-xs mb-1 text-gray-600 font-semibold">Composition-Based Architecture</div>

```python {lines:true}
# Define capability protocols
@runtime_checkable
class HistoricalDataCapable(Protocol):
    def get_historical_ohlcv_data(...) -> pd.DataFrame: ...

@runtime_checkable
class NewsDataCapable(Protocol):
    def get_news_data(...) -> pd.DataFrame: ...

@runtime_checkable
class StreamingCapable(Protocol):
    def subscribe_to_updates(...): ...

# Compose only needed capabilities
class AlpacaDataLoader(
    DataSource,
    HistoricalDataCapable,
    NewsDataCapable,
    StreamingCapable  # Full-featured
):
    pass

class YFinanceDataLoader(
    DataSource,
    HistoricalDataCapable  # Historical only
):
    pass

# Dynamic feature detection
if isinstance(source, NewsDataCapable):
    news = source.get_news_data(...)  # Type-safe!
```

  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-up
class: px-20
level: 3
---

# Limitations of Traditional ABC
Why abstract base classes may not be ideal for our data sources

<div class="grid grid-cols-2 gap-4 mt-1 text-xs">
  <div class="space-y-1.5">
    <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 300, duration: 400 } }" class="border border-red-300 rounded p-2 bg-red-50">
      <div class="flex items-start mb-0.5">
        <div class="i-carbon-close-filled text-red-600 mr-1.5 flex-shrink-0" style="font-size: 0.7rem;"></div>
        <div class="font-bold text-red-800">Forced Method Implementation</div>
      </div>
      <p class="text-gray-700 leading-tight" style="font-size: 0.7rem;">All subclasses must implement every abstract method, even if they don't support that capability. Leads to meaningless stub methods like <code class="bg-red-100 px-0.5 rounded" style="font-size: 0.65rem;">raise NotImplementedError</code></p>
    </div>
    <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 450, duration: 400 } }" class="border border-red-300 rounded p-2 bg-red-50">
      <div class="flex items-start mb-0.5">
        <div class="i-carbon-close-filled text-red-600 mr-1.5 flex-shrink-0" style="font-size: 0.7rem;"></div>
        <div class="font-bold text-red-800">Rigid Inheritance Hierarchy</div>
      </div>
      <p class="text-gray-700 leading-tight" style="font-size: 0.7rem;">Single inheritance limitation forces an all-or-nothing approach. Can't mix and match capabilities freely—you're locked into one base class</p>
    </div>
    <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 600, duration: 400 } }" class="border border-red-300 rounded p-2 bg-red-50">
      <div class="flex items-start mb-0.5">
        <div class="i-carbon-close-filled text-red-600 mr-1.5 flex-shrink-0" style="font-size: 0.7rem;"></div>
        <div class="font-bold text-red-800">Breaking Changes</div>
      </div>
      <p class="text-gray-700 leading-tight" style="font-size: 0.7rem;">Adding new capabilities to the ABC breaks all existing subclasses. No forward compatibility—every change cascades to all implementations</p>
    </div>
  </div>

  <div>
    <div class="mb-0.5 text-gray-600 font-semibold" style="font-size: 0.7rem;">Traditional ABC Approach</div>

```python {lines:true}
from abc import ABC, abstractmethod

class DataSource(ABC):
    @abstractmethod
    def get_historical_data(self, ...): pass

    @abstractmethod
    def get_news_data(self, ...): pass

    @abstractmethod
    def subscribe_to_updates(self, ...): pass

# Problem: YFinance only has historical data
class YFinanceDataLoader(DataSource):
    def get_historical_data(self, ...):
        return self._fetch_data(...)  # ✓ Implemented

    def get_news_data(self, ...):
        raise NotImplementedError  # ✗ Meaningless stub

    def subscribe_to_updates(self, ...):
        raise NotImplementedError  # ✗ Meaningless stub

# Adding a new capability breaks everything!
# Now all 10+ data sources must implement it
```

  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-up
class: px-20
level: 2
---

# Registry Pattern
Managing extensible technical indicators for feature engineering

<div class="grid grid-cols-12 gap-8 mt-6">

<div class="col-span-5">
<p class="text-sm leading-relaxed">
Technical indicators are foundational signals in trading strategy formulation. While libraries like <span class="text-blue-600 font-semibold">TA-Lib</span> exist, our decorator-based registry enables:
</p>

<div class="space-y-3 text-sm">
  <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 400, duration: 400 } }"
       class="flex items-start">
    <div class="i-carbon-automatic text-blue-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
    <div>
      <span class="font-bold">Self-Registration:</span> Indicators declare themselves via decorators—no manual bookkeeping or import lists
    </div>
  </div>

  <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 600, duration: 400 } }"
       class="flex items-start">
    <div class="i-carbon-search text-green-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
    <div>
      <span class="font-bold">Dynamic Discovery:</span> Programmatically list and apply indicators from config files—enables systematic feature comparison
    </div>
  </div>

  <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 800, duration: 400 } }"
       class="flex items-start">
    <div class="i-carbon-plug text-purple-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
    <div>
      <span class="font-bold">Zero-Friction Extension:</span> Drop in new indicators without touching core code—open for extension, closed for modification
    </div>
  </div>

  <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 1000, duration: 400 } }"
       class="flex items-start">
    <div class="i-carbon-replicate text-amber-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
    <div>
      <span class="font-bold">Reproducibility:</span> Locked implementations ensure consistent calculations across experiments—no surprise changes from external libraries
    </div>
  </div>
</div>
</div>

<div class="col-span-7">

```python {lines:true}
from quantrl_lab.data.indicators import IndicatorRegistry

# Self-registration via decorator - no manual bookkeeping!
@IndicatorRegistry.register(name="SMA")
def sma(df, window=20):
    df[f"SMA_{window}"] = df["Close"].rolling(window).mean()
    return df

# Dynamic discovery
IndicatorRegistry.list_all()  # ['SMA', 'EMA', 'RSI', 'MACD', ...]

# Config-driven systematic comparison - the killer feature!
configs = [
    {"name": "SMA", "params": {"window": 20}},
    {"name": "RSI", "params": {"length": 14}}
]

for config in configs:
    df = IndicatorRegistry.apply(config["name"], df, **config["params"])

# Without Registry → Manual imports, hardcoded logic, no discovery
```

</div>

</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-up
class: px-20
level: 3
---

# Without Registry Pattern
The inferior alternatives and their pain points

<div class="grid grid-cols-3 gap-4 mt-6">

<div v-motion :initial="{ y: 30, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 300, duration: 400 } }" class="border-2 border-red-300 rounded-lg p-3 bg-red-50">
<div class="flex items-center mb-2">
  <div class="text-xl mr-2">❌</div>
  <h3 class="font-bold text-red-700">Manual Imports</h3>
</div>

````md magic-move {lines: false}
```python
from indicators import (
    sma, ema, rsi, macd,
    atr, bollinger, ...
)

df = sma(df, 20)
df = rsi(df, 14)
# hardcoded for each
```
````

<div class="mt-2 space-y-1 text-xs">
  <div>• Import hell - must know all</div>
  <div>• No programmatic discovery</div>
  <div>• Config-driven impossible</div>
  <div>• Hardcoded logic everywhere</div>
</div>
</div>

<div v-motion :initial="{ y: 30, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 500, duration: 400 } }" class="border-2 border-orange-300 rounded-lg p-3 bg-orange-50">
<div class="flex items-center mb-2">
  <div class="text-xl mr-2">⚠️</div>
  <h3 class="font-bold text-orange-700">Manual Registry</h3>
</div>

````md magic-move {lines: false}
```python
# Must manually maintain!
INDICATORS = {
    'SMA': sma,
    'EMA': ema,
    # Easy to forget
}

func = INDICATORS['SMA']
df = func(df, 20)
```
````

<div class="mt-2 space-y-1 text-xs">
  <div>• Easily gets out of sync</div>
  <div>• Typos found at runtime</div>
  <div>• Must edit core dict</div>
  <div>• Fragile and error-prone</div>
</div>
</div>

<div v-motion :initial="{ y: 30, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 700, duration: 400 } }" class="border-2 border-purple-300 rounded-lg p-3 bg-purple-50">
<div class="flex items-center mb-2">
  <div class="text-xl mr-2">🚫</div>
  <h3 class="font-bold text-purple-700">God Object</h3>
</div>

````md magic-move {lines: false}
```python
class Indicators:
    def add_sma(self, df):
        # implementation

    def add_ema(self, df):
        # implementation

    # ... 50+ methods
```
````

<div class="mt-2 space-y-1 text-xs">
  <div>• Violates Single Responsibility</div>
  <div>• Hard to test individually</div>
  <div>• Tight coupling</div>
  <div>• Extension requires subclass</div>
</div>
</div>

</div>

<div class="mt-4 p-2 bg-gradient-to-r from-green-50 via-emerald-50 to-green-50 border border-green-400 rounded-lg">
  <div class="flex items-start">
    <div class="i-carbon-checkmark-filled text-xl text-green-600 mr-2 flex-shrink-0"></div>
    <div>
      <div class="font-bold text-green-900 text-xs mb-0.5">Registry Pattern Solution</div>
      <div class="text-xs text-gray-700 leading-tight">
        <strong>Self-registration</strong> eliminates bookkeeping, <strong>dynamic discovery</strong> enables programmatic access, and <strong>zero-friction extension</strong> allows new indicators without touching core code.
      </div>
    </div>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-up
class: px-20
level: 2
---

# Strategy Pattern

Decoupling behavior with pluggable algorithms

<div class="grid gap-8 mt-4" style="grid-template-columns: 45% 55%;">

<div class="flex flex-col justify-center h-full">
  <p class="text-sm text-gray-600 leading-relaxed mb-3">
    The Strategy pattern decouples algorithmic behavior from environment logic, enabling plug-and-play experimentation with different trading approaches.
  </p>

  <div class="space-y-2 text-sm">
    <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 400, duration: 400 } }"
         class="flex items-start">
      <div class="i-carbon-code text-blue-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
      <div>
        <span class="font-bold">Abstract Interfaces:</span> ABC with <code class="bg-gray-100 px-1 rounded text-xs">handle_action()</code>, <code class="bg-gray-100 px-1 rounded text-xs">build_observation()</code>, and <code class="bg-gray-100 px-1 rounded text-xs">calculate_reward()</code>
      </div>
    </div>
    <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 600, duration: 400 } }"
         class="flex items-start">
      <div class="i-carbon-application text-green-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
      <div>
        <span class="font-bold">Concrete Strategies:</span> Self-contained implementations like <code class="bg-gray-100 px-1 rounded text-xs">StandardMarketActionStrategy</code> encapsulating trading logic
      </div>
    </div>
    <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 800, duration: 400 } }"
         class="flex items-start">
      <div class="i-carbon-plug text-purple-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
      <div>
        <span class="font-bold">Constructor Injection:</span> Pass strategy instances during initialization—swap strategies without code changes
      </div>
    </div>
    <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 1000, duration: 400 } }"
         class="flex items-start">
      <div class="i-carbon-flow text-amber-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
      <div>
        <span class="font-bold">Delegation:</span> Environment passes <code class="bg-gray-100 px-1 rounded text-xs">self</code> to strategies for independent computation
      </div>
    </div>
  </div>
</div>

<div class="flex flex-col h-full">

  <div class="text-center mt-4">
    <h5 class="text-xs font-semibold text-gray-600 mb-1">Pre-built Components</h5>

<div style="display: flex; justify-content: center;">

```mermaid {scale: 0.35}
graph LR
    subgraph Action["🎯 Action Strategy"]
        A1[Market Order]
        A2[Limit Order]
        A3[Stop Order]
        A4[Hold]
    end

    subgraph Observation["👁️ Observation Strategy"]
        O1[Portfolio State]
        O2[Market Metrics]
        O3[Risk Metrics]
    end

    subgraph Reward["🏆 Reward Strategy"]
        R1[Hold Penalty]
        R2[Invalid Action Penalty]
        R3[Portfolio Reward]
        R4[Position Sizing Reward]
        R5[Trend Following Reward]
        R6[...]
    end

    %% Subgraph Styling with rounded corners and gradients
    style Action fill:#e1f5fe,stroke:#0288d1,stroke-width:3px,rx:12,ry:12
    style Observation fill:#f3e5f5,stroke:#8e24aa,stroke-width:3px,rx:12,ry:12
    style Reward fill:#e8f5e9,stroke:#43a047,stroke-width:3px,rx:12,ry:12

    %% Action nodes
    style A1 fill:#81d4fa,stroke:#0277bd,stroke-width:2px,rx:8,ry:8
    style A2 fill:#81d4fa,stroke:#0277bd,stroke-width:2px,rx:8,ry:8
    style A3 fill:#81d4fa,stroke:#0277bd,stroke-width:2px,rx:8,ry:8
    style A4 fill:#81d4fa,stroke:#0277bd,stroke-width:2px,rx:8,ry:8

    %% Observation nodes
    style O1 fill:#ce93d8,stroke:#6a1b9a,stroke-width:2px,rx:8,ry:8
    style O2 fill:#ce93d8,stroke:#6a1b9a,stroke-width:2px,rx:8,ry:8
    style O3 fill:#ce93d8,stroke:#6a1b9a,stroke-width:2px,rx:8,ry:8

    %% Reward nodes
    style R1 fill:#81c784,stroke:#2e7d32,stroke-width:2px,rx:8,ry:8
    style R2 fill:#81c784,stroke:#2e7d32,stroke-width:2px,rx:8,ry:8
    style R3 fill:#81c784,stroke:#2e7d32,stroke-width:2px,rx:8,ry:8
    style R4 fill:#81c784,stroke:#2e7d32,stroke-width:2px,rx:8,ry:8
    style R5 fill:#81c784,stroke:#2e7d32,stroke-width:2px,rx:8,ry:8
    style R6 fill:#81c784,stroke:#2e7d32,stroke-width:2px,rx:8,ry:8
```

</div>

  </div>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>


---
transition: slide-up
class: px-20
level: 3
---

### Strategy Pattern in Action

<div class="grid gap-4 mt-3" style="grid-template-columns: 48% 52%;">

<div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 300, duration: 500 } }" style="max-height: 420px; overflow-y: auto;">

```python {lines:true, fontSize: '7px'}
# The Strategy Interface
class BaseActionStrategy(ABC):
    @abstractmethod
    def define_action_space(self) -> gym.spaces.Space:
        """Defines the action space."""
        pass
    @abstractmethod
    def handle_action(self, env_self, action):
        """Handles agent action in environment."""
        pass

# A Concrete Strategy
class StandardMarketActionStrategy(BaseActionStrategy):
    def define_action_space(self) -> gym.spaces.Space:
        # 3D Box: [action_type, amount, price_modifier]
        return gym.spaces.Box(
            low=np.array([0, 0.0, 0.9]),
            high=np.array([7, 1.0, 1.1]),
            dtype=np.float32
        )

    def handle_action(self, env_self, action):
        action_type = Actions(int(action[0]))
        amount = float(np.clip(action[1], 0, 1))
        price_mod = float(np.clip(action[2], 0.9, 1.1))
        # Execute order via portfolio...
        return (action_type, amount, price_mod), info
```

</div>

<div v-motion :initial="{ x: 30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 500, duration: 500 } }" style="max-height: 420px; overflow-y: auto;">

```python {lines:true, fontSize: '7px'}
# Delegation in step() function
class SingleStockTradingEnv:
    def __init__(
        self,
        action_strategy: BaseActionStrategy,
        observation_strategy: BaseObservationStrategy,
        reward_strategy: BaseRewardStrategy
    ):
        self.action_strategy = action_strategy
        self.observation_strategy = observation_strategy
        self.reward_strategy = reward_strategy

    def step(self, action):
        # Delegate to action strategy
        self.action_strategy.handle_action(self, action)

        # Delegate to observation strategy
        obs = self.observation_strategy.build_observation(self)

        # Delegate to reward strategy
        reward = self.reward_strategy.calculate_reward(self)

        # Strategy lifecycle hook
        self.reward_strategy.on_step_end(self)

        return obs, reward, done, truncated, info
```

<div class="mt-4">
  <p class="text-xs text-gray-600 italic leading-tight">
    <span class="font-semibold text-purple-700">Full Delegation:</span> <code class="bg-purple-50 px-1 rounded">step()</code> delegates action handling, observation building, and reward calculation to strategy objects—enabling complete behavior customization.
  </p>
</div>

</div>

</div>

<style>
h1, h3 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-up
class: px-20
level: 3
---

### Without Strategy Pattern: Monolithic Design

<div class="grid gap-6 mt-4" style="grid-template-columns: 58% 42%;">

<div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 300, duration: 500 } }" style="max-height: 440px; overflow-y: auto;">

```python {lines:true, fontSize: '7px'}
class MonolithicTradingEnv:
    def __init__(self, df, initial_balance=10000):
        self.df = df
        self.balance = initial_balance
        self.position = 0
        # All behavior hardcoded in __init__

    def step(self, action):
        # Action handling hardcoded
        if action[0] == 0:  # Market buy
            shares = int(self.balance * action[1] / self.current_price)
            cost = shares * self.current_price
            self.balance -= cost
            self.position += shares
        elif action[0] == 1:  # Market sell
            shares = int(self.position * action[1])
            revenue = shares * self.current_price
            self.balance += revenue
            self.position -= shares
        elif action[0] == 2:  # Limit order
            # Complex limit order logic hardcoded here...
            pass
        # ... 5 more action types hardcoded

        # Observation building hardcoded
        obs = np.array([
            self.balance / self.initial_balance,
            self.position,
            self.current_price,
            self.df['sma_20'].iloc[self.step_count],
            self.df['rsi'].iloc[self.step_count],
            # ... 50 more features hardcoded
        ])

        # Reward calculation hardcoded
        portfolio_value = self.balance + self.position * self.current_price
        reward = (portfolio_value - self.prev_value) / self.prev_value

        if action[0] == 4:  # Hold penalty
            reward -= 0.01
        if self.position == 0 and action[0] in [1, 3]:  # Invalid
            reward -= 0.1
        # ... 10 more reward components hardcoded

        return obs, reward, done, truncated, info
```

</div>

<div v-motion :initial="{ x: 30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 500, duration: 500 } }">
  <div class="mb-3">
    <h4 class="text-red-700 font-bold text-xs mb-2 border-b-2 border-red-400 pb-1">❌ Problems</h4>
    <ul class="space-y-1 text-[0.6rem]">
      <li class="flex items-start gap-1.5">
        <span class="text-red-600 font-bold flex-shrink-0">•</span>
        <span class="text-gray-700 leading-snug"><strong class="text-red-800">Tight Coupling:</strong> Actions, observations, rewards intertwined</span>
      </li>
      <li class="flex items-start gap-1.5">
        <span class="text-red-600 font-bold flex-shrink-0">•</span>
        <span class="text-gray-700 leading-snug"><strong class="text-red-800">Hard to Extend:</strong> Must modify <code class="bg-gray-100 px-0.5 rounded text-[0.55rem]">step()</code></span>
      </li>
      <li class="flex items-start gap-1.5">
        <span class="text-red-600 font-bold flex-shrink-0">•</span>
        <span class="text-gray-700 leading-snug"><strong class="text-red-800">No Isolation:</strong> Cannot test independently</span>
      </li>
      <li class="flex items-start gap-1.5">
        <span class="text-red-600 font-bold flex-shrink-0">•</span>
        <span class="text-gray-700 leading-snug"><strong class="text-red-800">Code Duplication:</strong> Copy entire class</span>
      </li>
    </ul>
  </div>

  <div>
    <h4 class="text-purple-700 font-bold text-xs mb-2 border-b-2 border-purple-400 pb-1">✓ Solution</h4>
    <ul class="space-y-1 text-[0.6rem]">
      <li class="flex items-start gap-1.5">
        <span class="text-purple-600 font-bold flex-shrink-0">•</span>
        <span class="text-gray-700 leading-snug"><strong class="text-purple-800">Strategy Pattern:</strong> Decouples into pluggable components for flexible experimentation</span>
      </li>
    </ul>
  </div>
</div>

</div>

<style>
h1, h3 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-right
level: 1
---

# Design → Discovery
How architectural choices empower systematic insight generation

<div class="grid grid-cols-2 gap-8 mt-4">
  <!-- Left side: The narrative -->
  <div class="space-y-2">
    <p class="text-xs text-gray-700 leading-relaxed">
      Our design patterns don't just organize code—they <span class="font-semibold text-purple-600">fundamentally enable discovery</span> by making complex behaviors <span class="font-semibold text-blue-600">observable</span> and <span class="font-semibold text-green-600">reproducible</span>.
    </p>
    <div class="space-y-2">
      <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 400, duration: 400 } }"
           class="p-2 bg-gradient-to-r from-purple-50 to-transparent border-l-4 border-purple-500 rounded-r-lg">
        <div class="flex items-start">
          <div class="i-carbon-network-3 text-purple-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
          <div class="text-xs">
            <div class="font-bold text-purple-700 mb-0.5">Strategy Pattern</div>
            <div class="text-gray-600 leading-tight">
              Pluggable reward and action strategies → <strong>Rapid experimentation</strong> that surfaces emergent agent behaviors invisible in monolithic frameworks
            </div>
          </div>
        </div>
      </div>
      <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 600, duration: 400 } }"
           class="p-2 bg-gradient-to-r from-green-50 to-transparent border-l-4 border-green-500 rounded-r-lg">
        <div class="flex items-start">
          <div class="i-carbon-catalog text-green-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
          <div class="text-xs">
            <div class="font-bold text-green-700 mb-0.5">Registry Pattern</div>
            <div class="text-gray-600 leading-tight">
              Centralized indicator management → <strong>Systematic feature comparison</strong> to identify which signals drive performance
            </div>
          </div>
        </div>
      </div>
      <div v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 800, duration: 400 } }"
           class="p-2 bg-gradient-to-r from-blue-50 to-transparent border-l-4 border-blue-500 rounded-r-lg">
        <div class="flex items-start">
          <div class="i-carbon-document text-blue-600 text-lg mr-2 mt-0.5 flex-shrink-0"></div>
          <div class="text-xs">
            <div class="font-bold text-blue-700 mb-0.5">Protocol Pattern</div>
            <div class="text-gray-600 leading-tight">
              Type-safe data contracts → <strong>Diverse data integration</strong> across sources and asset classes, enabling richer observations and deeper insights
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Right side: Visual representation -->
  <div class="flex items-center justify-center">

```mermaid{scale: 0.55}
flowchart LR
    subgraph Design["🎨 Design"]
        D1["Strategy<br/>Pattern"]
        D2["Registry<br/>Pattern"]
        D3["Protocol<br/>Pattern"]
    end

    subgraph Enable["⚡ Enable"]
        E1["Rapid<br/>Experimentation"]
        E2["Systematic<br/>Comparison"]
        E3["Diverse Data<br/>Integration"]
    end

    subgraph Discover["💡 Discover"]
        I1["Emergent<br/>Behaviors"]
        I2["Optimal<br/>Features"]
        I3["Richer<br/>Insights"]
    end

    D1 ==> E1
    D2 ==> E2
    D3 ==> E3

    E1 ==> I1
    E2 ==> I2
    E3 ==> I3

    style Design fill:#f3e5f5,stroke:#8e24aa,stroke-width:2.5px,rx:8,ry:8
    style Enable fill:#e8f5e9,stroke:#43a047,stroke-width:2.5px,rx:8,ry:8
    style Discover fill:#fff3e0,stroke:#fb8c00,stroke-width:2.5px,rx:8,ry:8

    style D1 fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,rx:5,ry:5
    style D2 fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,rx:5,ry:5
    style D3 fill:#e1bee7,stroke:#8e24aa,stroke-width:2px,rx:5,ry:5

    style E1 fill:#c8e6c9,stroke:#43a047,stroke-width:2px,rx:5,ry:5
    style E2 fill:#c8e6c9,stroke:#43a047,stroke-width:2px,rx:5,ry:5
    style E3 fill:#c8e6c9,stroke:#43a047,stroke-width:2px,rx:5,ry:5

    style I1 fill:#ffe0b2,stroke:#fb8c00,stroke-width:2px,rx:5,ry:5
    style I2 fill:#ffe0b2,stroke:#fb8c00,stroke-width:2px,rx:5,ry:5
    style I3 fill:#ffe0b2,stroke:#fb8c00,stroke-width:2px,rx:5,ry:5
```

  </div>
</div>

<div v-motion :initial="{ y: 30, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 1000, duration: 400 } }"
     class="mt-3 p-2 bg-gradient-to-r from-amber-50 via-orange-50 to-amber-50 border border-amber-300 rounded-lg">
  <div class="flex items-start">
    <div class="i-carbon-light-filled text-xl text-amber-600 mr-2 mt-0.5 flex-shrink-0"></div>
    <div>
      <div class="font-bold text-amber-900 text-xs mb-0.5">Key Insight</div>
      <div class="text-xs text-gray-700 leading-tight">
        Unlike monolithic frameworks where components are tightly coupled, our <strong>composable architecture</strong> isolates variables, making subtle patterns—like reward exploitation strategies—<strong>clearly observable</strong> rather than buried in complexity.
      </div>
    </div>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-right
level: 1
---

# Experiment Set up
How to configure an experiment end-to-end

<div class="grid grid-cols-2 gap-6 mt-4">
  <!-- Left side: Configuration steps as cards -->
  <div class="space-y-2">
    <div class="grid grid-cols-2 gap-2">
      <!-- Data Configuration Card -->
      <div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 300, duration: 400 } }" class="bg-gradient-to-br from-blue-50 to-blue-100 border-l-3 border-blue-500 rounded-lg p-2.5 shadow-sm hover:shadow-md transition-shadow">
        <div class="flex items-center gap-2 mb-1">
          <div class="i-carbon-data-base text-blue-600 text-lg"></div>
          <span class="font-bold text-blue-800 text-xs">Data Config</span>
        </div>
        <p class="text-xs text-gray-600 leading-snug">Training & testing datasets with historical market data</p>
      </div>
      <!-- Action Strategy Card -->
      <div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 400, duration: 400 } }" class="bg-gradient-to-br from-green-50 to-green-100 border-l-3 border-green-500 rounded-lg p-2.5 shadow-sm hover:shadow-md transition-shadow">
        <div class="flex items-center gap-2 mb-1">
          <div class="i-carbon-send text-green-600 text-lg"></div>
          <span class="font-bold text-green-800 text-xs">Action Strategy</span>
        </div>
        <p class="text-xs text-gray-600 leading-snug">Trade execution mimicking your brokerage platform</p>
      </div>
      <!-- Observation Strategy Card -->
      <div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 500, duration: 400 } }" class="bg-gradient-to-br from-purple-50 to-purple-100 border-l-3 border-purple-500 rounded-lg p-2.5 shadow-sm hover:shadow-md transition-shadow">
        <div class="flex items-center gap-2 mb-1">
          <div class="i-carbon-view text-purple-600 text-lg"></div>
          <span class="font-bold text-purple-800 text-xs">Observation</span>
        </div>
        <p class="text-xs text-gray-600 leading-snug">Market state & portfolio info the agent observes</p>
      </div>
      <!-- Reward Strategy Card -->
      <div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 600, duration: 400 } }" class="bg-gradient-to-br from-amber-50 to-amber-100 border-l-3 border-amber-500 rounded-lg p-2.5 shadow-sm hover:shadow-md transition-shadow">
        <div class="flex items-center gap-2 mb-1">
          <div class="i-carbon-trophy text-amber-600 text-lg"></div>
          <span class="font-bold text-amber-800 text-xs">Reward Strategy</span>
        </div>
        <p class="text-xs text-gray-600 leading-snug">Weighted functions for risk appetite & objectives</p>
      </div>
      <!-- RL Algorithm Card -->
      <div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 700, duration: 400 } }" class="bg-gradient-to-br from-pink-50 to-pink-100 border-l-3 border-pink-500 rounded-lg p-2.5 shadow-sm hover:shadow-md transition-shadow">
        <div class="flex items-center gap-2 mb-1">
          <div class="i-carbon-machine-learning text-pink-600 text-lg"></div>
          <span class="font-bold text-pink-800 text-xs">RL Algorithm</span>
        </div>
        <p class="text-xs text-gray-600 leading-snug">SAC, PPO, A2C, and more algorithms</p>
      </div>
      <!-- Training Parameters Card -->
      <div v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 800, duration: 400 } }" class="bg-gradient-to-br from-indigo-50 to-indigo-100 border-l-3 border-indigo-500 rounded-lg p-2.5 shadow-sm hover:shadow-md transition-shadow">
        <div class="flex items-center gap-2 mb-1">
          <div class="i-carbon-settings-adjust text-indigo-600 text-lg"></div>
          <span class="font-bold text-indigo-800 text-xs">Training Params</span>
        </div>
        <p class="text-xs text-gray-600 leading-snug">Timesteps duration & evaluation episodes</p>
      </div>
    </div>
  </div>

  <!-- Right side: Code example with better styling -->
  <div>
    <div class="bg-gradient-to-r from-blue-600 to-purple-600 px-4 py-2 flex items-center gap-2 rounded-t-xl">
      <div class="i-carbon-code text-white text-sm"></div>
      <span class="text-white text-xs font-semibold">experiment.py</span>
    </div>

```python
# Create environment configuration factory
exp_config = BacktestRunner.create_env_config_factory(
    train_data=train_data_df,
    test_data=test_data_df,
    action_strategy=action_strategy,
    reward_strategy=reward_strategy,
    observation_strategy=observation_strategy,
)
# Run experiment with SAC algorithm
results = runner.run_single_experiment(
    SAC, # RL algorithm (e.g., SAC, PPO, A2C)
    exp_config, # Environment configuration
    total_timesteps=50000, # Training duration
    num_eval_episodes=3 # Evaluation episodes
)
```

  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

---
transition: slide-right
level: 1
---

# Sample Experiment
<div class="text-xs opacity-60 -mt-1 mb-2">For illustration</div>

<div class="config-container" v-motion :initial="{ scale: 0.9, opacity: 0 }" :enter="{ scale: 1, opacity: 1, transition: { duration: 500 } }">
  <div class="config-glow"></div>
  <div class="config-header">
    <div class="header-icon-wrapper">
      <div class="i-carbon-settings text-sm"></div>
    </div>
    <h3>Component Configuration</h3>
  </div>
  <div class="config-grid">
    <div class="config-item config-item-highlight" v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 200, duration: 400 } }">
      <div class="config-label">
        <div class="i-carbon-finance mr-1 text-blue-500"></div>
        Symbol
      </div>
      <div class="config-value">
        <span class="symbol-badge">MU</span>
        <span class="text-xs opacity-60">(Micron Technology)</span>
      </div>
    </div>
    <div class="config-item config-item-highlight" v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 300, duration: 400 } }">
      <div class="config-label">
        <div class="i-carbon-calendar mr-1 text-purple-500"></div>
        Date Ranges
      </div>
      <div class="config-value">
        <div class="date-ranges">
          <div class="date-range-item">
            <span class="date-label train">Train:</span>
            <span>2022-01-31 → 2024-11-12</span>
          </div>
          <div class="date-range-item">
            <span class="date-label test">Test:</span>
            <span>2024-11-13 → 2025-07-29</span>
          </div>
        </div>
      </div>
    </div>
    <div class="config-item" v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 400, duration: 400 } }">
      <div class="config-label">
        <div class="i-carbon-machine-learning-model mr-1 text-pink-500"></div>
        RL Algorithm
      </div>
      <div class="config-value"><span class="algo-badge">SAC</span> Soft Actor-Critic</div>
    </div>
    <div class="config-item" v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 450, duration: 400 } }">
      <div class="config-label">
        <div class="i-carbon-settings-adjust mr-1 text-orange-500"></div>
        Environment
      </div>
      <div class="config-value">
        $100K · 0.1% fee · 0.05% slip
      </div>
    </div>
    <div class="config-item config-item-wide" v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 500, duration: 400 } }">
      <div class="config-label">
        <div class="i-carbon-send mr-1 text-green-500"></div>
        Action Strategy
      </div>
      <div class="config-value">
        <span class="font-semibold">StandardMarketAction</span>
        <div class="action-breakdown">
          <span class="action-item">Hold</span>
          <span class="action-item">Buy</span>
          <span class="action-item">Sell</span>
          <span class="action-item">LimitBuy</span>
          <span class="action-item">LimitSell</span>
          <span class="action-item">StopLoss</span>
          <span class="action-item">TakeProfit</span>
        </div>
      </div>
    </div>
    <div class="config-item config-item-wide" v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 600, duration: 400 } }">
      <div class="config-label">
        <div class="i-carbon-view mr-1 text-cyan-500"></div>
        Observation Strategy
      </div>
      <div class="config-value">
        <span class="font-semibold">PortfolioWithTrend</span>
        <div class="obs-breakdown">
          <div class="obs-category">
            <span class="obs-title">Market Window:</span>
            <span>Normalized OHLCV history</span>
          </div>
          <div class="obs-category">
            <span class="obs-title">Portfolio (9 features):</span>
            <span>Balance ratio, Position size, Unrealized P&L, Price position, Volatility, Trend strength, Risk/reward, SL distance, TP distance</span>
          </div>
        </div>
      </div>
    </div>
    <div class="config-item config-item-wide config-item-reward" v-motion :initial="{ y: 20, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 800, duration: 400 } }">
      <div class="config-label">
        <div class="i-carbon-trophy mr-1 text-yellow-500"></div>
        Reward Strategy
      </div>
      <div class="config-value">
        <span class="font-semibold">WeightedCompositeReward</span>
        <div class="reward-breakdown">
          <div class="reward-item">
            <div class="reward-bar" style="width: 40%; background: linear-gradient(90deg, #4facfe 0%, #00f2fe 100%);"></div>
            <span>Portfolio return (0.4)</span>
          </div>
          <div class="reward-item">
            <div class="reward-bar" style="width: 20%; background: linear-gradient(90deg, #fa709a 0%, #fee140 100%);"></div>
            <span>Invalid action penalty (0.2)</span>
          </div>
          <div class="reward-item">
            <div class="reward-bar" style="width: 30%; background: linear-gradient(90deg, #30cfd0 0%, #330867 100%);"></div>
            <span>Trend following (0.3)</span>
          </div>
          <div class="reward-item">
            <div class="reward-bar" style="width: 10%; background: linear-gradient(90deg, #a8edea 0%, #fed6e3 100%);"></div>
            <span>Hold penalty (0.1)</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}

.config-container {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 10px;
  padding: 0.5rem;
  box-shadow: 0 8px 30px rgba(102, 126, 234, 0.4);
  position: relative;
  overflow: hidden;
}

.config-glow {
  position: absolute;
  top: -2px;
  left: -2px;
  right: -2px;
  bottom: -2px;
  background: linear-gradient(45deg, #ff6b6b, #4ecdc4, #45b7d1, #96e6a1, #dda0dd, #ff6b6b);
  background-size: 400% 400%;
  border-radius: 12px;
  z-index: -1;
  animation: gradientBorder 8s ease infinite;
  filter: blur(8px);
  opacity: 0.7;
}

@keyframes gradientBorder {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.config-container::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
  animation: rotate 20s linear infinite;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.config-header {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  margin-bottom: 0.3rem;
  color: white;
  position: relative;
  z-index: 1;
}

.header-icon-wrapper {
  background: rgba(255, 255, 255, 0.2);
  padding: 0.3rem;
  border-radius: 6px;
  animation: pulse-icon 2s ease-in-out infinite;
}

@keyframes pulse-icon {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.1); }
}

.config-header h3 {
  font-size: 0.8rem;
  font-weight: 700;
  background: none;
  -webkit-text-fill-color: white;
  margin: 0;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.config-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.3rem;
  position: relative;
  z-index: 1;
}

.config-item-wide {
  grid-column: span 2;
}

.config-item {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 5px;
  padding: 0.3rem 0.4rem;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-left: 3px solid #a0aec0;
  transition: all 0.3s ease;
}

.config-item:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  border-color: rgba(102, 126, 234, 0.5);
}

.config-label {
  font-size: 0.55rem;
  font-weight: 700;
  color: #667eea;
  text-transform: uppercase;
  letter-spacing: 0.03em;
  margin-bottom: 0.1rem;
  display: flex;
  align-items: center;
}

.config-value {
  font-size: 0.65rem;
  color: #2d3748;
  line-height: 1.2;
}

.config-item-highlight {
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.98), rgba(240, 240, 255, 0.95));
  border-left: 3px solid #667eea;
}

.config-item-reward {
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.98), rgba(255, 250, 240, 0.95));
  border-left: 3px solid #f6ad55;
}

.symbol-badge {
  display: inline-block;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  padding: 0.1rem 0.3rem;
  border-radius: 4px;
  font-weight: 700;
  font-size: 0.7rem;
  margin-right: 0.2rem;
  box-shadow: 0 2px 4px rgba(102, 126, 234, 0.3);
}

.algo-badge {
  display: inline-block;
  background: linear-gradient(135deg, #ed64a6, #d53f8c);
  color: white;
  padding: 0.1rem 0.3rem;
  border-radius: 3px;
  font-weight: 600;
  font-size: 0.6rem;
  margin-right: 0.2rem;
  box-shadow: 0 2px 4px rgba(237, 100, 166, 0.3);
}

.reward-breakdown {
  margin-top: 0.15rem;
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
}

.reward-item {
  display: flex;
  align-items: center;
  gap: 0.3rem;
}

.reward-bar {
  height: 4px;
  border-radius: 2px;
  min-width: 25px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.reward-item span {
  font-size: 0.55rem;
  color: #4a5568;
}

.date-ranges {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

.date-range-item {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  font-size: 0.6rem;
}

.date-label {
  font-weight: 600;
  padding: 0.1rem 0.25rem;
  border-radius: 3px;
  font-size: 0.5rem;
}

.date-label.train {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
}

.date-label.test {
  background: linear-gradient(135deg, #f093fb, #f5576c);
  color: white;
}

.obs-breakdown {
  margin-top: 0.15rem;
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
}

.obs-category {
  display: flex;
  flex-wrap: wrap;
  gap: 0.2rem;
  font-size: 0.55rem;
  line-height: 1.3;
}

.obs-title {
  font-weight: 600;
  color: #667eea;
}

.action-breakdown {
  margin-top: 0.15rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.2rem;
}

.action-item {
  display: inline-block;
  background: linear-gradient(135deg, #48bb78, #38a169);
  color: white;
  padding: 0.05rem 0.25rem;
  border-radius: 3px;
  font-size: 0.5rem;
  font-weight: 600;
}
</style>

---
transition: slide-up
level: 2
---

# Benchmarking Results

<div class="results-container">
  <table class="results-table">
    <thead>
      <tr>
        <th>Strategy</th>
        <th>Total Return</th>
        <th>Annual Return</th>
        <th>Sharpe Ratio</th>
        <th>Max Drawdown</th>
        <th>Win Rate</th>
      </tr>
    </thead>
    <tbody>
      <tr v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 400, duration: 400 } }">
        <td class="strategy-name">NASDAQ</td>
        <td>10.13%</td>
        <td>15.00%</td>
        <td>0.48</td>
        <td class="negative">-24.32%</td>
        <td>57.80%</td>
      </tr>
      <tr v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 500, duration: 400 } }">
        <td class="strategy-name">S&P 500</td>
        <td>6.76%</td>
        <td>9.93%</td>
        <td>0.37</td>
        <td class="negative">-18.90%</td>
        <td>57.80%</td>
      </tr>
      <tr v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 600, duration: 400 } }">
        <td class="strategy-name">Dollar Cost Averaging</td>
        <td>16.54%</td>
        <td>24.82%</td>
        <td>0.35</td>
        <td class="negative">-40.75%</td>
        <td>52.60%</td>
      </tr>
      <tr class="highlight-row" v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 700, duration: 400 } }">
        <td class="strategy-name"><strong>RL Agent</strong></td>
        <td><strong>10.39%</strong></td>
        <td><strong>17.56%</strong></td>
        <td><strong>0.25</strong></td>
        <td class="negative"><strong>-39.30%</strong></td>
        <td><strong>50.33%</strong></td>
      </tr>
      <tr v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 800, duration: 400 } }">
        <td class="strategy-name">Buy and Hold</td>
        <td>11.73%</td>
        <td>17.43%</td>
        <td>0.24</td>
        <td class="negative">-40.75%</td>
        <td>52.60%</td>
      </tr>
      <tr v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 900, duration: 400 } }">
        <td class="strategy-name">DJI</td>
        <td>2.00%</td>
        <td>2.91%</td>
        <td>0.05</td>
        <td class="negative">-16.37%</td>
        <td>50.29%</td>
      </tr>
    </tbody>
  </table>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}

.results-container {
  margin-top: 1.5rem;
  overflow-x: auto;
}

.results-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  background: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
}

.results-table thead {
  background: linear-gradient(135deg, #0f766e 0%, #14b8a6 100%);
  color: white;
}

.results-table th {
  padding: 0.75rem 1rem;
  text-align: left;
  font-weight: 700;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.results-table th:first-child {
  border-top-left-radius: 10px;
}

.results-table th:last-child {
  border-top-right-radius: 10px;
}

.results-table tbody tr {
  border-bottom: 1px solid #e5e7eb;
  transition: all 0.3s ease;
}

.results-table tbody tr:last-child {
  border-bottom: none;
}

.results-table tbody tr:nth-child(even) {
  background-color: #f9fafb;
}

.results-table tbody tr:hover {
  background-color: #ecfdf5;
  transform: scale(1.01);
  box-shadow: 0 4px 12px rgba(20, 184, 166, 0.1);
}

.results-table tbody tr.highlight-row {
  background: linear-gradient(90deg, #d1fae5 0%, #a7f3d0 100%);
  border-left: 4px solid #10b981;
}

.results-table tbody tr.highlight-row:hover {
  background: linear-gradient(90deg, #a7f3d0 0%, #6ee7b7 100%);
}

.results-table td {
  padding: 0.7rem 1rem;
  font-size: 0.85rem;
  color: #374151;
}

.results-table td.strategy-name {
  font-weight: 600;
  color: #0f766e;
}

.results-table td.negative {
  color: #dc2626;
  font-weight: 500;
}

.results-table tbody tr.highlight-row td.strategy-name {
  color: #065f46;
}
</style>

---
transition: slide-up
level: 2
---

# Action Distribution
Analyzing the RL agent's trading behavior patterns

<div class="image-grid">
  <div class="image-card" v-motion :initial="{ y: 30, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 400, duration: 500 } }">
    <div class="image-wrapper">
      <img src="/assets/inspection.png" alt="Inspection">
    </div>
    <div class="image-caption">
      <div class="caption-icon">
        <div class="i-carbon-analytics text-sm"></div>
      </div>
      <span>Action Distribution by Type</span>
    </div>
  </div>

  <div class="image-card" v-motion :initial="{ y: 30, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 600, duration: 500 } }">
    <div class="image-wrapper">
      <img src="/assets/output.png" alt="Output">
    </div>
    <div class="image-caption">
      <div class="caption-icon">
        <div class="i-carbon-chart-treemap text-sm"></div>
      </div>
      <span>Temporal Action Patterns</span>
    </div>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}

.image-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
  margin-top: 2rem;
  padding: 0 2rem;
}

.image-card {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.image-wrapper {
  position: relative;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 3px;
}

.image-wrapper::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 16px;
  padding: 3px;
  background: linear-gradient(135deg, #667eea, #764ba2, #f093fb, #4facfe);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.image-card:hover .image-wrapper::before {
  opacity: 1;
}

.image-wrapper img {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 14px;
  background: white;
}

.image-card:hover .image-wrapper {
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 30px 80px rgba(102, 126, 234, 0.25);
}

.image-caption {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 0.75rem;
  padding: 0.5rem 0.75rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 8px;
  color: white;
  font-size: 0.7rem;
  font-weight: 600;
}

.caption-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 6px;
}
</style>

---
transition: slide-up
level: 2
---

# Insights
What can we infer from this experiment?

<div class="insights-container">
  <div class="insight-card" v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 300, duration: 400 } }">
    <div class="insight-number">1</div>
    <div class="insight-content">
      <h3 class="insight-title">Emergent Trading Behavior</h3>
      <p class="insight-text">
        The agent exhibits a <strong>strong preference for limit buy orders</strong>, representing an intelligent emergent strategy that exploits the reward structure.
      </p>
    </div>
  </div>

  <div class="insight-card" v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 500, duration: 400 } }">
    <div class="insight-number">2</div>
    <div class="insight-content">
      <h3 class="insight-title">Risk-Free Optionality</h3>
      <p class="insight-text">
        Limit orders incur <strong>no penalties when unfilled</strong>, providing consequence-free optionality. The agent strategically places speculative limit buys at favorable prices without risk.
      </p>
    </div>
  </div>

  <div class="insight-card" v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 700, duration: 400 } }">
    <div class="insight-number">3</div>
    <div class="insight-content">
      <h3 class="insight-title">Enhanced Dollar Cost Averaging</h3>
      <p class="insight-text">
        This behavior augments traditional DCA with a <strong>risk-free enhancement</strong>—systematically attempting to capture price dips while maintaining regular position accumulation.
      </p>
    </div>
  </div>

  <div class="insight-card highlight" v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 900, duration: 400 } }">
    <div class="insight-number">4</div>
    <div class="insight-content">
      <h3 class="insight-title">Future Refinement Opportunity</h3>
      <p class="insight-text">
        Highlights potential for <strong>reward design improvements</strong> to better align with realistic trading costs and opportunity costs of capital allocation.
      </p>
    </div>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}

.insights-container {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  margin-top: 0.8rem;
  padding: 0 1rem;
}

.insight-card {
  background: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
  border-radius: 10px;
  padding: 0.6rem 0.8rem;
  border-left: 4px solid #667eea;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  display: flex;
  align-items: flex-start;
  gap: 0.8rem;
}

.insight-card:hover {
  transform: translateX(4px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.2);
}

.insight-card.highlight {
  background: linear-gradient(135deg, #fffbeb 0%, #fef3c7 100%);
  border-left-color: #f59e0b;
}

.insight-card.highlight:hover {
  box-shadow: 0 6px 20px rgba(245, 158, 11, 0.25);
}

.insight-number {
  min-width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50%;
  color: white;
  font-weight: 700;
  font-size: 0.75rem;
  flex-shrink: 0;
}

.insight-card.highlight .insight-number {
  background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
}

.insight-content {
  flex: 1;
}

.insight-title {
  font-size: 0.75rem;
  font-weight: 700;
  color: #1f2937;
  margin-bottom: 0.25rem;
}

.insight-text {
  font-size: 0.6rem;
  line-height: 1.5;
  color: #4b5563;
  margin: 0;
}

.insight-text strong {
  color: #667eea;
  font-weight: 600;
}

.insight-card.highlight .insight-text strong {
  color: #d97706;
}
</style>

---
transition: slide-right
level: 1
---

# Limitations

<div class="limitations-container">
  <div class="limitation-card" v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 300, duration: 400 } }">
    <div class="limitation-number amber">1</div>
    <div class="limitation-body">
      <h3 class="limitation-title">Data Accessibility Constraints</h3>
      <div class="limitation-points">
        <div class="limitation-point"><span class="point-marker amber"></span>Paywall barriers for high-quality signals</div>
        <div class="limitation-point"><span class="point-marker amber"></span>Rate limiting on free data sources</div>
        <div class="limitation-point"><span class="point-marker amber"></span>Black box sentiment methodologies</div>
      </div>
    </div>
  </div>

  <div class="limitation-card" v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 500, duration: 400 } }">
    <div class="limitation-number purple">2</div>
    <div class="limitation-body">
      <h3 class="limitation-title">Simulation Imperfections</h3>
      <div class="limitation-points">
        <div class="limitation-point"><span class="point-marker purple"></span>Order types not fully distinguished</div>
        <div class="limitation-point"><span class="point-marker purple"></span>Market microstructure gaps</div>
      </div>
    </div>
  </div>

  <div class="limitation-card" v-motion :initial="{ x: -30, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 700, duration: 400 } }">
    <div class="limitation-number blue">3</div>
    <div class="limitation-body">
      <h3 class="limitation-title">Reward Engineering Complexity</h3>
      <div class="limitation-points">
        <div class="limitation-point"><span class="point-marker blue"></span>Conflicting reward component signals</div>
        <div class="limitation-point"><span class="point-marker blue"></span>No principled weight calibration approach</div>
      </div>
    </div>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}

.limitations-container {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  margin-top: 1rem;
  padding: 0 1.5rem;
}

.limitation-card {
  background: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
  border-radius: 12px;
  padding: 0.8rem 1rem;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  position: relative;
  overflow: hidden;
  border: 1px solid transparent;
}

.limitation-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, transparent 60%, rgba(0, 0, 0, 0.02) 100%);
  pointer-events: none;
}

.limitation-card:nth-child(1) {
  border-color: rgba(245, 158, 11, 0.3);
  background: linear-gradient(135deg, #fffbeb 0%, #ffffff 50%, #fff7ed 100%);
}

.limitation-card:nth-child(2) {
  border-color: rgba(168, 85, 247, 0.3);
  background: linear-gradient(135deg, #faf5ff 0%, #ffffff 50%, #f3e8ff 100%);
}

.limitation-card:nth-child(3) {
  border-color: rgba(59, 130, 246, 0.3);
  background: linear-gradient(135deg, #eff6ff 0%, #ffffff 50%, #dbeafe 100%);
}

.limitation-card:hover {
  transform: translateX(6px) scale(1.01);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.15);
}

.limitation-card:nth-child(1):hover {
  box-shadow: 0 8px 30px rgba(245, 158, 11, 0.25);
  border-color: rgba(245, 158, 11, 0.5);
}

.limitation-card:nth-child(2):hover {
  box-shadow: 0 8px 30px rgba(168, 85, 247, 0.25);
  border-color: rgba(168, 85, 247, 0.5);
}

.limitation-card:nth-child(3):hover {
  box-shadow: 0 8px 30px rgba(59, 130, 246, 0.25);
  border-color: rgba(59, 130, 246, 0.5);
}

.limitation-number {
  min-width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  color: white;
  font-weight: 700;
  font-size: 0.85rem;
  flex-shrink: 0;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.limitation-number.amber {
  background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
  box-shadow: 0 4px 12px rgba(245, 158, 11, 0.4);
}

.limitation-number.purple {
  background: linear-gradient(135deg, #a855f7 0%, #9333ea 100%);
  box-shadow: 0 4px 12px rgba(168, 85, 247, 0.4);
}

.limitation-number.blue {
  background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.4);
}

.limitation-body {
  flex: 1;
}

.limitation-title {
  font-size: 0.8rem;
  font-weight: 700;
  color: #1f2937;
  margin: 0 0 0.4rem 0;
}

.limitation-card:nth-child(1) .limitation-title {
  color: #92400e;
}

.limitation-card:nth-child(2) .limitation-title {
  color: #6b21a8;
}

.limitation-card:nth-child(3) .limitation-title {
  color: #1e40af;
}

.limitation-points {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.limitation-point {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.6rem;
  color: #4b5563;
  line-height: 1.4;
}

.point-marker {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  flex-shrink: 0;
  box-shadow: 0 0 6px currentColor;
}

.point-marker.amber {
  background: #f59e0b;
  box-shadow: 0 0 6px rgba(245, 158, 11, 0.5);
}

.point-marker.purple {
  background: #a855f7;
  box-shadow: 0 0 6px rgba(168, 85, 247, 0.5);
}

.point-marker.blue {
  background: #3b82f6;
  box-shadow: 0 0 6px rgba(59, 130, 246, 0.5);
}
</style>


---
transition: slide-right
level: 1
---

# Future Work
Roadmap for enhancement and expansion

<div class="future-work-layout">
  <div class="fw-cards">
    <div class="future-work-card blue" v-motion :initial="{ x: -20, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 300, duration: 400 } }">
      <div class="fw-badge blue">1</div>
      <div class="fw-content">
        <h3 class="fw-title">Multi-Stock Portfolio</h3>
        <p class="fw-desc">Extend environment to handle multiple stocks with portfolio allocation decisions for realistic trading scenarios</p>
      </div>
    </div>
    <div class="future-work-card green" v-motion :initial="{ x: -20, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 400, duration: 400 } }">
      <div class="fw-badge green">2</div>
      <div class="fw-content">
        <h3 class="fw-title">Cross-Asset Support</h3>
        <p class="fw-desc">Expand beyond equities to FX markets, cryptocurrencies, and build unified interface for diverse assets</p>
      </div>
    </div>
    <div class="future-work-card purple" v-motion :initial="{ x: -20, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 500, duration: 400 } }">
      <div class="fw-badge purple">3</div>
      <div class="fw-content">
        <h3 class="fw-title">LLM-Powered Rewards</h3>
        <p class="fw-desc">Leverage LLMs as intelligent judges for context-aware reward signals that adapt to market narratives</p>
      </div>
    </div>
    <div class="future-work-card amber" v-motion :initial="{ x: -20, opacity: 0 }" :enter="{ x: 0, opacity: 1, transition: { delay: 600, duration: 400 } }">
      <div class="fw-badge amber">4</div>
      <div class="fw-content">
        <h3 class="fw-title">Deployment Templates</h3>
        <p class="fw-desc">Provide deployment boilerplate for various platforms, brokers, and tech stacks to accelerate production</p>
      </div>
    </div>
  </div>

  <div class="fw-images">
    <div class="fw-image-card" v-motion :initial="{ scale: 0.9, opacity: 0 }" :enter="{ scale: 1, opacity: 1, transition: { delay: 500, duration: 500 } }">
      <img src="/assets/rock_alpha.png" alt="Rock Alpha">
      <div class="fw-image-label">Rock Alpha Platform</div>
    </div>
    <div class="fw-image-card" v-motion :initial="{ scale: 0.9, opacity: 0 }" :enter="{ scale: 1, opacity: 1, transition: { delay: 700, duration: 500 } }">
      <img src="/assets/alpha_arena_live_graph.png" alt="Alpha Arena">
      <div class="fw-image-label">Alpha Arena Live</div>
    </div>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}

.future-work-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin-top: 0.8rem;
  padding: 0 1rem;
}

.fw-cards {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.fw-images {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  justify-content: center;
}

.fw-image-card {
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.fw-image-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
}

.fw-image-card img {
  width: 100%;
  height: auto;
  max-height: 120px;
  object-fit: cover;
  display: block;
}

.fw-image-label {
  padding: 0.3rem 0.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  font-size: 0.5rem;
  font-weight: 600;
  text-align: center;
}

.future-work-card {
  background: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
  border-radius: 10px;
  padding: 0.5rem 0.6rem;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  border-left: 4px solid #e5e7eb;
}

.future-work-card:hover {
  transform: translateX(3px);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.12);
}

.future-work-card.blue {
  border-left-color: #3b82f6;
}

.future-work-card.green {
  border-left-color: #10b981;
}

.future-work-card.purple {
  border-left-color: #a855f7;
}

.future-work-card.amber {
  border-left-color: #f59e0b;
}

.fw-badge {
  min-width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  color: white;
  font-weight: 700;
  font-size: 0.75rem;
  flex-shrink: 0;
}

.fw-badge.blue {
  background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
}

.fw-badge.green {
  background: linear-gradient(135deg, #10b981 0%, #059669 100%);
}

.fw-badge.purple {
  background: linear-gradient(135deg, #a855f7 0%, #9333ea 100%);
}

.fw-badge.amber {
  background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
}

.fw-content {
  flex: 1;
}

.fw-title {
  font-size: 0.75rem;
  font-weight: 700;
  color: #1f2937;
  margin: 0 0 0.3rem 0;
}

.fw-desc {
  font-size: 0.55rem;
  line-height: 1.5;
  color: #4b5563;
  margin: 0;
}
</style>

---
transition: slide-right
layout: center
class: text-center
---

# Thank You

<div class="thank-you-container">
  <div v-motion :initial="{ scale: 0.8, opacity: 0 }" :enter="{ scale: 1, opacity: 1, transition: { delay: 400, duration: 600 } }">
    <h2 class="thank-you-subtitle">Questions & Discussion</h2>
  </div>

  <div class="thank-you-links" v-motion :initial="{ y: 30, opacity: 0 }" :enter="{ y: 0, opacity: 1, transition: { delay: 800, duration: 500 } }">
    <a href="https://github.com/whanyu1212/QuantRL-Lab" target="_blank" class="link-item">
      <div class="i-carbon-logo-github text-2xl"></div>
      <span>GitHub Repository</span>
    </a>
    <a href="mailto:whanyu47@gmail.com" class="link-item">
      <div class="i-carbon-email text-2xl"></div>
      <span>Contact</span>
    </a>
  </div>
</div>

<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
  font-size: 4rem;
  font-weight: 800;
  margin-bottom: 1rem;
}

.thank-you-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
  margin-top: 2rem;
}

.thank-you-subtitle {
  font-size: 1.5rem;
  color: #4b5563;
  font-weight: 500;
  margin: 0;
}

.thank-you-links {
  display: flex;
  gap: 3rem;
  margin-top: 2rem;
}

.link-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 1rem 1.5rem;
  border-radius: 12px;
  background: linear-gradient(135deg, #f6f8fb 0%, #ffffff 100%);
  border: 2px solid #e5e7eb;
  transition: all 0.3s ease;
  cursor: pointer;
  width: 180px;
  height: 100px;
  text-decoration: none;
  color: inherit;
}

.link-item:hover {
  transform: translateY(-4px);
  border-color: #3b82f6;
  box-shadow: 0 8px 20px rgba(59, 130, 246, 0.2);
  background: linear-gradient(135deg, #eff6ff 0%, #ffffff 100%);
}

.link-item .i-carbon-logo-github,
.link-item .i-carbon-email {
  color: #3b82f6;
}

.link-item span {
  font-size: 0.9rem;
  font-weight: 600;
  color: #374151;
}
</style>
