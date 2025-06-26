 🧠 M.A.M.A.W. Method
Modular Architecture for Minimal Assumptions Workflow

A development strategy that builds software like a structure:
vertical backbone first, then horizontal features, and finally modular refinements — ensuring stability, clarity, and testability at each stage.



Letter | Stands For | Meaning
-- | -- | --
M | Modular | The end goal: swappable, well-scoped components
A | Architecture | The method is design-led and structure-focused
M | Minimal | Start lean, with only essential code and dependencies
A | Assumptions | No premature features or over-design — validate as you go
W | Workflow | A reproducible flow from concept to test to full rollout


<!DOCTYPE html>
<html lang="en">
<head>
</head>
<body>

  <h1>👨‍💻 Developer Guidelines</h1>
  <p>This page outlines coding standards, commit practices, file headers, and teamwork protocols for contributing to <strong>MAMAWMAIL</strong>.</p>

  <div class="section">
    <h2>🔄 Development Methodology</h2>
    <p>MAMAWMAIL follows the <strong>Mamaw Method</strong>:</p>
    <ul>
      <li><strong>Vertical First</strong>: Build the relay pipeline from Python → Android → Device → Dashboard.</li>
      <li><strong>Horizontal Next</strong>: Add modules (peer discovery, path pruning, UI knobs, AI hooks).</li>
      <li><strong>Then Detailing</strong>: Expand module internals once it's flow-tested and validated.</li>
    </ul>
  </div>

  <div class="section">
    <h2>🧱 Codebase Structure (Minimal Viable Skeleton)</h2>
    <pre><code>core/
├── relay_manager.py       # Relay logic & propagation
├── message_packet.py      # Encrypted message formats
├── swarm.py               # Peer scoring + neighbor scan
├── ledger/tracker.py      # SQLite local path tracking
├── config/settings.py     # TTL, ports, debug modes
</code></pre>
    <p><em>New modules must be integrated vertically with test stubs before expanding logic.</em></p>
  </div>

  <div class="section">
    <h2>📐 Coding Conventions</h2>
    <ul>
      <li>Use <code>snake_case</code> for functions, <code>CamelCase</code> for classes.</li>
      <li>Add full header docstrings to each Python file:</li>
    </ul>
    <pre><code>"""
relay_manager.py
----------------
Implements: IFPProtocol – Intelligent Fractal Propagation Protocol

Description:
    Handles 3-way hop propagation, pruning, TTL expiry,
    circular loop avoidance, and success-based cleanup.

Author:
    Engr. Juan Carlos G. Ayeng
    © 2025 — AGPLv3

Last updated:
    June 26, 2025
"""</code></pre>
    <ul>
      <li>Limit each module to <strong>one responsibility</strong>.</li>
      <li>Use <code>logging</code>, not <code>print()</code>, for internal diagnostics.</li>
    </ul>
  </div>

  <div class="section">
    <h2>📥 Commits & Branches</h2>
    <ul>
      <li>Work off of <code>dev</code> branch, PR into <code>main</code> only on tested milestones.</li>
      <li>Commit messages format: <code>[area] short summary</code></li>
      <li>Example: <code>[r]()
