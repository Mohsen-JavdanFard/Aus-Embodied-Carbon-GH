# Aus-Embodied-Carbon-GH 🌿
**Real-time Generative Carbon Optimization Tool for Rhino/Grasshopper**

![Version](https://img.shields.io/badge/version-3.0.0--Plug&Play-blue.svg)
![Platform](https://img.shields.io/badge/platform-Rhino%208%20%7C%20Grasshopper-lightgrey.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## 📌 Abstract & Research Motivation
As Australia transitions toward a Net-Zero built environment by 2050, the National Construction Code (NCC) and the Green Building Council of Australia (GBCA) have introduced stringent limits on **Upfront Embodied Carbon**. 

**Aus-Embodied-Carbon-GH** is an open-source, ultra-lightweight Grasshopper tool that provides instantaneous visual feedback on embodied carbon metrics, enabling true generative design iteration before geometric freezing.

## 📊 Real-Time Visual Feedback
The tool translates complex numerical carbon data into intuitive color-coded physical geometry, bridging the gap between data analytics and spatial design during the Early-Stage Design (Phase Zero).

| Standard Passed (Within Limit) | Standard Exceeded (Over Limit) |
| :---: | :---: |
| <img src="./assets/preview-pass.jpg" width="400"> | <img src="./assets/preview-fail.jpg" width="400"> |

## ⚠️ CRITICAL REQUIREMENT: Rhino Units
Before using this tool, you **MUST** set your Rhino workspace units to **Meters**. The Australian carbon database calculates emissions per cubic meter (m3). 
* *How to fix:* Type `Units` in the Rhino command line and change the model units to `Meters`.

## ✨ Core Features (Zero-Wiring UX)
* **Pre-Wired Template:** Designed specifically for architects. Absolutely no Python or Grasshopper wiring is needed. The tool comes with pre-attached drop-down menus and result panels.
* **Auto-Visualization:** Automatically calculates the volume and paints your Rhino geometry in real-time (Green = Pass, Red = Fail).
* **NCC Alignment:** Database factors are derived from Australian standards (AusLCI, WoodSolutions, Think Brick).

## 🚀 3-Step Super Simple Usage Guide
We have packaged the entire logic, user interface, and visualizers into a single, ready-to-use template object.

### Step 1: Installation
Download the `AusCarbonCalc.ghuser` from the [Releases](./releases) folder and **Drag & Drop** it onto your Grasshopper canvas.
*You will immediately see the complete, pre-wired toolkit appear on your screen.*

### Step 2: Assign Geometry
Right-click the pre-attached `Brep` component, select **`Set one Brep`**, and click on your target wall or slab in the Rhino viewport.

### Step 3: Select & Read
1. Use the **Drop-down menu** to select your building material. 
2. Read the exact CO2-e footprint instantly on the pre-attached yellow **Text Panel**.
3. **Visual Feedback:** Change your Rhino viewport to `Shaded` or `Rendered`. Hide your original geometry, and watch the colors update live as you scale your design!

## 👥 Project Collaborators
* **Faezeh Akbari Nikjeh** *(Architectural Researcher & Lead Designer)* * **Mohsen JavdanFard** *(Systems Engineer & Automation Developer)*