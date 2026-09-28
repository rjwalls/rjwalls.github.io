---
layout: unlisted_project
title: Hardware-Assisted Bounce for RISC-V
permalink: /research/hardware-assisted-bounce-amd/
---

<section class="project-hero">
  <div class="project-eyebrow">Research and teaching project · AMD University Program</div>
  <h1>Hardware-Assisted Bounce for RISC-V</h1>
  <p class="project-lede">Can architectural support reduce the cost of resolving and validating protected references while retaining precise failure behavior? This project will answer that question with a Linux-capable RISC-V prototype on AMD FPGA hardware.</p>
  <p class="project-request"><span class="project-request-label">Donation request</span><strong>2 × AMD Virtex UltraScale+ VCU118 Evaluation Kits</strong></p>
</section>

<section class="project-facts" aria-label="Project at a glance">
  <div class="project-fact"><span class="project-fact-label">Platform</span><span class="project-fact-value">AMD VCU118</span></div>
  <div class="project-fact"><span class="project-fact-label">Full system</span><span class="project-fact-value">Rocket + Chipyard + RV64 Linux</span></div>
  <div class="project-fact"><span class="project-fact-label">Research period</span><span class="project-fact-value">Two years</span></div>
  <div class="project-fact"><span class="project-fact-label">Teaching</span><span class="project-fact-value">CS 557 Software Security</span></div>
</section>

<section class="project-section">
  <div class="project-section-header">
    <div class="project-section-number">01 · Research objective</div>
    <div>
      <h2>Move protected-reference resolution into the processor</h2>
      <p class="project-section-intro">Bounce places controlled metadata between selected program references and ordinary heap objects. This makes stale-reference reuse harder to steer without replacing the underlying allocator, but the current prototype performs validation and resolution in software.</p>
    </div>
  </div>
  <div class="project-copy">
    <p>A protected access currently loads a Bounce table entry, validates its state and tag, obtains the underlying object pointer, and then performs the requested access. The two dependent memory operations can become a cost on hot paths. RISC-V provides a practical environment for testing whether a small architectural extension can preserve Bounce's security checks while reducing that cost.</p>
    <blockquote class="project-question">Can a fused load/store path, augmented by a small and correctly invalidated resolution cache, make selective temporal protection substantially cheaper without weakening its failure semantics?</blockquote>
    <p>The project will implement and compare both uncached and cached hardware assistance in a complete RV64 Linux system. The evaluation will separate application performance, target-cycle behavior, FPGA frequency, hardware-resource cost, and security-critical invalidation behavior.</p>
  </div>
</section>

<section class="project-section">
  <div class="project-section-header">
    <div class="project-section-number">02 · Current foundation</div>
    <div>
      <h2>A working software prototype and measurable security effect</h2>
      <p class="project-section-intro">The proposed RISC-V prototype extends the existing Bounce runtime and compiler.</p>
    </div>
  </div>
  <div class="project-copy">
    <p>Our current prototype retains the Linux slab allocator and interposes a tagged Bounce table for selected object types. A compiler rewrites protected allocation, free, and dereference paths. We have evaluated the design in an Android kernel on a Google Pixel 9a and in a matched stale-reference exploitation experiment.</p>
    <div class="project-results" aria-label="Selected preliminary results">
      <div class="project-result"><span class="project-result-number">0.69%</span><span class="project-result-detail">PCMark score difference from stock, within the measured run-to-run variation.</span></div>
      <div class="project-result"><span class="project-result-number">1.17%</span><span class="project-result-detail">Longer Hackbench execution while performing approximately 2.97 billion protected credential resolutions per minute.</span></div>
      <div class="project-result"><span class="project-result-number">218–437×</span><span class="project-result-detail">More stale references and probes per observed success in the evaluated CVE-2022-2602/DirtyCred experiment; requested replacement allocations increased by 3,930–5,459×.</span></div>
    </div>
    <p class="project-caveat"><strong>Preliminary evidence.</strong> These measurements are point estimates for the evaluated software configurations. They establish the foundation and motivation for the project; they do not predict the performance or security properties of the proposed RISC-V implementation.</p>
  </div>
</section>

<section class="project-section">
  <div class="project-section-header">
    <div class="project-section-number">03 · Proposed system</div>
    <div>
      <h2>A full-system hardware/software experiment</h2>
      <p class="project-section-intro">The processor will resolve a tagged Bounce reference, validate the corresponding entry, and complete the final object access as one architectural operation.</p>
    </div>
  </div>
  <div class="project-architecture">
    <img src="{{ site.base }}/img/bounce-riscv-architecture.svg" alt="Diagram of a tagged Bounce reference entering a modified RISC-V load and store path, which validates and resolves the reference, optionally uses a resolution cache, and either reaches the heap object or raises a precise fault.">
  </div>
  <p class="project-caption">The prototype keeps the existing heap allocator and moves protected-reference validation and resolution into a modifiable Rocket-based processor.</p>
  <div class="project-comparison" aria-label="Four evaluated systems">
    <div class="project-comparison-item"><span class="project-comparison-number">1</span><h3>Direct pointers</h3><p>The unmediated baseline establishes the cost of ordinary loads and stores.</p></div>
    <div class="project-comparison-item"><span class="project-comparison-number">2</span><h3>Software Bounce</h3><p>Ordinary RISC-V instructions perform the table lookup, validation, and object access.</p></div>
    <div class="project-comparison-item"><span class="project-comparison-number">3</span><h3>Fused hardware resolution</h3><p>New load and store operations validate and resolve the reference while retaining two dependent memory accesses.</p></div>
    <div class="project-comparison-item"><span class="project-comparison-number">4</span><h3>Cached hardware resolution</h3><p>A small Bounce Resolution Cache removes the table access on a hit and is invalidated before object retirement or entry reassignment.</p></div>
  </div>
