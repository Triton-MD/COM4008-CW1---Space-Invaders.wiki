Developer: Yusaf Ali
Student ID: 22516865
GitHub Username: yu5af
Requirement: R3 - Barriers

## 1. Requirement Overview 

My assigned requirement was to design and implement the destructible barriers for our Space Invader game using Python and Pygame.

The barriers provide protection against for the player against enemy projectiles. They gradually become damaged when hit by bullets and are removed completely once all solid pixels have been destroyed.

The main objectives were to create four barriers 32 x 32 pixels, which are positioned the barriers evenly across the screen, which allows both players and invader bullets to damage barriers. This can let bullets to pass through previously destroyed areas. After the bullets destroy the barriers, the barriers are completely remove, they disappear from the screen. 

## 2. The technical design

The barrier system was designed using object-oriented programming (OOP). With each barrier this is represented as an independent object with its own position, image and collision mask.

The implementation is seperated into different files to improve maintainability and organisation

Files and their purpose:

game/barriers/barrier.py - this defines the barrier class and damage bahaviours.
game/barriers/barrier_row.py - this file creates and position the barriers.
game/barriers/_init_.py - this file provides access to the barrier components.
game/collisions.py - this file handles interactions between barriers, bullets and invaders.
test/test_barriers.py - this file contains the automated tests for R3.

## 3. Object-Oriented Programming 

The barrier class inherits from the Pygame sprite, pygame.sprite.Sprite. This allows each barrier to use existing Pygame sprite functionality, including sprite groups and objects to be removed.

The constructor initialises the barriers's surface, the pixel mask and rectangle.

This allows encapsulation is demonstrated by grouping the damaged related methods and barrier's attributes within the Barrier class. Also, each barrier maintains its own state which means the damage to one barrier doesn't affect the other barriers.

## 4. Barrier Spacing and Creation

The 'build_barriers()' function creates a group of evenly spaced barriers. 

However, instead of hardcoding the position of each barrier, I used the following calculation: 

gap = (screen_width - width * count) / (count + 1)

The total width occupied by the barriers is subtracted from the screen width. The remaining space is dividing by the number of barriers plus one to include the gaps at both edges.

A loop then calculates the position of each barrier:

x = int(gap + i * (width + gap))

This approach makes the barrier positioning adaptable to different screen widths when the row is generated.

## 5. Pixel Masks and Barrier Damage

Each barrier uses a Pygame Surface with transparency enabled. The pixel mask is generated from the surface to identify which pixels are solid and which are transparent. When a bullet hits a solid area the transparent circles are drawn onto the surface to simulate detoriation over time. The mask is regenerated after damage so that collision detection remains consistent with the visible shape of the barrier. This can allow bullets to travel through previously destroyed areas rather than treating the entire barrier as a solid rectangle.

## 6. Collision Detection

This is perform into two stages. Firstly, rectangular collision detection identifies whether a bullet overlaps a barrier. Second, the overlapping area is checked for solid pixels using the barrier's mask. And if a solid pixel is detect then the first thing that happen is that damage is applied to the barrier, this causes the bullet to be removed, which then updates the barriers mask. This finally leads tot he barrier being removed if no solid pixels remain.

On the other hand, Invader collisions are handled by removing the overlapping area between the invader and the barrier.

## 7. Barrier Destruction

The number of remaining solid pixels is checked using 'self.mask.count() == 0'. But when this condition becomes true, the barrier is considers to be completely destroyed and can be removed from in its sprite group. This can prevent destroyed barriers from remaining active within the space invader game.

## 8. Development and Version Control

Throughout development, I created my implementation on a seperate GitHub branch which was called 'R3 - Barriers.' This allowed me to work without directly affecting the main branch. GitHub commits were used to record changes throughout my development, and a pull request was to be created to allow the implemtation to be reviewed by other team mates.

## 9. Testing and trials

My automated testing was performed by using PyTEST. 

The following tests were completely successfully:
Module Imports - Pass
Player bullet damage - Pass
Invade bullet damage - Pass
Barrier spacing - Pass
Edge pixel hit - Pass
Complete barrier destruction - Pass
Bullet passing through a gap - Pass
Invader overlap - Pass
Bullet Collision - Pass

### The Individual test results

```text
9 passed in 0.35s
```

### Shared Project Test Results

```text
37 passed in 4.16s
```

These results were got locally using Python 3.12 and PyGame 2.6.1 on the downloaded main branch. I also used a standalone barrier demonstration to manually observe barrier resetting, damage and destruction.

## 10. The Debugging Phase

So during the development, I encountered an issue where the invaders_vs_barriers() function has been defined twice within the collision module. This duplicate function was overriding the implemented version, causing the invader overlap test to failure. I then corrected the duplication definition and reran the automated tests to allow to confirm that the issue has been resolved. This demonstrate the main importance of debugging and regression testing. The relevant fix commits was 86784e7.

## 11. Teamwork and integration

The main barrier system was to design the interaction between the player combat and invader fleet systems which were developed by my teams. The shared function were used to manage the interactions and collision between these the different components. Following the different updates towards the shared project, all of the automated tests passed locally, from my laptop, I was only able to see only 37, but my teammate Stefan, said he had 43. This may be due to my code or my Github having some sort of technical errors in the back end of the code. This caused my downloaded version to not being able to launch due to my main game loop. This raised a 'NotImplementedError' when launching the game. But my team mate Stefan reported the game to be working on his verision as I spoke about before.

## 12. Evaluation and Improvements in the Future

In conclusion, the implementation successfully acheived the main objectives of R3, this supports the nine passing individual automated tests.

In the future, I would improve by creating barrier shapes closer to the original Space Invaders games. Also, I would introduce more varied damage patterns and improve collision detection performance. In addition, I would have like to add further automated tests for complete gameplay integration.

Overall, this project gained my skill to understand OOP, collision detections, algorithms, collaboration software development and automated testing. So I would have better gameplay integration.

## 13. References and AI declaration

- [Python Documentation](https://docs.python.org/3/)
- [Pygame Documentation](https://www.pygame.org/docs/)
- [Pytest Documentation](https://docs.pytest.org/)
- [GitHub Documentation](https://docs.github.com/)
- [OpenAI ChatGPT](https://chatgpt.com/)

I used Chatgpt to assist with the code debugging, development, understanding programming concepts and prepare for technical documentation. This implementation was tested using automated tests and different manual demonstrations.
