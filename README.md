# Logic Gates & Number System Converter (A/L ICT Studio)

An interactive web learning tool built for Sri Lankan A/L ICT students featuring a **Logic Gate & Truth Table Simulator** and a **Step-by-Step Number System Converter** (HTML, Tailwind CSS, JavaScript).

## Features

### 1. Logic Gate & Truth Table Simulator
- Supports **AND, OR, NOT, NAND, NOR, and XOR** gates.
- Interactive **Input A** and **Input B** toggle switches (`0` / `1`) with automatic input disable for the `NOT` gate.
- Live **SVG circuit diagram** with glowing active wires and output indicator (`HIGH (1)` / `LOW (0)`).
- Displays the **Boolean expression** along with both **English and Sinhala** explanations.
- Dynamic **Truth Table** that highlights the currently active row.

### 2. Number System Converter
- Converts between **Binary (Base 2)**, **Octal (Base 8)**, **Decimal (Base 10)**, and **Hexadecimal (Base 16)**.
- **Quick View cards** showing the value across all 4 bases simultaneously.
- **Swap Bases** button, input validation, and **Copy Result** button.
- Clear **Step-by-Step Calculations**:
  - *Positional Weight Expansion* (other bases → Decimal)
  - *Repeated Division* (Decimal → other bases)
  - Combined *Base X → 10 → Base Y* breakdown

## Tech Stack

- **HTML5 & JavaScript** (single-file architecture, no build step required)
- **Tailwind CSS** (via CDN)
- **Google Fonts:** Inter & JetBrains Mono

## Run Locally

1. Save the file as `index.html`.
2. Open `index.html` in any modern web browser (an internet connection is required for Tailwind CSS and Google Fonts CDNs).

## GitHub Pages

1. Push `index.html` to your GitHub repository.
2. Go to **Settings → Pages**, choose your branch and root folder, and click **Save**.
