# 💥 Dynamite Chair

A browser-based lunar-lander game with a twist: you have **no throttle** — only **fixed impulse charges**. Each blast applies one identical kick in the direction your craft is pointing, so landing gently becomes a puzzle of arriving at just the right speed for a single kick to cancel your motion.

**[▶ Play it](https://vector76.github.io/dynamite_chair/)**

## How to play

- **← → / A D** or **mouse** — steer (the craft aims at the cursor)
- **Space / click / ▲** — fire a charge
- **F** — toggle auto-fire on contact (fires the final charge for you)
- **V** — toggle visualizations (energy plot, trajectory, tilt cue)
- **M** — mute
- **R** — restart from level 1

Land on the pad slow (≤ 2.0 m/s) and upright (≤ 14°). Turn off **both** auto-fire and visuals for hard mode.

## Notes

- Single self-contained `index.html` — no build step, no external assets. Just open it in a browser.
- The **energy plot** shows kinetic vs. potential energy: free-fall is a straight line (energy is conserved), and each kick jumps you along the kinetic axis. Guide the dot into the green corner to land softly.
