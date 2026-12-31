[Back to my profile](https://github.com/ismailhilali9904-collab) · [LinkedIn](https://www.linkedin.com/in/ismail-hilali-b045a330a/) · [Email](mailto:ismailhilali9904@gmail.com)

# Ismail Hilali

**Embedded systems & automotive software** · FST Béni Mellal, Morocco  
Available from **1 February 2027** for a final-year engineering internship (PFE).

I study electrical engineering with a focus on embedded systems and industrial computing. My projects explore how a vehicle can interpret camera images and how to test the software that controls its functions.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./projects-dark.svg">
  <img src="./projects-light.svg" width="100%" alt="Illustrations of the monocular vision, lighting and robotics projects">
</picture>

## Monocular vision for driver assistance

**Python · OpenCV · YOLOv8**

I calibrated a camera using a checkerboard with 30 mm squares. OpenCV found the inner corners in **17 of 26 images**. I used those views to estimate the camera matrix and lens distortion.

| Calibration result | Value |
| --- | --- |
| Focal lengths (fx, fy) | 534.65 px, 534.20 px |
| Principal point (cx, cy) | 336.00 px, 238.21 px |
| Mean reprojection error | 0.16 px |

I then used YOLOv8 on video to locate vehicles and a Hough transform to extract lane markings. The calibration error describes how closely the projected checkerboard corners match their positions in the images. Measuring the accuracy of vehicle distance estimates requires separate ground-truth distances.

## Testing an automotive lighting controller

**MATLAB · Simulink · Stateflow · Embedded Coder**

My controller manages four position lights, two low beams, two high beams and two fog lights. I modeled the fog lights in two parallel Stateflow regions so I could test their switches independently.

For one test, I left both fog switches on and turned off the low beams. Under the model’s requirements, both fog outputs had to turn off. I checked the outputs in model-in-the-loop testing, generated C code and ran a software-in-the-loop simulation.

[See the four fog light test cases in the project notes](./README.md#project-notes)

## Wall-following robot

**ESP32 · Ultrasonic sensing · PWM**

For the MRC 9.0 competition in Rabat, I programmed a four-motor robot. Three ultrasonic sensors measure the space ahead and on either side. I used those readings to adjust the motor speeds and steer the robot along a wall.

## Other engineering work

| Project | My contribution |
| --- | --- |
| Driver monitoring | Developed real-time drowsiness and distraction alerts on Raspberry Pi 4 with OpenCV and MediaPipe. |
| Adaptive cruise control and lane changes | Simulated longitudinal control with MPC and lateral tracking with PID in Simulink. |
| OCP Group · Khouribga, July–August 2026 | Studied a 250 kW agitator drive and simulated the start and stop sequences with lubrication interlocks. |

[Discuss an internship](mailto:ismailhilali9904@gmail.com?subject=Embedded%20software%20internship%20%2F%20PFE%202027)
