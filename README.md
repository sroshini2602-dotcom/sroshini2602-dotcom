<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 300" width="100%">
  <defs>
    <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#050000"/>
      <stop offset="0.45" stop-color="#6b0a0a"/>
      <stop offset="0.8" stop-color="#e2531a"/>
      <stop offset="1" stop-color="#ffb800"/>
    </linearGradient>
    <radialGradient id="sun" cx="0.5" cy="0.5" r="0.5">
      <stop offset="0" stop-color="#fff2b0"/>
      <stop offset="0.5" stop-color="#ffb800"/>
      <stop offset="1" stop-color="#e10600"/>
    </radialGradient>
    <radialGradient id="glow" cx="0.5" cy="0.5" r="0.5">
      <stop offset="0" stop-color="#ffb800" stop-opacity="0.55"/>
      <stop offset="1" stop-color="#ffb800" stop-opacity="0"/>
    </radialGradient>
  </defs>

  <rect width="1000" height="300" fill="url(#sky)"/>

  <!-- stars -->
  <g fill="#ffd966">
    <circle cx="120" cy="30" r="1.5"><animate attributeName="opacity" values="1;0.2;1" dur="2.5s" repeatCount="indefinite"/></circle>
    <circle cx="300" cy="55" r="1.2"><animate attributeName="opacity" values="0.3;1;0.3" dur="3s" repeatCount="indefinite"/></circle>
    <circle cx="700" cy="25" r="1.6"><animate attributeName="opacity" values="1;0.3;1" dur="2s" repeatCount="indefinite"/></circle>
    <circle cx="880" cy="60" r="1.2"><animate attributeName="opacity" values="0.2;1;0.2" dur="3.5s" repeatCount="indefinite"/></circle>
  </g>

  <!-- sun + glow -->
  <circle cx="500" cy="215" r="170" fill="url(#glow)">
    <animate attributeName="r" values="160;185;160" dur="4s" repeatCount="indefinite"/>
  </circle>
  <circle cx="500" cy="215" r="85" fill="url(#sun)"/>

  <!-- title -->
  <text x="500" y="70" text-anchor="middle" font-family="Impact, 'Arial Black', sans-serif" font-size="46" letter-spacing="10" fill="#ffb800" stroke="#000" stroke-width="1.5">ROSHINI</text>
  <text x="500" y="95" text-anchor="middle" font-family="Georgia, serif" font-size="14" letter-spacing="6" fill="#ffe9a8">SWIFT  •  SILENT  •  FEARLESS</text>

  <!-- mountains -->
  <path d="M0 245 L90 190 L170 230 L270 165 L380 235 L470 200 L560 240 L680 170 L790 230 L880 185 L1000 235 L1000 300 L0 300Z" fill="#1a0505"/>
  <path d="M0 255 L120 215 L230 250 L360 205 L500 255 L640 210 L770 252 L900 215 L1000 250 L1000 300 L0 300Z" fill="#0b0202"/>

  <!-- ground -->
  <rect y="247" width="1000" height="53" fill="#000"/>
  <rect y="246" width="1000" height="2" fill="#ffb800" opacity="0.8"/>
  <rect y="248" width="1000" height="1" fill="#e10600" opacity="0.8"/>

  <!-- PANTHER (runs left to right) -->
  <g>
    <animateTransform attributeName="transform" type="translate" values="-220 215;1200 215" dur="9s" repeatCount="indefinite"/>

    <!-- dust -->
    <g fill="#c98a4b">
      <circle cx="-95" cy="30" r="3"><animate attributeName="r" values="2;12" dur="0.9s" repeatCount="indefinite"/><animate attributeName="opacity" values="0.6;0" dur="0.9s" repeatCount="indefinite"/></circle>
      <circle cx="-95" cy="30" r="3"><animate attributeName="r" values="2;12" dur="0.9s" begin="0.3s" repeatCount="indefinite"/><animate attributeName="opacity" values="0.6;0" dur="0.9s" begin="0.3s" repeatCount="indefinite"/></circle>
      <circle cx="-95" cy="30" r="3"><animate attributeName="r" values="2;12" dur="0.9s" begin="0.6s" repeatCount="indefinite"/>