</section>

<section class="project-section">
  <div class="project-section-header">
    <div class="project-section-number">04 · Why VCU118</div>
    <div>
      <h2>Focus the effort on the architecture, not board bring-up</h2>
      <p class="project-section-intro">The VCU118 is the appropriate platform because Chipyard already provides a documented path from a Rocket-based design to a Linux-capable physical system on this board.</p>
    </div>
  </div>
  <div class="project-two-column">
    <div class="project-panel">
      <h3>Platform fit</h3>
      <ul>
        <li>Existing Chipyard support for Rocket, external DDR, SD-card boot, UART, JTAG, and RISC-V Linux.</li>
        <li>FPGA capacity for the processor modifications, counters, table interface, resolution cache, and on-chip debug instrumentation.</li>
        <li>A physical implementation for measuring timing closure, resource use, workload behavior, and repeatability beyond software-only simulation.</li>
        <li>A stable platform that can support both research evaluation and a hardware/software security module in CS 557.</li>
      </ul>
    </div>
    <div class="project-panel project-donation-panel">
      <h3>Requested hardware</h3>
      <span class="project-donation-part">2 × EK-U1-VCU118-G</span>
      <p><strong>Reference platform:</strong> stable integration builds, regression baselines, and CS 557 demonstrations.</p>
      <p><strong>Development platform:</strong> active RTL changes, repeated bitstream testing, and independent reproduction.</p>
      <p>The pair permits concurrent development and comparison without destabilizing the reference system. If two boards are unavailable, one board is sufficient for the initial single-core experiment.</p>
    </div>
  </div>
</section>

<section class="project-section">
  <div class="project-section-header">
    <div class="project-section-number">05 · Execution plan</div>
    <div>
      <h2>From Linux baseline to reproducible evaluation</h2>
      <p class="project-section-intro">The project advances in four bounded phases, with functional correctness and precise fault behavior established before the cached optimization is introduced.</p>
    </div>
  </div>
  <div class="project-timeline" aria-label="Two-year project timeline">
    <div class="project-phase"><span class="project-phase-time">Months 1–4</span><h3>Baseline</h3><p>Bring up Rocket and RV64 Linux on the VCU118, port the software Bounce path, and establish direct-pointer and software baselines.</p></div>
    <div class="project-phase"><span class="project-phase-time">Months 5–10</span><h3>Fused operations</h3><p>Add uncached Bounce loads and stores, define precise faults and ordering behavior, and validate stale-reference failure cases.</p></div>
    <div class="project-phase"><span class="project-phase-time">Months 11–16</span><h3>Resolution cache</h3><p>Implement the cache, connect retirement and reassignment invalidation, and stress correctness across reuse transitions.</p></div>
    <div class="project-phase"><span class="project-phase-time">Months 17–24</span><h3>Evaluation and release</h3><p>Measure the four systems, reproduce results across boards, prepare public artifacts, and integrate a focused module into CS 557.</p></div>
  </div>
</section>

<section class="project-section">
  <div class="project-section-header">
    <div class="project-section-number">06 · Research and teaching outcomes</div>
    <div>
      <h2>Research and teaching with the prototype</h2>
      <p class="project-section-intro">The result will support architectural research on selective temporal protection and give students a concrete system for studying the boundary between compiler, runtime, and processor mechanisms.</p>
    </div>
  </div>
  <div class="project-copy">
    <p>The principal investigator is Robert J. Walls, Associate Professor of Computer Science at Worcester Polytechnic Institute. Student researchers will participate in the processor implementation, correctness testing, and evaluation. The resulting system will also support a CS 557 Software Security module in which students compare software and hardware enforcement and examine the security implications of caching and invalidation.</p>
    <ul class="project-output-list">
      <li>Rocket/Chipyard RTL for fused Bounce loads and stores.</li>
      <li>A validated Bounce Resolution Cache and invalidation protocol.</li>
      <li>Compiler and runtime support for the RISC-V prototype.</li>
      <li>Correctness tests for faults, retirement, and entry reassignment.</li>
      <li>Performance, timing, and FPGA-resource measurements.</li>
      <li>Reproducible research artifacts and a CS 557 teaching module.</li>
    </ul>
    <div class="project-resources" aria-label="Platform documentation">
      <a href="https://www.amd.com/en/products/adaptive-socs-and-fpgas/evaluation-boards/vcu118.html">AMD VCU118 product information</a>
      <a href="https://chipyard.readthedocs.io/en/latest/prototyping/vcu118/">Chipyard VCU118 prototyping documentation</a>
    </div>
  </div>
</section>
