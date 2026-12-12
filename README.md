# Yes
Cookie Clicker
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Cookie Clicker</title>
<style>
  body {
    margin: 0;
    background: #291b13;
    color: #fff0d0;
    font-family: Georgia, serif;
  }
  header {
    background: #50301d;
    text-align: center;
    padding: 20px;
    font-size: 28px;
    border-bottom: 3px solid #a67b43;
  }
  .game {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px;
    padding: 15px;
  }
  .left, .right {
    background: #513625;
    border: 2px solid #a67b43;
    border-radius: 10px;
    padding: 15px;
    text-align: center;
  }
  #count { font-size: 36px; }
  #cookie {
    font-size: 150px;
    cursor: pointer;
    user-select: none;
    transition: transform .08s;
  }
  #cookie:active { transform: scale(.9); }
  .building, .upgrade {
    width: 100%;
    background: #795239;
    color: white;
    border: 1px solid #bd9566;
    padding: 12px;
    margin: 4px 0;
    cursor: pointer;
    text-align: left;
  }
  button:disabled {
    opacity: .4;
    cursor: not-allowed;
  }
  .building:hover:not(:disabled), .upgrade:hover:not(:disabled) {
    background: #986b43;
  }
  #upgrades { padding: 15px; }
  #golden {
    position: fixed;
    font-size: 50px;
    cursor: pointer;
    display: none;
    z-index: 10;
    background: transparent;
    border: 0;
    padding: 0;
  }
  #save-status {
    font-size: 12px;
    color: #d9bd96;
    margin-top: 8px;
  }
  @media (max-width: 600px) {
    .game { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>
<header>🍪 COOKIE CLICKER 🍪</header>

<div class="game">
  <section class="left">
    <div id="count">0</div>
    <p>Cookies</p>
    <p id="cps">0 cookies per second</p>
    <div id="cookie" role="button" tabindex="0" aria-label="Bake cookies">🍪</div>
    <p>Click to bake cookies!</p>
    <p>Per click: <span id="power">0.001</span></p>
    <p id="save-status">Loading save...</p>
  </section>

  <section class="right">
    <h2>🏪 Store</h2>
    <div id="buildings"></div>
  </section>
</div>

<section id="upgrades">
  <h2>⬆️ Upgrades</h2>
  <div id="upgrade-list"></div>
</section>

<button id="golden" type="button" aria-label="Golden cookie">🍪</button>

<script>
"use strict";

// Store cookie amounts in thousandths of a cookie.
// BigInt keeps large totals and prices exact.
const SCALE = 1000n;

function toUnits(value) {
  const [wholePart, fractionPart = ""] = String(value).split(".");
  const whole = BigInt(wholePart || "0");
  const fraction = BigInt((fractionPart + "000").slice(0, 3));
  return whole * SCALE + fraction;
}

function formatWholeCookies(units) {
  return (units / SCALE).toLocaleString("en-US");
}

function formatUnits(units) {
  const whole = units / SCALE;
  const fraction = String(units % SCALE).padStart(3, "0").replace(/0+$/, "");
  return fraction
    ? `${whole.toLocaleString("en-US")}.${fraction}`
    : whole.toLocaleString("en-US");
}

function readBigInt(value, fallback) {
  try {
    const result = BigInt(value);
    return result >= 0n ? result : fallback;
  } catch {
    return fallback;
  }
}

let cookies = 0n;
let totalCookies = 0n;
let clickPower = 1n;
let cps = 0n;
let totalClicks = 0n;
let goldenClicks = 0n;
let purchasedUpgrades = [];

const buildings = [
  { name: "Cursor", icon: "👆", price: "15", cps: "0.1", owned: 0n },
  { name: "Grandma", icon: "👵", price: "100", cps: "1", owned: 0n },
  { name: "Farm", icon: "🌾", price: "1100", cps: "8", owned: 0n },
  { name: "Mine", icon: "⛏️", price: "12000", cps: "47", owned: 0n },
  { name: "Factory", icon: "🏭", price: "130000", cps: "260", owned: 0n },
  { name: "Bank", icon: "🏦", price: "1400000", cps: "1400", owned: 0n },
  { name: "Temple", icon: "🛕", price: "20000000", cps: "7800", owned: 0n },
  { name: "Wizard Tower", icon: "🧙", price: "330000000", cps: "44000", owned: 0n },
  { name: "Shipment", icon: "🚀", price: "5100000000", cps: "260000", owned: 0n },
  { name: "Alchemy Lab", icon: "⚗️", price: "75000000000", cps: "1600000", owned: 0n },
  { name: "Portal", icon: "🌀", price: "1000000000000", cps: "10000000", owned: 0n },
  { name: "Time Machine", icon: "⏰", price: "14000000000000", cps: "65000000", owned: 0n },
  { name: "Antimatter Condenser", icon: "⚛️", price: "170000000000000", cps: "430000000", owned: 0n },
  { name: "Prism", icon: "💎", price: "2100000000000000", cps: "2900000000", owned: 0n },
  { name: "Chancemaker", icon: "🎰", price: "26000000000000000", cps: "21000000000", owned: 0n },
  { name: "Fractal Engine", icon: "🧬", price: "310000000000000000", cps: "150000000000", owned: 0n },
  { name: "Javascript Console", icon: "💻", price: "7100000000000000000", cps: "1100000000000", owned: 0n },
  { name: "Idleverse", icon: "🌌", price: "120000000000000000000", cps: "8300000000000", owned: 0n },
  { name: "Cortex Baker", icon: "🧠", price: "1300000000000000000000", cps: "64000000000000", owned: 0n },
  { name: "You", icon: "🧑", price: "14000000000000000000000", cps: "510000000000000", owned: 0n }
].map(building => ({
  ...building,
  price: BigInt(building.price) * SCALE,
  cps: toUnits(building.cps)
}));

const upgrades = [
  { name: "Reinforced Index Finger👆", price: "100", multiplier: 2n },
  { name: "Carpal Tunnel Prevention Cream👆", price: "500", multiplier: 2n },
  { name: "Ambidextrous👆👆", price: "5000", multiplier: 2n },
  { name: "Thousand Fingers👆👆", price: "50000", multiplier: 2n },
  { name: "Cosmic Oven🌌", price: "10000000", multiplier: 5n },
  { name: "All of 1", price: "100000000000", multiplier: 100n}
].map(upgrade => ({
  ...upgrade,
  price: BigInt(upgrade.price) * SCALE
}));

function updateCPS() {
  cps = buildings.reduce((sum, building) => {
    return sum + building.cps * building.owned;
  }, 0n);
}

function saveGame() {
  const saveData = {
    cookies: cookies.toString(),
    totalCookies: totalCookies.toString(),
    clickPower: clickPower.toString(),
    totalClicks: totalClicks.toString(),
    goldenClicks: goldenClicks.toString(),
    buildings: buildings.map(building => ({
      owned: building.owned.toString(),
      price: building.price.toString()
    })),
    purchasedUpgrades
  };

  try {
    localStorage.setItem("cookieClickerSave", JSON.stringify(saveData));
    document.getElementById("save-status").textContent =
      "✓ Game saved automatically";
  } catch {
    document.getElementById("save-status").textContent =
      "Saving unavailable here. Try opening the game from localhost.";
  }
}

function loadGame() {
  try {
    const saved = localStorage.getItem("cookieClickerSave");

    if (!saved) {
      document.getElementById("save-status").textContent =
        "New game · Auto-save enabled";
      return;
    }

    const data = JSON.parse(saved);
    cookies = readBigInt(data.cookies, 0n);
    totalCookies = readBigInt(data.totalCookies, 0n);
    const savedClickPower = readBigInt(data.clickPower, 1n);
    clickPower = savedClickPower >= SCALE
      ? savedClickPower / SCALE
      : savedClickPower;
    totalClicks = readBigInt(data.totalClicks, 0n);
    goldenClicks = readBigInt(data.goldenClicks, 0n);

    if (Array.isArray(data.purchasedUpgrades)) {
      purchasedUpgrades = data.purchasedUpgrades.filter(index =>
        Number.isInteger(index) && index >= 0 && index < upgrades.length
      );
    }

    if (Array.isArray(data.buildings)) {
      buildings.forEach((building, index) => {
        const savedBuilding = data.buildings[index];
        if (!savedBuilding) return;

        building.owned = readBigInt(savedBuilding.owned, 0n);
        const savedPrice = readBigInt(savedBuilding.price, building.price);
        if (savedPrice > building.price) building.price = savedPrice;
      });
    }

    updateCPS();
    document.getElementById("save-status").textContent =
      "✓ Saved game loaded";
  } catch {
    document.getElementById("save-status").textContent =
      "Could not load saved game.";
  }
}

function update() {
  document.getElementById("count").textContent =
    formatWholeCookies(cookies);
  document.getElementById("cps").textContent =
    `${formatUnits(cps)} cookies per second`;
  document.getElementById("power").textContent =
    formatUnits(clickPower);

  renderBuildings();
  renderUpgrades();
}

document.getElementById("cookie").addEventListener("click", () => {
  cookies += clickPower;
  totalCookies += clickPower;
  totalClicks++;
  update();
  saveGame();
});

document.getElementById("cookie").addEventListener("keydown", event => {
  if (event.key === "Enter" || event.key === " ") {
    event.preventDefault();
    document.getElementById("cookie").click();
  }
});

function renderBuildings() {
  const container = document.getElementById("buildings");
  container.replaceChildren();

  buildings.forEach((building, index) => {
    const button = document.createElement("button");
    button.className = "building";
    button.disabled = cookies < building.price;
    button.textContent =
      `${building.icon} ${building.name} | Owned: ${building.owned.toLocaleString("en-US")} | ` +
      `Cost: ${formatWholeCookies(building.price)} cookies | ` +
      `${formatUnits(building.cps)} cookies/sec`;

    button.addEventListener("click", () => buyBuilding(index));
    container.appendChild(button);
  });
}

function buyBuilding(index) {
  const building = buildings[index];
  if (cookies < building.price) return;

  cookies -= building.price;
  building.owned++;
  // Exact ceiling of price × 1.15.
  building.price = (building.price * 115n + 99n) / 100n;

  updateCPS();
  update();
  saveGame();
}

function renderUpgrades() {
  const container = document.getElementById("upgrade-list");
  container.replaceChildren();

  upgrades.forEach((upgrade, index) => {
    if (purchasedUpgrades.includes(index)) return;

    const button = document.createElement("button");
    button.className = "upgrade";
    button.disabled = cookies < upgrade.price;
    button.textContent =
      `${upgrade.name} — ${formatWholeCookies(upgrade.price)} cookies`;

    button.addEventListener("click", () => buyUpgrade(index));
    container.appendChild(button);
  });
}

function buyUpgrade(index) {
  const upgrade = upgrades[index];
  if (cookies < upgrade.price) return;

  cookies -= upgrade.price;
  purchasedUpgrades.push(index);
  clickPower *= upgrade.multiplier;

  update();
  saveGame();
}

setInterval(() => {
  cookies += cps;
  totalCookies += cps;
  update();
}, 1000);

const golden = document.getElementById("golden");

function spawnGoldenCookie() {
  if (golden.style.display === "block") return;

  golden.style.left = `${Math.random() * 75 + 10}vw`;
  golden.style.top = `${Math.random() * 65 + 10}vh`;
  golden.style.display = "block";

  setTimeout(() => {
    golden.style.display = "none";
  }, 10000);
}

golden.addEventListener("click", () => {
  const bonus = [
    13n * SCALE,
    cps * 60n,
    cookies / 20n
  ].reduce((largest, value) => value > largest ? value : largest);

  cookies += bonus;
  totalCookies += bonus;
  goldenClicks++;
  golden.style.display = "none";

  update();
  saveGame();
});

setInterval(spawnGoldenCookie, 30000);

loadGame();
update();

setInterval(saveGame, 5000);
window.addEventListener("beforeunload", saveGame);
</script>
</body>
</html>
