<img width="1664" height="2496" alt="image" src="https://github.com/user-attachments/assets/910cb036-fd31-4ec2-8f8e-20bac84de8c5" />

Morphs CalcPad v1.05

The High-Precision Scientific Calculator with a Zero-Knowledge Encrypted Stealth
Vault

Morphs CalcPad is an offline, dual-surface utility designed for mobile, tablet,
and desktop browser/WebView environments (including Hermit, AppCreator24, and
Website2APK). On the surface, it serves as an ergonomic scientific calculator.
Beneath its mathematical interface lies a PIN-activated, zero-knowledge
encrypted vault for private notes, interactive markdown checklists, confidential
credentials, and clipboard snippets.

Key Capabilities & Highlights

1. Surface Scientific Workstation

  - Bottom-Anchored Ergonomics: An 8-row, 5-column scientific keypad anchored
    flush to the bottom with built-in navigation bar clearance
    (max(env(safe-area-inset-bottom), 22px)), keeping every key (including 00,
    ., ANS, and =) within natural thumb reach.
  - Expanded Display Stage: Real-time multi-line expression history, dedicated
    angle mode toggles (DEG / RAD), dynamic memory indicators (M: 0), and
    auto-scaling typography.
  - Full Scientific Math Suite: Trigonometric (sin, cos, tan), logarithmic (ln,
    log), power (x², xʸ), roots (√), reciprocal (1/x), factorial (n!), constants
    (\pi, e), percentages, parentheses, and Ans recall.
  - Calculation History Tape: Slide-down history drawer tracking past
    calculations with one-tap expression recall and tape-clearing capabilities.

2. Stealth Zero-Knowledge Vault Subsystem

  - Stealth Trigger: Enter your private numerical PIN (4–8 digits) on the
    calculator keypad and tap =. If the PIN matches, the calculator seamlessly
    transitions into the Encrypted Vault workspace without revealing any visual
    clues to unauthorized users.
  - PIN Leak Prevention & Scrubbing: Potential PINs are intercepted before
    reaching the calculation engine, permanently preventing passcodes from being
    evaluated as math or logged to the calculation history tape. Unlocking or
    changing a PIN retroactively scrubs any matching records from memory and
    local storage.
  - Military-Grade Web Crypto: Derives keys via PBKDF2-SHA256 across 310,000
    iterations and seals all content using authenticated AES-256-GCM with
    unique 16-byte cryptographic salts and 12-byte initialization vectors (IVs).
  - Encrypted Notes & Markdown: Create, tag, and search encrypted notes.
    Includes an interactive live Markdown preview supporting headings, styled
    typography, code blocks, and clickable interactive checklists (- [ ] / -
    [x]). Notes feature direct card deletion and in-drawer delete controls with
    confirmation safeguards.
  - Confidential Snippets & Secrets: Fast-access clipboard and secret storage
    with instant one-tap copy and paste actions, managed via a native-themed
    modal (zero blocking browser prompts).
  - Dual Inactivity Auto-Lock: Automatically locks and purges master keys from
    RAM when idle (selectable: 20s, 60s, 5m, or Off) or the moment the app loses
    focus/is backgrounded (visibilitychange).

3. Unified Preferences & Encrypted Archive Engine

  - Ultra-Lightweight Unified Backup: Exports a single, compact .json envelope
    combining the encrypted vault payload with your active UI configurations
    (theme, typography scale, dead-zone state, auto-lock ceiling, and angle
    mode) adding less than 150 bytes of overhead. Restoring on a new device
    restores both your vault data and customized interface.
  - Universal Downloader Cascade: Bypasses Android WebView download restrictions
    through a 4-stage cascade (Native OS Share Sheet \rightarrow Text Share
    \rightarrow Blob Anchor \rightarrow In-App Clipboard Fallback Modal).

4. Master Ecosystem Aesthetics & Safety Standards

  - Master 10-Theme Palette Matrix: AAA high-contrast themes including Soft
    Slate, OLED Dark Stealth, Matrix Green, Cyber Yellow, Cyberpunk Pink,
    Dracula Purple, Blood Matrix, Nordic Frost, Solarized Ocean, and Sunset
    Amber.
  - Dead-Zone Hardware Shield: Integrated top spacer shifting all interactive
    targets below camera notches or broken digitizer rows, powered by flex-box
    viewport scaling (100dvh) that prevents bottom keypad clipping.
  - PIN-Guarded Bare-Metal Hot Reset: Destructive resets require vault PIN
    authorization, executing purely in-memory without window.location.reload(),
    preserving Android container stability.
  - Dynamic Support Relays: Dedicated FieldKit-matched Support and About modals
    resolving official support channels dynamically via ASCII byte arrays
    without exposing raw email plaintext.
