# Supermercado Interactivo — Design Reference & Functionalities

A single-file (`supermercado_interactivo_caja_y_vuelto.html`), zero-dependency educational web app in **Spanish (es-AR)** designed to help kids practice shopping, adding prices, paying with bills, and calculating change—from both sides of the counter.

---

## 1. Visual Design Reference

### Layout Structure (3 Vertical Zones)
The interface is centered inside a `1080px` max-width container (`.app`) with rounded cards (`16px` radius) and soft elevation:

1. **Top Bar (`.topbar`)**: Brand header + segmented **Role Switcher** (`🧑 Soy Cliente` / `🏪 Soy Cajero`) + global controls (`Sonido`, `Vaciar barra`, `Recargar billetera / caja`).
2. **Zone 1 — Top Grid (`.top-grid`, `320px` + `1fr`)**:
   - **Left Card (NPC Panel)**: Expressive inline SVG avatar (Cashier in Client mode, Customer in Cashier mode), live speech bubble (`role="status"`), completed counter (`Compras` / `Ventas`), and a mini-bill tray (`Vuelto del vendedor` / `El cliente pagó con`).
   - **Right Card (Products / Order)**: Interactive 10-item grocery shelf in Client mode, or the customer's read-only basket + sum breakdown + `Otro cliente` button in Cashier mode.
3. **Zone 2 — Central Checkout Counter (`.bar-card`)**:
   - **3-Column Stats Strip**: Displays key numeric indicators (`tabular-nums`).
   - **Dashed Dropzone**: Accepts dragged/clicked products and bills with active drag-over and green payment-success animations.
   - **Cashier Action Bar** (Cashier mode only): Optional `Ver pista` toggle pill and `Entregar vuelto` / `Confirmar pago exacto` button.
4. **Zone 3 — Money Tray (`.wallet-grid`, 4 columns)**:
   - Player's **Billetera** (Client mode) or **Caja registradora** (Cashier mode) showing available stock per denomination and total balance.

### Color Palette & Bill Coding
| Token / Element | Hex / Gradient | Purpose |
|---|---|---|
| Background (`--bg`) | `#f4f6f9` | Soft neutral canvas |
| Surface (`--surface`) | `#ffffff` | Card containers |
| Primary (`--primary`) | `#2563eb` | Active role, primary CTA, prices |
| Success (`--success`) | `#16a34a` | Payment/change accepted, celebration |
| Warning (`--warning`) | `#d97706` | Remaining balance, hints, error feedback |
| `$0` Pago justo | Violet `#ede9fe → #ddd6fe` (`#7c3aed` border) | Exact-payment token in Cashier mode (kid-friendly zero-change option) |
| `$1.000` Bill | Amber `#fef3c7 → #fde68a` (`#f59e0b` border) | Smallest valid denomination |
| `$2.000` Bill | Pink `#fce7f3 → #fbcfe8` (`#ec4899` border) | Medium-low denomination |
| `$10.000` Bill | Sky `#e0f2fe → #bae6fd` (`#0284c7` border) | High denomination |
| `$20.000` Bill | Green `#dcfce7 → #bbf7d0` (`#16a34a` border) | Highest denomination |

### Responsive Breakpoints & Accessibility
- `≤ 820px`: Top grid stacks to 1 column; money tray switches to 2×2.
- `≤ 520px`: Stats strip stacks to 1 column; product grid uses 2 columns.
- Full **drag-and-drop**, **click**, and **keyboard (`Enter` / `Space`)** support on all interactive cards and bills; `aria-live="polite"` on the speech bubble.

---

## 2. Functionalities

### Strict Currency & Product Rules
- **Valid Denominations**: `$1.000`, `$2.000`, `$10.000`, `$20.000` (formatted with `es-AR` thousands separator).
- **Catalog**: 10 everyday items (`Manzanas`, `Pan fresco`, `Leche`, `Bananas`, `Huevos x12`, `Queso`, `Aceite`, `Pollo`, `Carne`, `Yerba`), all priced in multiples of `$1.000` (`$1.000`–`$8.000`) to guarantee exact change is always possible.
- **Greedy Change Algorithm**: `calculateChange(amount)` decomposes any change amount into the fewest valid bills.

### Role 1: 🧑 Soy Cliente (Client Mode)
- **Add / Remove Products**: Drag or click products from `Productos básicos` onto the central counter; click any chip on the counter to remove it.
- **Pay with Bills**: Drag or click bills from `Tu billetera` onto the counter; click a placed bill to return it to the wallet.
- **Automatic Settlement**: Once `Pagado en barra ≥ Total productos`, the register chimes, items fade out, exact change is computed in valid bills, displayed in `Vuelto del vendedor`, and automatically credited back to the player's wallet.
- **Controls**: `Vaciar barra` returns unspent bills to the wallet; `Recargar billetera` resets the wallet to initial stock (`$83.000`).

### Role 2: 🏪 Soy Cajero (Cashier Mode)
- **Random Customer Generator**: Each customer arrives with 1–3 products (capped at `≤ $20.000`) and pays with a realistic non-redundant combination of valid bills (~85% requiring change, ~15% exact payment).
- **Assemble Change**: Player calculates `Pagó el cliente − Total compra` and drags/clicks bills from `Tu caja registradora` onto the counter—or selects the **`🎯 $0 — Pago justo`** card when no change is owed. Clicking a bill/token on the counter removes it.
- **Validation & Feedback**: Clicking `✅ Entregar vuelto` checks the amount (without spoiling exact payments beforehand):
  - **Too little / Too much**: Warning tone + friendly customer prompt to review the math.
  - **Exact match**: Success chime, green flash, customer's payment bills are added to the player's register, `Ventas` increments, and a new customer arrives automatically.
- **Learning Helpers**:
  - `💡 Ver pista`: Toggles an inline subtraction hint (`Pagó − Total = Vuelto`).
  - `🔄 Otro cliente`: Skips to a new customer (returning any placed bills to the register).
  - `💵 Recargar caja`: Resets the register to initial stock (`$136.000`).

### Role Switching & Audio
- **Safe Role Inversion**: Switching between `Soy Cliente` and `Soy Cajero` preserves separate balances (`wallet` vs. `register`) and counters (`Compras` vs. `Ventas`), returning any unsubmitted bills on the counter so no bills are lost.
- **Synthesized Audio**: Built-in Web Audio API tones (product beep, bill chime, cash register triad, warning buzz) with a `Sonido: ON / OFF` toggle.
