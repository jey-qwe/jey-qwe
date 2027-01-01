<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 260" width="900" height="260">
  <defs>
    <radialGradient id="equinoxGlow" cx="72%" cy="50%" r="48%">
      <stop offset="0%" stop-color="#e8ecef" stop-opacity="0.06" />
      <stop offset="60%" stop-color="#9aa4ad" stop-opacity="0.015" />
      <stop offset="100%" stop-color="#0a0a0a" stop-opacity="0" />
    </radialGradient>
    <pattern id="grid" width="32" height="32" patternUnits="userSpaceOnUse">
      <path d="M 32 0 L 0 0 0 32" fill="none" stroke="#181818" stroke-width="0.75" />
    </pattern>
  </defs>

  
  <rect width="900" height="260" rx="8" fill="#0a0a0a" />
  <rect width="900" height="260" rx="8" fill="url(#grid)" />
  <rect width="900" height="260" rx="8" fill="url(#equinoxGlow)" />
  <rect x="0.75" y="0.75" width="898.5" height="258.5" rx="7.5" fill="none" stroke="#262626" stroke-width="1" />

  
  <text x="36" y="34" font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" font-size="10" fill="#525252" letter-spacing="1.5">EQUINOX // SYS.01</text>
  <text x="864" y="34" text-anchor="end" font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" font-size="10" fill="#525252" letter-spacing="1.5">SEMEY, KZ · 2027</text>
  <line x1="36" y1="46" x2="864" y2="46" stroke="#1c1c1c" stroke-width="1" />

  
  <text x="36" y="88" font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" font-size="13" fill="#737373">$ whoami</text>
  <text x="36" y="138" font-family="ui-sans-serif, -apple-system, BlinkMacSystemFont, &#39;Segoe UI&#39;, Roboto, sans-serif" font-size="48" font-weight="700" fill="#e8ecef" letter-spacing="-1">jey-qwe</text>
  <text x="36" y="172" font-family="ui-sans-serif, -apple-system, BlinkMacSystemFont, &#39;Segoe UI&#39;, Roboto, sans-serif" font-size="16" font-weight="500" fill="#9aa4ad">AI Systems &amp; ML Research</text>
  <text x="36" y="202" font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" font-size="12" fill="#5e6770">Looped Transformers · Eval Harnesses · Interpretability</text>
  <text x="36" y="226" font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" font-size="11" fill="#404040">Python · PyTorch · Rust · MuJoCo</text>

  
  <rect x="498" y="68" width="366" height="160" rx="6" fill="#0d0d0d" stroke="#242424" stroke-width="1" />
  <circle cx="516" cy="86" r="3" fill="#404040" />
  <circle cx="528" cy="86" r="3" fill="#404040" />
  <circle cx="540" cy="86" r="3" fill="#404040" />
  <text x="846" y="90" text-anchor="end" font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" font-size="11" fill="#5e6770">eval_harness.py</text>
  <line x1="498" y1="102" x2="864" y2="102" stroke="#1a1a1a" stroke-width="1" />

  
  <g font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" font-size="12">
    <text x="518" y="128" fill="#737373">system = <tspan fill="#e8ecef">EvalHarness</tspan>(model=<tspan fill="#9aa4ad">"loop-tf"</tspan>)</text>
    <text x="518" y="148" fill="#737373">  .with_probe(<tspan fill="#9aa4ad">"svd_nullspace"</tspan>)</text>
    <text x="518" y="168" fill="#737373">  .with_gate(<tspan fill="#9aa4ad">"entropy_prior"</tspan>, t_max=<tspan fill="#e8ecef">4</tspan>)</text>
    <text x="518" y="188" fill="#737373">  .calibrate(<tspan fill="#9aa4ad">"cma_es"</tspan>)</text>
    <text x="518" y="212" fill="#525252">// singularity // mode collapse boundary</text>
  </g>
</svg><img width="900" height="260" alt="gemini-svg" src="https://github.com/user-attachments/assets/c5f59769-c800-452b-9db4-b77eb8ef3c2e" />
<div align="center">
  <img src="./banner.svg" alt="jey-qwe banner" width="100%" />
</div>

<p align="left">
  <a href="https://jey-qwe.github.io/"><img src="https://img.shields.io/badge/PORTFOLIO-jey--qwe.github.io-0a0a0a?style=flat-square&labelColor=0a0a0a&color=e8ecef" /></a>
  <a href="https://github.com/jey-qwe/loop-transformer"><img src="https://img.shields.io/badge/RESEARCH-loop--transformer-0a0a0a?style=flat-square&labelColor=0a0a0a&color=9aa4ad" /></a>
  <a href="https://github.com/jey-qwe/ugc-eval-harness"><img src="https://img.shields.io/badge/EVAL-ugc--eval--harness-0a0a0a?style=flat-square&labelColor=0a0a0a&color=9aa4ad" /></a>
  <a href="https://github.com/jey-qwe/embodied-eval-harness"><img src="https://img.shields.io/badge/EMBODIED-embodied--eval--harness-0a0a0a?style=flat-square&labelColor=0a0a0a&color=9aa4ad" /></a>
</p>

### Active Research & Systems

- **[`loop-transformer`](https://github.com/jey-qwe/loop-transformer)** — Empirical ablation sweeps on small looped LMs (mod-23 arithmetic, $T_{\max}=4$): comparing local vs. global entropy priors, `hidden_diff` / `logit_entropy` heuristics, and learned exit gates against static depth.
- **[`ugc-eval-harness`](https://github.com/jey-qwe/ugc-eval-harness)** — Evaluation harness for borderline false refusals on open-weight LLMs: SVD refusal banks, activation null-space projection, and CMA-ES calibration (tracking happy path, JSON breakage, and mode collapse boundaries).
- **[`embodied-eval-harness`](https://github.com/jey-qwe/embodied-eval-harness)** — Fault-injection and degradation evaluation harness prototype for embodied control loops.
- **[`nocturne`](https://github.com/jey-qwe/nocturne)** *(Archived)* — Multi-agent memory architecture backed by a Rust JSON-RPC MCP engine (`trinity-engram-core`) and Qdrant vector storage.

### GitHub at a glance

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=jey-qwe&show_icons=true&hide_border=true&bg_color=0a0a0a&title_color=e8ecef&text_color=9aa4ad&icon_color=e8ecef&ring_color=e8ecef" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=jey-qwe&layout=compact&hide_border=true&bg_color=0a0a0a&title_color=e8ecef&text_color=9aa4ad" height="165" />
</p>![Uploading gemini-svg.svg…]()

