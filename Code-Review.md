# Tic-Tac-Toe Comments

## HTML
- [x] proper DOCTYPE, html, head, and body tags
- [x] good indentation
- [x] each id is only used once
- [x] classes are applied on elements
- [x] links to CSS file, doesn't use `style` attribute
- [x] links to JS file, doesn't embed JavaScript

## CSS
- [x] good indentation
- [x] sensible id, class names
- [x] no redundancy. Redundant styles are extracted as classes.

## JavaScript
- [x] no syntax errors
- [x] good indentation
- [x] good variable names
- [x] minimal global variables
- [x] handles DOM loading without problems
- [x] functions have good scope (variables aren't declared outside functions)
- [x] functions use parameters
- [ ] functions are used to reduce redundancy

### Generate comments on javascript:
- Nice work! The game works well, your code is well indented and your javascript concepts (for loops, if statements, functions) are well applied. Your use of `===` and `&&` in your if statements are correct.
- For functions that repeat a few times, you can try abstracting them into one function which take in one or two parameters. We can go through this next week if you'd like.

## Gameplay Requirements
- [x] clicking on a box sets X or O
- [x] alternating clicks switches between X and O
- [x] X and O boxes display as different colors
- [x] a cell is not replayable after it's marked
- [ ] a reset button clears the board (does not refresh the page)

## Overall Design
- [ ] one function handles click events for all boxes
- [x] gather user input from `<input>` tags, not `prompt()`
- [ ] display messages in HTML, not using `alert()`

## Bonus
- [x] displays current turn
- [x] able to detect wins
- [ ] win detection uses a helpful parameterized function
- [ ] includes a simple AI

## Licensing
All content is licensed under a CC­BY­NC­SA 4.0 license.
All software code is licensed under GNU GPLv3. For commercial use or alternative licensing, please contact legal@ga.co.