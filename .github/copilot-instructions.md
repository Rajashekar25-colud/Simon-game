# Simon Game - AI Coding Instructions

## Project Overview
This is a **memory game implementation** using vanilla HTML/CSS/JavaScript. The player must memorize and repeat an increasingly longer sequence of colored button flashes.

## Architecture

### Game Flow (Single-Threaded State Machine)
1. **Initialization**: Key press triggers `started = true` and `levelUp()`
2. **Game Phase**: Computer generates random color, adds to `gameSeq`, flashes it
3. **User Phase**: Player clicks buttons, their sequence stored in `userSeq`
4. **Validation**: Each click checked against corresponding `gameSeq` index via `checkAns()`
5. **Reset**: Game over on mismatch; press any key to restart

### Key State Variables
- `gameSeq[]` - Computer's sequence (persistent across levels)
- `userSeq[]` - Current level's player input (reset each level)
- `level` - Current level number
- `started` - Boolean gate preventing multiple simultaneous games

### Component Responsibilities
- **[SimonGame.html](SimonGame.html)**: 4-button grid layout (2x2), single `<h2>` for status messages
- **[script.js](script.js)**: Game logic, event handlers, DOM manipulation
- **[style.css](style.css)**: Button styling, flash animations via `.flash` and `.userflash` classes

## Critical Code Patterns

### Flash Animations
Two distinct animation classes trigger via `setTimeout()` timing:
- `.flash` (250ms): Computer's turn - buttons turn white
- `.userflash` (250ms): Player feedback - buttons turn green
- **Pattern**: Add class → Visual feedback → Remove class after delay

### Index-Based Validation
`checkAns(idx)` compares single index position: `userSeq[idx] === gameSeq[idx]`
- Validates incrementally as user clicks (not batch validation)
- Index passed from `btnPress()` as `userSeq.length - 1`

### Event Delegation
All button click logic uses single handler attached in loop:
```javascript
for(btn of allBtns) {
    btn.addEventListener("click", btnPress);
}
```
Access button identity via `btn.getAttribute("id")` (matches color name)

## Common Issues & Fixes

| Issue | Root Cause | Solution |
|-------|-----------|----------|
| Multiple games start on repeated keypresses | `started` flag not preventing re-entry | Ensure `reset()` sets `started = false` |
| Flash animations don't sync with sequence playback | `setTimeout()` timing conflicts | Add delay before `gameflash()` call |
| User clicks register after game over | `btnPress()` still attached post-reset | Remove/re-attach listeners or add guard check |
| Button IDs don't match color class names | Mismatch in HTML ids vs CSS classes | Keep HTML `id="{color}"` matching `.{color}` classes |

## Bug in Current Code
**Line 44**: `setTimeout(levelUp(), 1000)` executes immediately instead of scheduling
- **Fix**: Change to `setTimeout(() => levelUp(), 1000)` or `setTimeout(levelUp, 1000)`

## When Extending Features
- Add new colors: Update `btns[]` array, add CSS styles, add HTML buttons with matching `id`
- Add sound effects: Attach audio elements by color id, play in `gameflash()`/`userflash()`
- Add difficulty levels: Multiply timeout delays by difficulty factor in `levelUp()`
