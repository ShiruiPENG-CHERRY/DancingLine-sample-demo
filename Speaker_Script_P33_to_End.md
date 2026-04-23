# Speaker Script — Slides 33 to 46 (≈ 3 min 45 sec)

---

## Slide 33 — Ultrasound Distance Measurement (Task 5) [20s]

Task 5 focuses on distance measurement using the HC-SR04 ultrasonic sensor. We send a 10-microsecond trigger pulse, and the sensor emits an ultrasonic chirp. When the echo returns, the sensor outputs a pulse whose width is proportional to the distance. We then calculate the distance using the formula shown here: time multiplied by the speed of sound, divided by two to account for the round trip. The code on the right implements this in C, and importantly, it includes a timeout mechanism.

---

## Slide 34 — System Integration Challenge (Task 6) [20s]

Task 6 is the integration challenge for Project 5, where we bring together all the subsystems we built. The goal is: the vehicle drives forward, continuously measures distance with the HC-SR04, and once the distance drops below a set threshold, it stops, displays its current status on the LCD screen, and plays music twice through the LM386 audio amplifier. As shown in the flowchart on the right, if the distance is still above the threshold, it loops back and keeps measuring. This was the first time we integrated multiple hardware modules into a single autonomous behaviour, which prepared us well for the final projects.

---

## Slides 35–37 — Project 6 & 7 Overview [15s]

Now moving on to Projects 6 and 7 — the vision-based challenges. These are the most complex projects in our course. 

---

## Slide 38 — Vision Pipeline [25s]

Here is our complete vision pipeline. The Raspberry Pi camera captures video frames in real time. Each frame goes through several processing stages: first, we define a Region of Interest to reduce computation; then we apply a 5-by-5 Gaussian blur to suppress pixel noise; next, we convert from RGB to HSV colour space, which separates colour information from lighting conditions, making detection much more robust. After thresholding to extract the black track, we apply morphological operations to clean up the binary mask. Finally, contour analysis locates the line position and calculates the steering error for PID control. The debug window on the right was essential during development Which shows both the original frame and the processed output, allowing us to tune parameters in real time.

---

## Slide 39 — Line Following [20s]

For vision-based line following, we transitioned from the hardware IR sensors used in Project 4 to a camera-based pipeline running on the Raspberry Pi. The pre-processing stage applies Gaussian blurring followed by Canny edge detection to extract clean line boundaries. Critically, we confined our Region of Interest to the lower third of the frame. By doing this, we reduced the computational load significantly and improved our processing frame rate, which directly translates to faster and more responsive steering. The trajectory plot on the right shows our vehicle successfully tracking the line with smooth, stable movement.

---

## Slide 40 — Alarm, Traffic Light & Music [20s]

Beyond line following, the vehicle handles three template-based recognition tasks. For the alarm, we detect a specific pattern using template matching, which triggers a state transition from standard cruise to high-speed mode. For traffic lights, HSV thresholding isolates red and green — red light zeroes the PWM to stop immediately, green light restores normal cruise speed. For music playback, we use Normalized Cross-Correlation to match a music icon template, which then triggers the LM386 amplifier we built in Project 5.

---

## Slide 41 — Colour & Shape Sorting [15s]

Colour and shape sorting uses a dual-stage filtering approach. First, HSV thresholding classifies the colour of detected objects. Then, contour approximation identifies the geometric shape. 
The key technique here is vertex counting on closed contours — three vertices means a triangle, four means a square, and a high vertex count with a circular contour ratio indicates a circle. 
You can see in the debug window how the system correctly identifies and labels each shape with its colour.

---

## Slide 42 — Obstacle Detour [15s]

For obstacle avoidance, the forward-facing HC-SR04 ultrasonic sensor continuously monitors the path ahead. When a match picture is detected, a detour state machine is triggered. Then the vehicle executes a pre-defined blind-reckoning bypass manoeuvre. Once the camera re-acquires the black line, closed-loop PID control resumes automatically.

---

## Slide 43 — Kick Football [12s]

For the football kicking task, rather than using a fixed blind turning angle, our code actively searches for the target ball colour in the camera frame. Once detected, it centres the ball's contour horizontally in the frame, then drives straight forward to kick the ball toward the designated goal.

---

## Slide 44 — Maze Navigation [15s]

The maze is the most challenging task. We implemented a hierarchical state machine based on wall-following logic. The vehicle fuses distance data from ultrasonic sensors to decide whether to go forward, turn, or reverse at each junction. We also track the vehicle's position using row and column coordinates, which helps prevent repeated visits to the same cell and ensures the vehicle eventually finds the exit.

---

## Slide 45 — Reflection [25s]

Looking back at the full journey across all seven projects, we can see a clear progression. In Projects 1 and 2, we started with basic circuits, Arduino programming, and delay-based vehicle control. Projects 3 and 4 introduced wireless communication, motion sensing, and PID-based line following. In Project 5, we moved to the Raspberry Pi platform and integrated multiple sensors and actuators. And finally, Projects 6 and 7 brought everything together with a camera-based vision pipeline and autonomous multi-task execution. The key takeaway from this entire experience is that effective teamwork made all of this possible. By dividing responsibilities and working in parallel, we were able to build, test, and integrate a fully autonomous vehicle system within tight weekly deadlines.

---

## Slide 46 — Thank You [8s]

That's all for our presentation. Thank you very much for listening. We are happy to answer any questions you may have.

---