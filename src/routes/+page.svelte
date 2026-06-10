<script>
  const data = [
    { month: "Jan", rainfall: 3.6 },
    { month: "Feb", rainfall: 3.0 },
    { month: "Mar", rainfall: 4.3 },
    { month: "Apr", rainfall: 4.0 },
    { month: "May", rainfall: 4.5 },
    { month: "Jun", rainfall: 3.9 },
    { month: "Jul", rainfall: 4.4 },
    { month: "Aug", rainfall: 4.1 },
    { month: "Sep", rainfall: 4.0 },
    { month: "Oct", rainfall: 3.9 },
    { month: "Nov", rainfall: 3.8 },
    { month: "Dec", rainfall: 3.6 },
  ];

  const width = 800;
  const height = 400;
  const margin = 50;
  const barWidth = 40;
  const gap = 18;
</script>

<svg {width} {height}>
  {#each data as d, i}
    <rect
      x={margin + i * (barWidth + gap)}
      y={350 - d.rainfall * 60}
      width={barWidth}
      height={d.rainfall * 60}
      fill="#8B2500"
    />
    <text
      x={margin + i * (barWidth + gap) + barWidth / 2}
      y={370}
      text-anchor="middle"
      font-size="12"
    >
      {d.month}
    </text>
  {/each}

  <line x1={margin} y1={350} x2={750} y2={350} stroke="black" />
</svg>
