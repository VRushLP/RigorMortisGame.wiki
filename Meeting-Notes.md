# 2/19/2017

## Level transitions to castle level
- Long hallway, background (blocks too?) fade to black while Knight continues to move instead of snapping to new level
-- Yoshi's island style transitions (see https://www.youtube.com/watch?v=vH9UIBK07OQ for an example)

## Archer
- Elite archer, some small graphical change to differentiate
- Fires 3 at a time
- update archer to shoot when they can see you. Currently buffers a shot so two happen simultaneously
- Knight's invulnerability frames need to be corrected

## Optimization discussion 
- 2nd canvas for background, cut out a lot of drawing
- perfect for static backgrounds
- B-Tree to check for local collisions

## Level Design
- Redo forest, make 8-10x longer

## Tiled
- Stick with JSON objects
- importing appears to be tough, effectively have to "repaint"

## Debug room
- Wily's castle - doors that teleport you to relevant areas
- requires moving Knight instantly to these locations

## Goals moving forward
### Taylor
- More refactoring/abstraction
- Looking at skeleton and wisp next
- Wisps have a good bit of custom code, may involve expanding engine
- Abstract agents moves game towards having layers of collisions
- Standardize basic object inputs (damage, etc)

### Robert
- Tiled research
- Trying to repro moving platform bug

### Ian
- drawing practice (the infinite cop-out)
- forest boss
- drawing clouds
- breaking up tiles into separate pieces for Tiled

## Future thoughts
- Elite skeleton. Jumps. Wears hat of Jumping
- More inside/outside movement discussion for levels
- Village starts flat, becomes more vertical
- Ian brought up Favelas (https://en.wikipedia.org/wiki/Favela)
- camera shake (requested by Ian)
- Toss together small level ideas. Aim for ~1 screen size
- ratio of Knight to world to blocks
- Research other game ratios
- Look into making HTML5 fullscreen from the browser
- no one likes JS