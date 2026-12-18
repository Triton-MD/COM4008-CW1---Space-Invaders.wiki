Developer: Yusaf Ali
GitHub Username: yu5af
Requirements: R3 - Barriers
Branch: r3-barriers

## 1. Early Developments and Designs

The following dates are referenced in my GitHub commit messages.

### 10/10/2026 - The initial package structure

A. Planning the structure of the barrier package
B. Separating the barrier functionality into different files

### 11.11.2026 - Pixel Erosion
* Developing the pixel erosion effects
* Using transparency to represent damaged areas

### 13.11.2026 - Barrier Spacing 

* Working on the calculation for evenly spaced barriers
* Using the screen width to calculate barrier positions

### 15.11.2026 - Solid Pixel Detection
 * Checking whether individual pixels are solid
 * Using pixel masks for collision detection

### 20.11.2026 - Barrier Hit Method

* Developing the hit method
* Updating the pixel mask after damage

## 2. Recorded Github development

### 01.12.2026 - Initial Implementation Commits

* Documented the barrier package structure
* Added pixel erosions functionality
* Implemented evenly spaced barriers

### 06.12.2026 - Testing and Debugging

During testing, I encountered a problem where the invaders_vs_barriers() function was defined twice.

I corrected the duplicate function and reran the automated tests to confirm that the issue had been resolved.

Relevant commits:

* 72c9961 - Barrier interaction tests
* 86784e7 - Duplicate collision function fix 

### 07.12.2026 - Manual Demonstration

I created a standalome Pygame demonstration to visually test my barrier implementation.

This allowed me to test: 

- Player bullet damage
- Invader bullet damage
- Partial barrier destruction
- Complete barrier destruction
- Resetting the barriers

Relevant commits: 

- 5f17d07 - Create barrier_demo.py
- 7031008 - Add r3 barrier demostration

## 3. Final test

- Individual Barriers tests: 9 passed
- Shared Project tests: 37 passed

## 4. Supporting Evidence

[GitHub Commit History](https://github.com/Triton-MD/COM4008-CW1---Space-Invaders/commits/r3-barriers/)

[Pull Request](https://github.com/Triton-MD/COM4008-CW1---Space-Invaders/pull/1)

 