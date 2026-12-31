<img src="./ismail.svg" width="100%" alt="Ismail Hilali · Electrical engineering student in embedded systems and automotive software at FST Béni Mellal, Morocco">

I’m Ismail Hilali, an electrical engineering student at FST Béni Mellal, Morocco. I build camera-based driver assistance prototypes and test automotive control logic in Simulink.

**Open to an embedded software internship (PFE) from 1 February 2027.**

[Portfolio](https://ismail-hilali-seii.ardenthull512.chatgpt.site/) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/ismail-hilali-b045a330a/) &nbsp; · &nbsp; [Email](mailto:ismailhilali9904@gmail.com) &nbsp; · &nbsp; [Project notes](#project-notes) &nbsp; · &nbsp; [Tools](#tools)

## Selected projects

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./projects-dark.svg">
  <img src="./projects-light.svg" width="100%" alt="Illustrations of my camera-based vehicle and lane detection project, controller for ten vehicle lights, and ESP32 wall-following robot">
</picture>

[**Monocular ADAS**](https://github.com/ismailhilali9904-collab/Monocular-ADAS-Vision) · [Watch the tracking demo](https://github.com/ismailhilali9904-collab/Monocular-ADAS-Vision/blob/main/docs/roadside.gif) · [Explore the test results](https://github.com/ismailhilali9904-collab/Monocular-ADAS-Vision/blob/main/docs/validation.md)

[**Automotive exterior lighting**](https://github.com/ismailhilali9904-collab/Automotive-Exterior-Lighting) · [View the lamp states](https://github.com/ismailhilali9904-collab/Automotive-Exterior-Lighting/blob/main/results/events.csv) · [Compare MIL and SIL](https://github.com/ismailhilali9904-collab/Automotive-Exterior-Lighting/blob/main/results/comparaison_MIL_SIL.csv)

### Project notes

<details>
<summary><b>Monocular ADAS</b> · What does 0.16 px measure?</summary>

I photographed a checkerboard with 30 mm squares and used OpenCV to estimate the camera’s intrinsics and lens distortion. The mean distance between the detected corners and their projected positions was **0.16 pixels**. This measures calibration quality. Vehicle detection and distance estimation need separate tests.

I used **YOLO11n** and **ByteTrack** to follow vehicles in an eight-second motorway clip. The silver car marked **ID 06** appears in all 480 frames. For forward-facing footage, I use OpenCV’s **Hough transform** to estimate lane boundaries.

</details>

<details>
<summary><b>Vehicle lighting</b> · How I tested ten outputs</summary>

I modeled the position lights, low beams, high beams and fog lights in **Simulink and Stateflow**. One test was to keep a fog light switch on while changing the low beam state.

| Low beams | Front fog switch | Rear fog switch | Expected front / rear fog lights |
| --- | --- | --- | --- |
| Off | On | On | Off / Off |
| On | On | Off | On / Off |
| On | Off | On | Off / On |
| On | On | On | On / On |

I compared the Simulink model (MIL) with the generated C running in software-in-the-loop (SIL). Across 40 seconds at 4 ms intervals, **all 100,010 output pairs matched**. The [timing diagram](https://github.com/ismailhilali9904-collab/Automotive-Exterior-Lighting/blob/main/docs/validation.svg) shows the low beams coming back on after 12 seconds with the high beam switch still held.

</details>

<details>
<summary><b>Wall-following robot</b> · From sensor readings to motor commands</summary>

For **MRC 9.0 in Rabat**, I programmed an ESP32 to steer a four-motor robot using three ultrasonic sensors. The side sensors measure clearance from the walls, while the front sensor detects obstacles. The controller adjusts the left and right motor speeds using PWM.

</details>

## Tools

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./tools-dark.svg">
  <img src="./tools-light.svg" width="100%" alt="C, C++, Python, MATLAB, Simulink, OpenCV, ESP32 and Raspberry Pi">
</picture>

**Industrial automation** · During my internship at OCP Group in Khouribga, I studied a 250 kW agitator drive and simulated its start and stop sequences, including lubrication checks and fault handling.

<a href="https://github.com/ismailhilali9904-collab?tab=overview&amp;from=2026-01-01&amp;to=2026-12-31"><img src="./circuit.svg" width="100%" alt="A circuit-board snake follows my 2026 public contribution dates, May 7 and December 31"></a>
