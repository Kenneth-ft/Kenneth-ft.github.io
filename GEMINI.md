# Workspace Guidelines: Kenneth Tubungbanua Portfolio

## Project & Hosting Architecture
This repository (`Kenneth-ft.github.io`) is a **purely static website** hosted on **GitHub Pages**.

### Mandatory Technical Constraints
1. **Zero Server-Side Runtime / Zero Databases**:
   - Only client-side technologies are permitted: semantic HTML5, modern vanilla CSS3, and vanilla ES6 JavaScript.
   - Do NOT introduce server-side runtimes (Node.js/Express, PHP, Python Flask/Django, Ruby on Rails) or SQL/NoSQL databases.
   - Any dynamic functionality (e.g., project filters, git graph branch switching, contact forms) must run 100% in the user's browser.

2. **GitHub Pages Quotas & Build Performance**:
   - **Repository Size (< 1 GB)**: Keep repository assets lightweight. Optimize and compress all images (JPG/PNG/WebP under 500 KB). Do NOT commit raw video files (`.mp4`, `.mov`) or large CAD assembly files (`.step`, `.sldasm`); link to external hosts or GrabCAD/GitHub Releases instead.
   - **Build Quota & Timeouts (10 builds/hr, 10 min timeout)**: The site relies on the `.nojekyll` flat-file pipeline for near-instant (1-3 second) deploys. Do not add complex, fragile build systems that could fail or time out.

3. **Security & Public Repo Hygiene**:
   - This repository is publicly visible on GitHub.
   - Never commit sensitive personal data (private phone numbers, physical home addresses, unlisted emails), private API keys, or access tokens.
   - Contact forms must operate either through client-side feedback, `mailto:`, or serverless static form endpoints (e.g. Formspree) without exposing credentials.

4. **Design Aesthetic & Branding**:
   - Dark theme (`#0e1117`) with crimson red accents (`#e82f2f`), glassmorphism headers, and high-contrast typography.
   - Center Kenneth's identity: BASc Mechatronic Systems Engineering at SFU, bare-metal C/C++ firmware, PCB design, and hands-on mechanical diagnostics.

Primary Hex Code: #e82f2f (rgb(232, 47, 47))
Hover Accent: #ff4747 (rgb(255, 71, 71))
Light Accent / Mono Hashes: #ff6b6b (rgb(255, 107, 107))
Subtle Glow & Translucent Badges: rgba(232, 47, 47, 0.12) to 0.18

# Portfolio Repository Rules
## 1. Repository Architecture & Stack
- **Hosting:** Static GitHub Pages site (`Kenneth-ft.github.io`).
- **Stack:** Vanilla HTML5, CSS3 (`css/style.css`), and vanilla JavaScript only. Do NOT introduce React, Tailwind, Bootstrap, npm packages, build steps, or external CDN libraries.
- **Directory Layout:**
  - Root pages: `index.html`, `projects.html`, `experience.html`, `education.html`
  - Project deep-dives: `projects/*.html` (must use `../css/style.css` and `../images/...` relative paths)
  - Scratchpad: `notes.md` (gitignored source of truth for project facts)

## 2. Engineering Voice & Anti-Slop Rules
- **Tone:** Direct, concrete hardware/firmware/mechatronics engineering prose. Write like a datasheet or test-bench post-mortem—lead with physical constraints, protocols, failure modes, and measurable outcomes.
- **Strict Banned Vocabulary:** NEVER use corporate or AI-generated filler words, including:
  `passionate`, `cutting-edge`, `innovative`, `seamless`, `seamlessly`, `robust`, `leveraged`, `leveraging`, `spearheaded`, `synergy`, `dynamic`, `state-of-the-art`, `delve`, `tapestry`, `testament`, `embark`, `unlock`, `elevate`, `game-changer`, `foster`, `holistic`, `meticulous`, `realm`, `beacon`.
- **Sentence Discipline:** Keep paragraphs to 2–3 sentences max. Use active verbs (`configured`, `routed`, `isolated`, `reworked`, `measured`, `eliminated`). Avoid vague claims ("improved performance") when a concrete mechanism exists ("eliminated bus collisions via exclusive TCA9548A channel locking").

## 3. Fact-Grounding & Canonical Project Matrix
- **Source of Truth:** Only write technical claims, part numbers, protocols, and metrics explicitly present in `@notes.md` or the user's prompt. Never invent benchmarks, percentages, or unverified specs.
- **Cross-Project Consistency (Do Not Mix Tools/Specs):**
  - **EWB SFU Bionics (`projects/bionic-hand.html`):** 14-DOF underactuated prosthetic hand; **Altium Designer** PCBs (Phalanx Encoder, I2C Mux, PDB); Arduino Nano ESP32 (3.3V unified rail replacing LM2596); 14x AS5600 encoders + 2x TCA9548A muxes + PCA9685 + MG995/MG996R servos; 0402-to-0805 passive rework; modular C/C++ HAL (`SIMULATION_MODE`, EMA filter, AccelStepper).
  - **Water-TCM Telemetry (`projects/water-tcm.html`):** Promag Enviro Systems co-op; **KiCAD** expansion PCB for NXP i.MX8MM SOM; **Fusion 360** IP-rated weather-sealed enclosure; Embedded Linux Device Tree Source (`.dts`); oscilloscope/logic analyzer bring-up.
  - **STM32 Line Follower (`projects/stm32-line-follower.html`):** Register-level ARM Cortex-M firmware in C; onboard ADC + DMA + hardware timer ISRs; digital PID loop; dual H-bridge DC motor driver.
  - **6DOF Articulated Robot Arm (`projects/6dof-robot-arm.html`):** Scratch-built 6DOF arm; **SolidWorks** mechanical design; NEMA steppers, Hall-effect encoders, belt-driven transmission; closed-loop PID; C++ and ROS2.
  - **Takachar Co-op:** Climate-tech R&D; hardware user manuals, BOM management, internal MediaWiki SOPs, on-site mechanical re-assembly in Salmon Arm.
  - **Credentials:** BASc in Mechatronic Systems Engineering (SFU), EGBC Engineer-in-Training (EIT).

## 4. CSS & HTML Protection Guardrails
- **`css/style.css` is READ-ONLY by default:** Do NOT modify, reformat, or add rules to `css/style.css` unless the user explicitly asks for CSS edits in the current prompt.
- **No Inline Styles or Invented Classes:** Never add `style="..."` attributes or invent new CSS class names. Reuse only existing classes and structural containers already defined in the target HTML file.
- **Preserve DOM Structure:** When populating placeholders (`write something here` or `.gallery-placeholder`), replace only the text content or approved labels—do not alter grid wrappers, navigation bars, `<head>` metadata, or script tags unless requested.

## 5. Execution & Diff Protocol
- **Halt on Missing Context:** If a prompt references `@notes.md` and the file or target project section does not exist, stop immediately and ask the user before proposing edits.
- **Inline Diffs Only:** Propose targeted inline diffs for the specific files named in the prompt. Never overwrite an entire HTML file silently or create unsolicited files.