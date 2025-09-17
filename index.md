<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Neuron Clock Overlay - Cathedral ↔ WAGYU ↔ Play</title>
<style>
:root {
  --bg: #0a0f1c;
  --panel: #111726;
  --ink: #e6edf3;
  --dim: #9aa7b4;
  --line: #2b3347;
  --accent: #7ff0d9;
  --halo: rgba(127,240,217,.12);
}
body {
  margin: 0;
  padding: 20px;
  background: var(--bg);
  font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
  color: var(--ink);
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
.container {
  position: relative;
  width: 800px;
  height: 600px;
  background: radial-gradient(circle, rgba(17,23,38,0.95) 0%, rgba(10,15,28,0.9) 100%);
  border-radius: 16px;
  border: 1px solid var(--line);
  overflow: hidden;
}
.title {
  position: absolute;
  top: 24px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 16px;
  font-weight: 700;
  color: var(--ink);
  text-align: center;
  z-index: 10;
}
.controls {
  position: absolute;
  top: 24px;
  right: 24px;
  display: flex;
  gap: 8px;
  z-index: 10;
}
.toggle {
  background: var(--panel);
  border: 1px solid var(--line);
  color: var(--dim);
  padding: 6px 12px;
  border-radius: 6px;
  font-size: 12px;
  cursor: pointer;
  transition: all 0.2s ease;
}
.toggle.active {
  color: var(--accent);
  border-color: var(--accent);
  background: var(--halo);
}
.toggle:hover {
  border-color: #3a4a67;
}
/* Clock circle - simple dashed */
.clock-circle {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 400px;
  height: 400px;
  border: 2px dashed var(--line);
  border-radius: 50%;
  opacity: 0.6;
  z-index: 1;
}
.clock-circle.rotating {
  animation: rotate 20s linear infinite;
}
/* Soma - center node */
.soma {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 120px;
  height: 120px;
  background: linear-gradient(135deg, #f1c40f, #e67e22);
  border: 3px solid var(--accent);
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  font-weight: bold;
  color: #2c3e50;
  box-shadow: 0 0 20px var(--halo);
  z-index: 5;
  cursor: pointer;
  transition: all 0.3s ease;
}
.soma:hover {
  transform: translate(-50%, -50%) scale(1.05);
}
.soma .symbol {
  font-size: 24px;
  margin-bottom: 4px;
}
.soma .desc {
  font-size: 10px;
  line-height: 1.1;
}
/* Afferent dendrites (inputs) */
.dendrite {
  position: absolute;
  width: 100px;
  height: 60px;
  background: linear-gradient(135deg, var(--panel), #1a2332);
  border: 2px solid var(--accent);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  font-size: 11px;
  font-weight: 600;
  color: var(--ink);
  cursor: pointer;
  transition: all 0.3s ease;
  z-index: 4;
}
.dendrite:hover {
  transform: scale(1.05);
  box-shadow: 0 0 15px var(--halo);
  background: linear-gradient(135deg, #1a2332, var(--panel));
}
.dendrite .symbol {
  font-size: 16px;
  font-weight: bold;
  margin-bottom: 4px;
  color: var(--accent);
}
.dendrite .desc {
  font-size: 9px;
  color: var(--dim);
  line-height: 1.1;
}
.dendrite .desc b {
  color: var(--accent);
}
/* Positions for dendrites */
.dendrite-12 {
  top: 80px;
  left: 50%;
  transform: translateX(-50%);
}
.dendrite-9 {
  left: 100px;
  top: 50%;
  transform: translateY(-50%);
}
.dendrite-6 {
  bottom: 70px;
  left: 50%;
  transform: translateX(-50%);
}
/* Axon extending eastward */
.axon {
  position: absolute;
  top: 50%;
  left: calc(50% + 60px);
  width: 140px;
  height: 6px;
  background: linear-gradient(90deg, var(--accent), #8ab4ff);
  border-radius: 3px;
  transform: translateY(-50%);
  opacity: 0.8;
  z-index: 3;
}
.axon::before, .axon::after {
  content: '';
  position: absolute;
  width: 4px;
  height: 4px;
  background: var(--accent);
  border-radius: 50%;
  top: 50%;
  transform: translateY(-50%);
}
.axon::before {
  left: 30px;
}
.axon::after {
  right: 30px;
}
/* θ' node - further east */
.theta-prime {
  position: absolute;
  right: 120px;
  top: 50%;
  transform: translateY(-50%);
  width: 90px;
  height: 50px;
  background: linear-gradient(135deg, var(--panel), #1a2332);
  border: 2px solid #546a9a;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  font-size: 11px;
  color: var(--ink);
  cursor: pointer;
  transition: all 0.3s ease;
  z-index: 4;
}
.theta-prime:hover {
  transform: translateY(-50%) scale(1.05);
  box-shadow: 0 0 15px rgba(84,106,154,0.3);
}
.theta-prime .symbol {
  font-size: 16px;
  font-weight: bold;
  color: #8ab4ff;
  margin-bottom: 2px;
}
.theta-prime .desc {
  font-size: 9px;
  color: var(--dim);
  line-height: 1.1;
}
.theta-prime .desc b {
  color: #8ab4ff;
}
/* Connection wires */
.wire {
  position: absolute;
  background: var(--accent);
  opacity: 0.4;
  border-radius: 1px;
  z-index: 2;
}
.wire-12 {
  top: 140px;
  left: calc(50% - 1px);
  width: 2px;
  height: 60px;
}
.wire-9 {
  left: 200px;
  top: calc(50% - 1px);
  width: 60px;
  height: 2px;
}
.wire-6 {
  bottom: 130px;
  left: calc(50% - 1px);
  width: 2px;
  height: 60px;
}
/* Animations */
@keyframes rotate {
  from {
    transform: translate(-50%, -50%) rotate(0deg);
  }
  to {
    transform: translate(-50%, -50%) rotate(360deg);
  }
}
@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.7;
  }
}
.soma.active {
  animation: pulse 2s ease-in-out infinite;
}
/* Info panel */
.info {
  position: absolute;
  bottom: 24px;
  left: 24px;
  right: 24px;
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 8px;
  padding: 16px;
  font-size: 12px;
  color: var(--dim);
  opacity: 0;
  transition: opacity 0.3s ease;
  z-index: 3;
}
.info.show {
  opacity: 1;
}
.info h4 {
  color: var(--accent);
  margin-bottom: 8px;
  font-size: 13px;
}
/* Modal for detailed entrances */
.modal {
  display: none;
  position: fixed;
  z-index: 1000;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  overflow: auto;
  background-color: rgba(0,0,0,0.8);
}
.modal-content {
  background-color: var(--panel);
  margin: 5% auto;
  padding: 40px;
  border: 1px solid var(--line);
  border-radius: 16px;
  width: 80%;
  max-width: 800px;
  max-height: 80%;
  overflow-y: auto;
  color: var(--ink);
  position: relative;
}
.close {
  color: var(--dim);
  float: right;
  font-size: 28px;
  font-weight: bold;
  cursor: pointer;
  transition: color 0.3s ease;
}
.close:hover {
  color: var(--accent);
}
.modal h2 {
  color: var(--accent);
  margin-top: 0;
  font-size: 24px;
}
.modal p {
  line-height: 1.6;
  font-size: 16px;
}
.modal blockquote {
  border-left: 4px solid var(--accent);
  padding-left: 16px;
  margin: 20px 0;
  color: var(--dim);
}
.modal ul {
  margin: 20px 0;
  padding-left: 20px;
}
.modal li {
  margin-bottom: 8px;
}
</style>
</head>
<body>
<div class="container">
<div class="title">Neuron Clock Overlay — Cathedral ↔ WAGYU ↔ Play (NICER Framework)</div>
<div class="controls">
<button class="toggle" id="clockToggle">Clock</button>
<button class="toggle" id="wiresToggle">Wires</button>
<button class="toggle active" id="dynamicToggle">Dynamic</button>
</div>
<!-- Simple clock circle -->
<div class="clock-circle" id="clockCircle"></div>
<!-- Soma (center) -->
<div class="soma" id="soma" data-modal="emergence">
<div class="symbol">ΔS</div>
<div class="desc">E - Emergence/Results<br>Yield (Y)<br>Cantabile</div>
</div>
<!-- Afferent dendrites (12, 9, 6 o'clock) -->
<div class="dendrite dendrite-12" data-info="h(t)" data-modal="collisions">
<div class="symbol">h(t)</div>
<div class="desc">C - Collisions/Observations<br>Game (G)<br><b>Thigmo/Mechanotropic</b></div>
</div>
<div class="dendrite dendrite-9" data-info="sigma" data-modal="intentional">
<div class="symbol">Σ</div>
<div class="desc">I - Intentional/Dependencies<br>App (A)<br><b>Heliotropic</b></div>
</div>
<div class="dendrite dendrite-6" data-info="theta" data-modal="nonintentional">
<div class="symbol">θ</div>
<div class="desc">N - Non-intentional/Parameters<br>Website (W)<br><b>Chemotropic</b></div>
</div>
<!-- Axon extending east -->
<div class="axon" id="axon"></div>
<!-- θ' node (east of axon) -->
<div class="theta-prime" data-info="theta-prime" data-modal="recursion">
<div class="symbol">θ′</div>
<div class="desc">R - Recursion/Conclusions<br>Update (U)<br><b>Mnemonotropic</b></div>
</div>
<!-- Connection wires -->
<div class="wire wire-12" id="wire12"></div>
<div class="wire wire-9" id="wire9"></div>
<div class="wire wire-6" id="wire6"></div>
<!-- Info panel -->
<div class="info" id="infoPanel">
<h4>Neural Architecture (NICER)</h4>
<p>Three afferent dendrites (h(t), Σ, θ) converge on soma (ΔS), signal travels via axon to terminal effector (θ'). Musical terms suggest temporal/rhythmic processing patterns. Note: most internal dependencies, like signaling pathways, aren’t intentional; external dependencies emerge from the necessity of adversarial interactions.</p>
</div>
</div>

<!-- Modals for detailed entrances -->
<div id="nonintentional" class="modal">
<div class="modal-content">
<span class="close">&times;</span>
<h2>6 o'clock: N - Non-intentional/Parameters (θ, Chemotropic Tropism)</h2>
<p>Adversarial baseline: Parameters of conflict, non-intentional receptor grammars attuned to chemo/ligand cues in the shadowed depths of preplant mycellia. Tension-laden, these chemotropic tropisms respond to molecular gradients, sculpting decentralized intelligence through rhizomatic veins before life's surface conquest.</p>
<blockquote><em>From Theta Prime (t-1): Baseline data/characteristics (Table 1 in clinical mapping). Diagonals here align with within-variance—biological signal-transducing pathways maintaining order against entropy.</em></blockquote>
<p>Profound insight: In the variance-covariance matrix, diagonals encode within-agent cooperation (variance; ordered signal vs. entropy), profoundly biological as internal pathways. Off-diagonals (covariance) mark between-agent transactions—sociological synchronies at interfaces, emerging from adversarial necessities.</p>
</div>
</div>

<div id="intentional" class="modal">
<div class="modal-content">
<span class="close">&times;</span>
<h2>9 o'clock: I - Intentional/Dependencies (Σ, Heliotropic Tropism)</h2>
<p>Cooperative within (diagonal: determined variance), transactional between (off-diagonal: free-will covariance). Structure emerges through heliotropic alignments to light/orientation fields, dependencies and covenants in botanical conquests, tapping stellar energy for ecosystem paradigms.</p>
<blockquote><em>Theoretical framework (Background in clinical mapping). Within: cooperation (ordered signal-transduction); Between: transactions (synchronies at interfaces).</em></blockquote>
<p>Clarification: 9 o'clock's intentionality distinguishes diagonal cooperation (biological, within-agent) from off-diagonal transactions (sociological, between-agents). Excludes collisions—focuses on emergent dependencies from adversarial roots, not direct shocks.</p>
</div>
</div>

<div id="collisions" class="modal">
<div class="modal-content">
<span class="close">&times;</span>
<h2>12 o'clock: C - Collisions/Longitudinal Observations (h(t), Thigmo/Mechanotropic Tropism)</h2>
<p>Suspenseful arenas of play/resistance: Thigmo/mechanotropic responses to contact/pressure/collisions, excluding intentional 9 o'clock interactions. Longitudinal observations in animal arrivals to networked worlds, where mobility aids dispersal amid rich, decentralized intelligence.</p>
<blockquote><em>Observational procedures (Methods in clinical mapping). Stresses Σ; observed ΔS written to θ′.</em></blockquote>
<p>Profound: Collisions stress the matrix—diagonals (biological pathways) and off-diagonals (sociological transactions) tested in hazards, birthing emergent patterns without intent, purely from adversarial encounters.</p>
</div>
</div>

<div id="emergence" class="modal">
<div class="modal-content">
<span class="close">&times;</span>
<h2>Center (Soma): E - Emergence/Results (ΔS, Integrator Homeostat)</h2>
<p>Ledger of survival: Metabolic homeostat splicing tropic inputs (chemotropic parameters, heliotropic dependencies, thigmo collisions) into coherent yield. Scars/gaps as results emerge, maintaining equilibrium against entropy.</p>
<blockquote><em>Emergent findings (Results in clinical mapping). Integrator: distills multiplicity into unified signal.</em></blockquote>
<p>Insight: Soma's emergence clarifies matrix—diagonals as biological negentropy (within cooperation), off-diagonals as sociological interfaces (between transactions), converging in homeostatic synthesis for survival.</p>
</div>
</div>

<div id="recursion" class="modal">
<div class="modal-content">
<span class="close">&times;</span>
<h2>3 o'clock: R - Recursion/Conclusions (θ′, Mnemonotropic Tropism)</h2>
<p>Nietzschean update: Mnemonotropic writing of survivor parameters onto neighbors, da capo recursion feeding back across synaptic cleft to θ at 6. Conclusions as efferent covenants, resolving pentad tensions into eternal return.</p>
<blockquote><em>Recursive implications (Conclusions in clinical mapping). Posterior writing: updates for next iteration.</em></blockquote>
<p>Profound closure: Recursion loops matrix insights—diagonals' biological pathways and off-diagonals' sociological transactions evolve through mnemonic imprints, ensuring deepening complexity in adversarial-cooperative cycles.</p>
</div>
</div>

<script>
const clockToggle = document.getElementById('clockToggle');
const wiresToggle = document.getElementById('wiresToggle');
const dynamicToggle = document.getElementById('dynamicToggle');
const clockCircle = document.getElementById('clockCircle');
const soma = document.getElementById('soma');
const wires = document.querySelectorAll('.wire');
const infoPanel = document.getElementById('infoPanel');

// Toggle functions
clockToggle.addEventListener('click', () => {
  clockToggle.classList.toggle('active');
  if (clockToggle.classList.contains('active')) {
    clockCircle.style.opacity = '0.6';
  } else {
    clockCircle.style.opacity = '0';
  }
});

wiresToggle.addEventListener('click', () => {
  wiresToggle.classList.toggle('active');
  const opacity = wiresToggle.classList.contains('active') ? '0.4' : '0';
  wires.forEach(wire => wire.style.opacity = opacity);
});

dynamicToggle.addEventListener('click', () => {
  dynamicToggle.classList.toggle('active');
  if (dynamicToggle.classList.contains('active')) {
    clockCircle.classList.add('rotating');
    soma.classList.add('active');
  } else {
    clockCircle.classList.remove('rotating');
    soma.classList.remove('active');
  }
});

// Show info panel on hover
const interactives = document.querySelectorAll('.dendrite, .soma, .theta-prime');
interactives.forEach(el => {
  el.addEventListener('mouseenter', () => {
    infoPanel.classList.add('show');
  });
  el.addEventListener('mouseleave', () => {
    infoPanel.classList.remove('show');
  });
});

// Modal functionality
const modals = document.querySelectorAll('.modal');
const modalToggles = document.querySelectorAll('[data-modal]');

modalToggles.forEach(toggle => {
  toggle.addEventListener('click', (e) => {
    e.preventDefault();
    e.stopPropagation();
    const modalId = toggle.dataset.modal;
    const modal = document.getElementById(modalId);
    if (modal) {
      modal.style.display = 'block';
    }
  });
});

modals.forEach(modal => {
  const closeBtn = modal.querySelector('.close');
  closeBtn.addEventListener('click', () => {
    modal.style.display = 'none';
  });
  modal.addEventListener('click', (e) => {
    if (e.target === modal) {
      modal.style.display = 'none';
    }
  });
});

// Initialize - wires off by default, dynamic on
wires.forEach(wire => wire.style.opacity = '0');
clockCircle.style.opacity = '0';
</script>
</body>
</html>
