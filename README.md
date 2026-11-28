# Module 6 - Week 1 Day 1 Demo: JavaScript Factory Design Pattern

**Course:** WEB 403/603 Full Stack Web Development — Westcliff University  
**Student:** Migo Sea ([@MigoSea](https://github.com/MigoSea))  
**Assignment:** Module 6 Week 1 Day 1 Demo (Week 5 Day 1 In-Class Exercise)  
**Repository:** [m6-w1-d1-demo](https://github.com/MigoSea/m6-w1-d1-demo)  

---

## Overview

In this exercise, we implement the **Factory Design Pattern** in JavaScript (Node.js) to encapsulate and manage object instantiation for different electronic gadgets (`Laptop` and `Tablet`). 

The Factory Pattern decouples the client code (`index.js`) from the concrete constructor functions (`laptop.js`, `tablet.js`), providing a centralized interface (`gadgetFactory.js`) to create new instances dynamically based on gadget type.

---

## File Structure & Implementation

```text
m6-w1-d1-demo/
├── factory/
│   ├── gadgetFactory.js   # Factory method creating gadget instances
│   ├── index.js           # Client script consuming the factory API
│   ├── laptop.js          # Laptop constructor function
│   └── tablet.js          # Tablet constructor function
├── screenshots/           # Verification screenshots
│   ├── 01_terminal_node_factory_run.png
│   ├── 02_vscode_constructors_laptop_tablet.png
│   └── 03_vscode_factory_and_index.png
├── package.json
└── README.md
```

### 1. `factory/laptop.js`
Constructor function accepting an attributes object (`ram`, `ssd`, `name`) with default fallback values:
```javascript
const Laptop = function({ ram, ssd, name }) {
  this.ram = ram || 0;
  this.ssd = ssd || 0;
  this.name = name || "";
};

module.exports = Laptop;
```

### 2. `factory/tablet.js`
Constructor function accepting attributes (`ram`, `hdd`, `name`, `network`) with default fallback values:
```javascript
const Tablet = function({ ram, hdd, name, network }) {
  this.ram = ram || 0;
  this.hdd = hdd || 0;
  this.network = network || 0;
  this.name = name || "";
};

module.exports = Tablet;
```

### 3. `factory/gadgetFactory.js`
Factory module mapping gadget types and exposing `createGadget`:
```javascript
const Laptop = require("./laptop");
const Tablet = require("./tablet");

const gadget = { Laptop, Tablet };

module.exports = {
  createGadget(type, attributes) {
    const GadgetType = gadget[type];
    return new GadgetType(attributes);
  }
};
```

### 4. `factory/index.js`
Consumes the factory to create instances and log them to the console:
```javascript
const gadgetFactory = require("./gadgetFactory");

const myLaptop = gadgetFactory.createGadget("Laptop", {
  ram: 8,
  ssd: 256,
  name: "Bab's MacBook Pro"
});

const myTablet = gadgetFactory.createGadget("Tablet", {
  ram: 4,
  hdd: 128,
  network: "4G",
  name: "Bab's iPad"
});

console.log(myLaptop);
console.log(myTablet);
```

---

## How to Run

1. Clone repository:
   ```bash
   git clone https://github.com/MigoSea/m6-w1-d1-demo.git
   cd m6-w1-d1-demo
   ```
2. Execute the script using Node.js:
   ```bash
   node ./factory/index.js
   ```

### Output:
```text
Laptop { ram: 8, ssd: 256, name: "Bab's MacBook Pro" }
Tablet { ram: 4, hdd: 128, network: '4G', name: "Bab's iPad" }
```

---

## Screenshots

| Portion | Screenshot | Description |
|---|---|---|
| **Terminal Output** | ![Terminal Output](screenshots/01_terminal_node_factory_run.png) | Node execution output matching lecture slide 7 |
| **Constructors Code** | ![Constructors](screenshots/02_vscode_constructors_laptop_tablet.png) | VS Code implementation of `laptop.js` and `tablet.js` |
| **Factory Pattern Code** | ![Factory and Index](screenshots/03_vscode_factory_and_index.png) | VS Code implementation of `gadgetFactory.js` and `index.js` |
