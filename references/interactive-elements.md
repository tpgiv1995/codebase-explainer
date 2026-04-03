# Interactive Elements Reference -- Higginbotham Branded

Implementation patterns for every interactive element type used in walkthroughs. Pick the elements that best serve each section's explanation goal.

**Brand reminders that apply to ALL elements below:**
- No `border-radius` on any container, card, or block element (sharp corners only)
- No `box-shadow` on static elements (flat design, hierarchy through color)
- Use `--font-primary` (Arial) for all text, `--font-mono` (JetBrains Mono) for code only
- Headings: Navy. Body text: Steel Blue. Labels: Medium Gray, UPPERCASE, letter-spacing 1.5px.
- Accent colors: Coral for emphasis/warnings, Medium Blue for informational, Green for success/vocab

## Table of Contents
1. [Code to English Translation Blocks](#code-to-english-translation-blocks)
2. [Group Chat Animation](#group-chat-animation)
3. [Message Flow / Data Flow Animation](#message-flow--data-flow-animation)
4. [Interactive Architecture Diagram](#interactive-architecture-diagram)
5. [Layer Toggle Demo](#layer-toggle-demo)
6. [Practical Callout Boxes](#practical-callout-boxes)
7. [Expandable Detail Panel](#expandable-detail-panel)
8. [Pattern/Feature Cards](#patternfeature-cards)
9. [Flow Diagrams](#flow-diagrams)
10. [Permission/Config Badges](#permissionconfig-badges)
11. [Glossary Tooltips](#glossary-tooltips)
12. [Visual File Tree](#visual-file-tree)
13. [Icon-Label Rows](#icon-label-rows)
14. [Numbered Step Cards](#numbered-step-cards)

---

## Code to English Translation Blocks

The most important teaching element. Shows real code from the project on the left and a plain English translation on the right, line by line.

**HTML:**
```html
<div class="translation-block animate-in">
  <div class="translation-code">
    <span class="translation-label">CODE</span>
    <pre><code>
<span class="code-line"><span class="code-keyword">const</span> response = <span class="code-keyword">await</span> <span class="code-function">fetch</span>(url, {</span>
<span class="code-line">  <span class="code-property">method</span>: <span class="code-string">'POST'</span>,</span>
<span class="code-line">  <span class="code-property">headers</span>: { <span class="code-string">'Authorization'</span>: apiKey }</span>
<span class="code-line">});</span>
    </code></pre>
  </div>
  <div class="translation-english">
    <span class="translation-label">PLAIN ENGLISH</span>
    <div class="translation-lines">
      <p class="tl">Send a request to the URL and wait for a response...</p>
      <p class="tl">We're sending data (POST), not just asking for it (GET)...</p>
      <p class="tl">Include our API key so the server knows who we are...</p>
      <p class="tl">End of the request setup.</p>
    </div>
  </div>
</div>
```

**CSS:**
```css
.translation-block {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0;
  overflow: hidden;
  border: 1px solid var(--color-border);
  margin: var(--space-8) 0;
}
.translation-code {
  background: var(--color-bg-code);
  color: #CDD6F4;
  padding: var(--space-6);
  font-family: var(--font-mono);
  font-size: var(--text-sm);
  line-height: 1.7;
  position: relative;
  overflow-x: hidden;
}
.translation-code pre,
.translation-code code {
  white-space: pre-wrap;
  word-break: break-word;
  overflow-x: hidden;
}
.translation-english {
  background: var(--color-surface-alt);
  padding: var(--space-6);
  font-size: var(--text-sm);
  line-height: 1.7;
  border-left: 3px solid var(--color-medium-blue);
}
.translation-label {
  position: absolute;
  top: var(--space-2);
  right: var(--space-3);
  font-size: var(--text-xs);
  font-family: var(--font-primary);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: var(--tracking-label);
  opacity: 0.5;
}
.translation-english .translation-label {
  color: var(--color-text-secondary);
}
/* Responsive: stack vertically on mobile */
@media (max-width: 768px) {
  .translation-block { grid-template-columns: 1fr; }
  .translation-english { border-left: none; border-top: 3px solid var(--color-medium-blue); }
}
```

**Rules:**
- Each English line should correspond to 1-2 code lines
- Use conversational language, not technical jargon
- Highlight the "why" not just the "what" -- e.g., "Include our API key so the server knows who we are" not "Set the Authorization header"

---

## Group Chat Animation

iMessage-style chat showing components "talking" to each other. Messages appear one by one with typing indicators. One of the most engaging ways to explain how parts of a system interact.

**HTML:**
```html
<div class="chat-window">
  <div class="chat-messages" id="chat-messages">
    <div class="chat-message" data-msg="0" data-sender="actor-a" style="display:none">
      <div class="chat-avatar" style="background: var(--color-actor-1)">A</div>
      <div class="chat-bubble">
        <span class="chat-sender" style="color: var(--color-actor-1)">Actor A</span>
        <p>Hey Background, I need the data for this item.</p>
      </div>
    </div>
    <!-- more messages... -->
  </div>

  <div class="chat-typing" id="chat-typing" style="display:none">
    <div class="chat-avatar" id="typing-avatar">?</div>
    <div class="chat-typing-dots">
      <span class="typing-dot"></span>
      <span class="typing-dot"></span>
      <span class="typing-dot"></span>
    </div>
  </div>

  <div class="chat-controls">
    <button onclick="playChatNext()">Next Message</button>
    <button onclick="playChatAll()">Play All</button>
    <button onclick="resetChat()">Replay</button>
    <span class="chat-progress">0 / N messages</span>
  </div>
</div>
```

**CSS:**
```css
.chat-window {
  background: var(--color-off-white);
  border: 1px solid var(--color-border);
  padding: var(--space-6);
  margin: var(--space-8) 0;
}
.chat-bubble {
  background: var(--color-white);
  border: 1px solid var(--color-border);
  padding: var(--space-3) var(--space-4);
  max-width: 80%;
}
.chat-avatar {
  width: 36px; height: 36px; border-radius: 50% !important;
  display: flex; align-items: center; justify-content: center;
  color: white; font-weight: 700; font-size: 0.875rem;
  flex-shrink: 0;
}
.chat-sender {
  font-weight: 700;
  font-size: var(--text-xs);
  text-transform: uppercase;
  letter-spacing: var(--tracking-label);
}
.chat-controls button {
  background: var(--color-navy);
  color: white;
  border: none;
  padding: var(--space-2) var(--space-4);
  font-family: var(--font-primary);
  font-weight: 700;
  font-size: var(--text-xs);
  text-transform: uppercase;
  letter-spacing: var(--tracking-label);
  cursor: pointer;
}
.chat-controls button:hover {
  background: var(--color-steel-blue);
}
```

**JS:**
```javascript
let chatIndex = 0;
const chatMessages = document.querySelectorAll('#chat-messages .chat-message');

const actors = {
  'actor-a': { initials: 'A', color: 'var(--color-actor-1)' },
  'actor-b': { initials: 'B', color: 'var(--color-actor-2)' },
  'actor-c': { initials: 'C', color: 'var(--color-actor-3)' },
};

window.playChatNext = function() {
  if (chatIndex >= chatMessages.length) return;
  const msg = chatMessages[chatIndex];
  const sender = msg.dataset.sender;

  const typing = document.getElementById('chat-typing');
  const avatar = document.getElementById('typing-avatar');
  avatar.textContent = actors[sender].initials;
  avatar.style.background = actors[sender].color;
  typing.style.display = 'flex';

  setTimeout(() => {
    typing.style.display = 'none';
    msg.style.display = 'flex';
    msg.style.animation = 'fadeSlideUp 0.3s var(--ease-out)';
    chatIndex++;
    updateChatProgress();
  }, 800);
};

window.playChatAll = function() {
  const interval = setInterval(() => {
    if (chatIndex >= chatMessages.length) { clearInterval(interval); return; }
    playChatNext();
  }, 1200);
};
```

**CSS for typing dots:**
```css
.typing-dot {
  width: 8px; height: 8px; border-radius: 50% !important;
  background: var(--color-text-muted);
  animation: typingBounce 1.4s infinite;
}
.typing-dot:nth-child(2) { animation-delay: 0.2s; }
.typing-dot:nth-child(3) { animation-delay: 0.4s; }
@keyframes typingBounce {
  0%, 60%, 100% { transform: translateY(0); }
  30% { transform: translateY(-6px); }
}
```

---

## Message Flow / Data Flow Animation

Step-by-step visualization of data moving between components. User clicks "Next Step" to advance.

**HTML:**
```html
<div class="flow-animation">
  <div class="flow-actors">
    <div class="flow-actor" id="flow-actor-1">
      <div class="flow-actor-icon">A</div>
      <span>Actor 1</span>
    </div>
    <div class="flow-actor" id="flow-actor-2">
      <div class="flow-actor-icon">B</div>
      <span>Actor 2</span>
    </div>
    <div class="flow-actor" id="flow-actor-3">
      <div class="flow-actor-icon">C</div>
      <span>Actor 3</span>
    </div>
  </div>

  <div class="flow-packet" id="flow-packet"></div>

  <div class="flow-step-label" id="flow-label">Click "Next Step" to begin</div>

  <div class="flow-controls">
    <button onclick="flowNext()">Next Step</button>
    <button onclick="flowReset()">Restart</button>
    <span class="flow-progress">Step 0 / N</span>
  </div>
</div>
```

**CSS:**
```css
.flow-animation {
  background: var(--color-off-white);
  border: 1px solid var(--color-border);
  padding: var(--space-8);
  margin: var(--space-8) 0;
}
.flow-actors {
  display: flex;
  justify-content: space-around;
  gap: var(--space-6);
}
.flow-actor {
  text-align: center;
  padding: var(--space-4);
  border: 2px solid var(--color-border);
  background: var(--color-white);
  transition: all var(--duration-normal) var(--ease-out);
}
.flow-actor.active {
  border-color: var(--color-coral);
  background: var(--color-accent-light);
}
.flow-actor-icon {
  width: 48px; height: 48px; border-radius: 50% !important;
  display: flex; align-items: center; justify-content: center;
  background: var(--color-navy);
  color: white;
  font-weight: 700;
  margin: 0 auto var(--space-2);
}
.flow-step-label {
  text-align: center;
  font-family: var(--font-primary);
  color: var(--color-steel-blue);
  margin: var(--space-6) 0;
  font-size: var(--text-base);
}
.flow-controls button {
  background: var(--color-navy);
  color: white;
  border: none;
  padding: var(--space-2) var(--space-4);
  font-family: var(--font-primary);
  font-weight: 700;
  font-size: var(--text-xs);
  text-transform: uppercase;
  letter-spacing: var(--tracking-label);
  cursor: pointer;
}
.flow-controls button:hover {
  background: var(--color-steel-blue);
}
```

**JS pattern:**
```javascript
const flowSteps = [
  { from: 'actor-1', to: 'actor-2', label: 'User clicks button -- Actor 1 detects click event', highlight: 'actor-1' },
  { from: 'actor-1', to: 'actor-2', label: 'Actor 1 sends message to Actor 2', highlight: 'actor-2', packet: true },
  { from: 'actor-2', to: 'external', label: 'Actor 2 calls external API', highlight: 'actor-2', cloud: true },
];

let flowStep = 0;
window.flowNext = function() {
  if (flowStep >= flowSteps.length) return;
  const step = flowSteps[flowStep];

  document.querySelectorAll('.flow-actor').forEach(a => a.classList.remove('active'));
  document.getElementById(`flow-${step.highlight}`).classList.add('active');

  if (step.packet) {
    animatePacket(step.from, step.to);
  }

  document.getElementById('flow-label').textContent = step.label;
  flowStep++;
};
```

---

## Interactive Architecture Diagram

Full-system diagram where hovering/clicking a component shows a description.

**HTML:**
```html
<div class="arch-diagram">
  <div class="arch-zone">
    <h4 class="arch-zone-label">BROWSER</h4>
    <div class="arch-component" data-desc="Injects UI into the web page, reads DOM, captures user actions"
         onclick="showArchDesc(this)">
      <div class="arch-icon">📄</div>
      <span>Component A</span>
    </div>
  </div>
  <div class="arch-zone">
    <h4 class="arch-zone-label">EXTERNAL SERVICES</h4>
    <!-- API cards -->
  </div>
  <div class="arch-description" id="arch-desc">Click any component to learn what it does</div>
</div>
```

**CSS:**
```css
.arch-diagram {
  background: var(--color-off-white);
  border: 1px solid var(--color-border);
  padding: var(--space-8);
  margin: var(--space-8) 0;
}
.arch-zone {
  border: 1px dashed var(--color-border);
  padding: var(--space-4);
  margin-bottom: var(--space-4);
}
.arch-zone-label {
  font-family: var(--font-primary);
  font-size: var(--text-xs);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: var(--tracking-label);
  color: var(--color-medium-gray);
  margin-bottom: var(--space-3);
}
.arch-component {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-3) var(--space-4);
  background: var(--color-white);
  border: 2px solid var(--color-border);
  cursor: pointer;
  transition: border-color var(--duration-fast);
  margin: var(--space-2);
}
.arch-component:hover,
.arch-component.active {
  border-color: var(--color-coral);
}
.arch-description {
  background: var(--color-white);
  border: 1px solid var(--color-border);
  border-left: 4px solid var(--color-medium-blue);
  padding: var(--space-4);
  margin-top: var(--space-4);
  color: var(--color-steel-blue);
  font-size: var(--text-sm);
}
```

---

## Layer Toggle Demo

Shows how different layers (e.g., HTML/CSS/JS, or data/logic/UI) build on each other. Tabs switch between views.

**HTML:**
```html
<div class="layer-demo">
  <div class="layer-tabs">
    <button class="layer-tab active" onclick="showLayer('html')">HTML</button>
    <button class="layer-tab" onclick="showLayer('css')">+ CSS</button>
    <button class="layer-tab" onclick="showLayer('js')">+ JS</button>
  </div>
  <div class="layer-viewport">
    <div class="layer" id="layer-html" style="display:block">
      <!-- Raw unstyled version -->
    </div>
    <div class="layer" id="layer-css" style="display:none">
      <!-- Styled version -->
    </div>
    <div class="layer" id="layer-js" style="display:none">
      <!-- Interactive version -->
    </div>
  </div>
  <p class="layer-description" id="layer-desc">This is the raw HTML...</p>
</div>
```

**CSS:**
```css
.layer-demo {
  border: 1px solid var(--color-border);
  margin: var(--space-8) 0;
}
.layer-tabs {
  display: flex;
  background: var(--color-navy);
}
.layer-tab {
  flex: 1;
  padding: var(--space-3) var(--space-4);
  background: transparent;
  color: white;
  border: none;
  font-family: var(--font-primary);
  font-weight: 700;
  font-size: var(--text-xs);
  text-transform: uppercase;
  letter-spacing: var(--tracking-label);
  cursor: pointer;
  opacity: 0.6;
  border-bottom: 3px solid transparent;
}
.layer-tab.active {
  opacity: 1;
  border-bottom-color: var(--color-coral);
}
.layer-viewport {
  padding: var(--space-6);
  background: var(--color-white);
  min-height: 200px;
}
.layer-description {
  padding: var(--space-3) var(--space-6);
  background: var(--color-off-white);
  color: var(--color-steel-blue);
  font-size: var(--text-sm);
  border-top: 1px solid var(--color-border);
}
```

---

## Practical Callout Boxes

These replace quizzes as the primary way to reinforce understanding. Each callout type serves a specific purpose and uses a distinct brand color accent. Max 2-3 per section.

**HTML:**
```html
<!-- Why This Matters -->
<div class="callout callout-why">
  <div class="callout-icon">💡</div>
  <div class="callout-content">
    <span class="callout-label">WHY THIS MATTERS</span>
    <p>Understanding this data flow means you can pinpoint where a failure occurs instead of guessing. If the output is wrong, you now know to check the transformation step first.</p>
  </div>
</div>

<!-- Good to Know -->
<div class="callout callout-info">
  <div class="callout-icon">📌</div>
  <div class="callout-content">
    <span class="callout-label">GOOD TO KNOW</span>
    <p>The developer chose this approach because Smartsheet's API doesn't support rule creation. This workaround uses browser automation instead.</p>
  </div>
</div>

<!-- Watch Out -->
<div class="callout callout-warning">
  <div class="callout-icon">⚠️</div>
  <div class="callout-content">
    <span class="callout-label">WATCH OUT</span>
    <p>If you change the format selector in Admin!E6 without updating the Audit sheet, the output will silently produce incorrect results. Always update both.</p>
  </div>
</div>

<!-- How You'd Describe This -->
<div class="callout callout-vocab">
  <div class="callout-icon">🗣️</div>
  <div class="callout-content">
    <span class="callout-label">HOW YOU'D DESCRIBE THIS</span>
    <p>If you needed to explain this to a developer, you'd say: "The census mapper uses a wide-to-long pivot with synthetic SSN generation for dependents. The format selector in the Admin sheet drives the transformation direction."</p>
  </div>
</div>
```

**CSS:**
```css
.callout {
  display: flex;
  gap: var(--space-4);
  padding: var(--space-4) var(--space-5);
  background: var(--color-off-white);
  border-left: 4px solid var(--color-border);
  margin: var(--space-6) 0;
}
.callout-icon {
  font-size: 1.25rem;
  flex-shrink: 0;
  line-height: 1;
  margin-top: 2px;
}
.callout-label {
  display: block;
  font-family: var(--font-primary);
  font-size: var(--text-xs);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: var(--tracking-label);
  margin-bottom: var(--space-2);
}
.callout-content p {
  font-size: var(--text-sm);
  color: var(--color-steel-blue);
  line-height: var(--leading-normal);
  margin: 0;
}

/* Variants by type */
.callout-why {
  border-left-color: var(--color-medium-blue);
}
.callout-why .callout-label {
  color: var(--color-medium-blue);
}

.callout-info {
  border-left-color: var(--color-steel-blue);
}
.callout-info .callout-label {
  color: var(--color-steel-blue);
}

.callout-warning {
  border-left-color: var(--color-coral);
  background: #FEF0EE;
}
.callout-warning .callout-label {
  color: var(--color-coral);
}

.callout-vocab {
  border-left-color: var(--color-green);
}
.callout-vocab .callout-label {
  color: var(--color-green);
}
```

**Usage guidance:**
- "Why this matters" -- connects a technical detail to a practical outcome the reader cares about
- "Good to know" -- useful context that isn't essential but helps understanding
- "Watch out" -- known gotchas, fragile areas, common mistakes, things that break silently
- "How you'd describe this" -- gives the reader exact vocabulary to use when talking about this tool with developers or AI coding agents. This is one of the most valuable callout types.

---

## Expandable Detail Panel

For content that's useful but not essential on first read. The reader can click to expand and see more detail without cluttering the main flow. This replaces scenarios or quizzes as a way to go deeper without interrupting.

**HTML:**
```html
<div class="detail-panel">
  <button class="detail-toggle" onclick="toggleDetail(this)">
    <span class="detail-toggle-icon">▶</span>
    <span class="detail-toggle-text">Show me the full validation logic</span>
  </button>
  <div class="detail-content" style="display: none;">
    <p>When a row is processed, the tool checks three things in order:</p>
    <!-- Detailed content: code translations, step cards, etc. -->
  </div>
</div>
```

**CSS:**
```css
.detail-panel {
  border: 1px solid var(--color-border);
  margin: var(--space-4) 0;
}
.detail-toggle {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  width: 100%;
  padding: var(--space-3) var(--space-4);
  background: var(--color-off-white);
  border: none;
  cursor: pointer;
  font-family: var(--font-primary);
  font-size: var(--text-sm);
  font-weight: 700;
  color: var(--color-navy);
  text-align: left;
}
.detail-toggle:hover {
  background: var(--color-border);
}
.detail-toggle-icon {
  font-size: var(--text-xs);
  transition: transform var(--duration-fast);
}
.detail-toggle.open .detail-toggle-icon {
  transform: rotate(90deg);
}
.detail-content {
  padding: var(--space-4) var(--space-5);
  border-top: 1px solid var(--color-border);
}
```

**JS:**
```javascript
window.toggleDetail = function(btn) {
  const content = btn.nextElementSibling;
  const isOpen = btn.classList.toggle('open');
  content.style.display = isOpen ? 'block' : 'none';
};
```

---

## Pattern/Feature Cards

Grid of cards highlighting engineering patterns, tech stack components, or key concepts.

```html
<div class="pattern-cards">
  <div class="pattern-card" style="border-top: 3px solid var(--color-actor-1)">
    <div class="pattern-icon" style="background: var(--color-actor-1)">🔄</div>
    <h4 class="pattern-title">Caching</h4>
    <p class="pattern-desc">Store results to avoid redundant work -- like keeping leftovers instead of cooking a new meal every time.</p>
  </div>
  <!-- more cards -->
</div>
```

```css
.pattern-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: var(--space-4);
}
.pattern-card {
  background: var(--color-white);
  border: 1px solid var(--color-border);
  padding: var(--space-6);
  transition: border-color var(--duration-fast);
}
.pattern-card:hover {
  border-color: var(--color-medium-blue);
}
.pattern-icon {
  width: 40px; height: 40px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.1rem;
  margin-bottom: var(--space-3);
}
.pattern-title {
  font-family: var(--font-primary);
  font-weight: 700;
  color: var(--color-navy);
  font-size: var(--text-base);
  margin-bottom: var(--space-2);
}
.pattern-desc {
  color: var(--color-steel-blue);
  font-size: var(--text-sm);
  line-height: var(--leading-normal);
}
```

---

## Flow Diagrams

**Horizontal flow (desktop):**
```html
<div class="flow-steps">
  <div class="flow-step">
    <div class="flow-step-num">1</div>
    <p>User clicks button</p>
  </div>
  <div class="flow-arrow">→</div>
  <div class="flow-step">
    <div class="flow-step-num">2</div>
    <p>Component A detects click</p>
  </div>
  <div class="flow-arrow">→</div>
  <!-- more steps -->
</div>
```

```css
.flow-steps {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  flex-wrap: wrap;
}
.flow-step {
  background: var(--color-white);
  border: 1px solid var(--color-border);
  padding: var(--space-3) var(--space-4);
  text-align: center;
  flex: 1;
  min-width: 120px;
}
.flow-step-num {
  width: 28px; height: 28px; border-radius: 50% !important;
  background: var(--color-navy);
  color: white;
  font-weight: 700;
  display: flex; align-items: center; justify-content: center;
  margin: 0 auto var(--space-2);
  font-size: var(--text-sm);
}
.flow-arrow {
  color: var(--color-medium-gray);
  font-size: 1.25rem;
  flex-shrink: 0;
}
@media (max-width: 480px) {
  .flow-steps { flex-direction: column; }
  .flow-arrow { transform: rotate(90deg); }
}
```

---

## Permission/Config Badges

For annotating config files, permissions, or settings:

```html
<div class="badge-list">
  <div class="badge-item">
    <code class="badge-code">storage</code>
    <span class="badge-desc">Save data between sessions (like browser bookmarks)</span>
  </div>
  <div class="badge-item">
    <code class="badge-code">activeTab</code>
    <span class="badge-desc">Access the currently open tab (only when the user clicks)</span>
  </div>
</div>
```

```css
.badge-list {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}
.badge-item {
  display: flex;
  align-items: center;
  gap: var(--space-4);
  padding: var(--space-3) var(--space-4);
  border: 1px solid var(--color-border);
  transition: border-color var(--duration-fast);
}
.badge-item:hover { border-color: var(--color-medium-blue); }
.badge-code {
  font-family: var(--font-mono);
  font-size: var(--text-sm);
  background: var(--color-bg-code);
  color: #CBA6F7;
  padding: var(--space-1) var(--space-3);
  white-space: nowrap;
}
.badge-desc {
  color: var(--color-steel-blue);
  font-size: var(--text-sm);
}
```

---

## Glossary Tooltips

The most important accessibility feature for non-technical readers. Any technical term in the walkthrough should be wrapped in a tooltip that shows a plain-English definition on hover (desktop) or tap (mobile). The reader never has to leave the page or Google anything.

**HTML -- mark up terms inline:**
```html
<p>The extension uses a
  <span class="term" data-definition="A service worker is a background script that runs independently of the web page -- like a behind-the-scenes assistant that's always on, even when you're not looking at the page.">service worker</span>
  to handle API calls.
</p>
```

**CSS:**
```css
.term {
  border-bottom: 1.5px dashed var(--color-medium-blue);
  cursor: pointer;
  position: relative;
}
.term:hover, .term.active {
  border-bottom-color: var(--color-coral);
  color: var(--color-coral);
}

.term-tooltip {
  position: fixed;
  background: var(--color-bg-code);
  color: #CDD6F4;
  padding: var(--space-3) var(--space-4);
  font-size: var(--text-sm);
  font-family: var(--font-primary);
  line-height: var(--leading-normal);
  width: max(200px, min(320px, 80vw));
  pointer-events: none;
  opacity: 0;
  transition: opacity var(--duration-fast);
  z-index: 10000;
}
.term-tooltip::after {
  content: '';
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  border: 6px solid transparent;
  border-top-color: var(--color-bg-code);
}
.term-tooltip.visible {
  opacity: 1;
}
.term-tooltip.flip::after {
  top: auto;
  bottom: 100%;
  border-top-color: transparent;
  border-bottom-color: var(--color-bg-code);
}
```

**JS -- position: fixed tooltips appended to body (never clipped by overflow):**
```javascript
let activeTooltip = null;

function positionTooltip(term, tip) {
  const rect = term.getBoundingClientRect();
  const tipWidth = 300;
  let left = rect.left + rect.width / 2 - tipWidth / 2;
  left = Math.max(8, Math.min(left, window.innerWidth - tipWidth - 8));

  let top = rect.top - 8;
  tip.style.left = left + 'px';

  document.body.appendChild(tip);
  const tipHeight = tip.offsetHeight;
  if (rect.top - tipHeight - 8 < 0) {
    tip.style.top = (rect.bottom + 8) + 'px';
    tip.classList.add('flip');
  } else {
    tip.style.top = (rect.top - tipHeight - 8) + 'px';
    tip.classList.remove('flip');
  }
}

document.querySelectorAll('.term').forEach(term => {
  const tip = document.createElement('span');
  tip.className = 'term-tooltip';
  tip.textContent = term.dataset.definition;

  term.addEventListener('mouseenter', () => {
    if (activeTooltip && activeTooltip !== tip) {
      activeTooltip.classList.remove('visible');
      activeTooltip.remove();
    }
    positionTooltip(term, tip);
    requestAnimationFrame(() => tip.classList.add('visible'));
    activeTooltip = tip;
  });

  term.addEventListener('mouseleave', () => {
    tip.classList.remove('visible');
    setTimeout(() => { if (!tip.classList.contains('visible')) tip.remove(); }, 150);
    activeTooltip = null;
  });

  term.addEventListener('click', (e) => {
    e.stopPropagation();
    if (activeTooltip && activeTooltip !== tip) {
      activeTooltip.classList.remove('visible');
      activeTooltip.remove();
    }
    if (tip.classList.contains('visible')) {
      tip.classList.remove('visible');
      tip.remove();
      activeTooltip = null;
    } else {
      positionTooltip(term, tip);
      requestAnimationFrame(() => tip.classList.add('visible'));
      activeTooltip = tip;
    }
  });
});

document.addEventListener('click', () => {
  if (activeTooltip) {
    activeTooltip.classList.remove('visible');
    activeTooltip.remove();
    activeTooltip = null;
  }
});
```

**Rules:**
- Mark up EVERY technical term on first use in each section
- Keep definitions to 1-2 sentences max, in everyday language
- Use a metaphor in the definition when it helps
- Don't mark the same term twice within the same screen -- only on first appearance per section
- The dashed underline should be subtle enough not to distract but visible enough that curious readers discover it

---

## Visual File Tree

Use instead of paragraphs listing "this folder does X, that folder does Y."

```html
<div class="file-tree">
  <div class="ft-folder open">
    <span class="ft-name">app/</span>
    <span class="ft-desc">Pages and API routes</span>
    <div class="ft-children">
      <div class="ft-folder">
        <span class="ft-name">api/</span>
        <span class="ft-desc">Backend endpoints the frontend calls</span>
      </div>
      <div class="ft-file">
        <span class="ft-name">layout.tsx</span>
        <span class="ft-desc">The shell that wraps every page</span>
      </div>
    </div>
  </div>
  <div class="ft-folder">
    <span class="ft-name">components/</span>
    <span class="ft-desc">Reusable UI building blocks</span>
  </div>
</div>
```

```css
.file-tree {
  font-family: var(--font-mono);
  font-size: var(--text-sm);
  background: var(--color-off-white);
  border: 1px solid var(--color-border);
  padding: var(--space-4);
}
.ft-folder, .ft-file {
  padding: var(--space-2) var(--space-3);
  border-left: 2px solid var(--color-border);
  margin-left: var(--space-4);
}
.ft-folder > .ft-name { color: var(--color-navy); font-weight: 600; }
.ft-folder > .ft-name::before { content: '📁 '; }
.ft-file > .ft-name::before { content: '📄 '; }
.ft-desc {
  color: var(--color-medium-gray);
  font-family: var(--font-primary);
  margin-left: var(--space-2);
  font-size: var(--text-xs);
}
.ft-children { margin-left: var(--space-4); }
```

---

## Icon-Label Rows

For listing components, features, or concepts visually. Replaces bullet-point paragraphs.

```html
<div class="icon-rows">
  <div class="icon-row">
    <div class="icon-circle" style="background: var(--color-actor-1)">🖥️</div>
    <div>
      <strong>Frontend (Next.js)</strong>
      <p>What the user sees and interacts with</p>
    </div>
  </div>
  <div class="icon-row">
    <div class="icon-circle" style="background: var(--color-actor-2)">⚡</div>
    <div>
      <strong>API Routes</strong>
      <p>Backend logic that runs on the server</p>
    </div>
  </div>
</div>
```

```css
.icon-rows { display: flex; flex-direction: column; gap: var(--space-4); }
.icon-row {
  display: flex; align-items: center; gap: var(--space-4);
  padding: var(--space-4);
  background: var(--color-white);
  border: 1px solid var(--color-border);
}
.icon-row strong {
  color: var(--color-navy);
  font-family: var(--font-primary);
}
.icon-row p { margin: 0; color: var(--color-steel-blue); font-size: var(--text-sm); }
.icon-circle {
  width: 48px; height: 48px; border-radius: 50% !important;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.25rem; flex-shrink: 0;
  color: white;
}
```

---

## Numbered Step Cards

For sequences that would otherwise be a numbered paragraph list.

```html
<div class="step-cards">
  <div class="step-card">
    <div class="step-num">1</div>
    <div class="step-body">
      <strong>User pastes a YouTube URL</strong>
      <p>The frontend captures the URL and extracts the video ID</p>
    </div>
  </div>
  <div class="step-card">
    <div class="step-num">2</div>
    <div class="step-body">
      <strong>API fetches the transcript</strong>
      <p>A server-side route calls an external service to get the video's text</p>
    </div>
  </div>
</div>
```

```css
.step-cards { display: flex; flex-direction: column; gap: var(--space-3); }
.step-card {
  display: flex; align-items: flex-start; gap: var(--space-4);
  padding: var(--space-4) var(--space-5);
  background: var(--color-white);
  border: 1px solid var(--color-border);
  border-left: 3px solid var(--color-navy);
}
.step-num {
  width: 32px; height: 32px; border-radius: 50% !important;
  background: var(--color-navy);
  color: white; font-weight: 700;
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-primary);
  flex-shrink: 0;
}
.step-body strong {
  color: var(--color-navy);
  font-family: var(--font-primary);
}
.step-body p { margin: var(--space-1) 0 0; color: var(--color-steel-blue); font-size: var(--text-sm); }
```
