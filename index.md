# 👋 Hey there, I'm Quinton

I am a **Computer Science** major studying at **University of California, San Diego**. I enjoy the autonomous and mechanical aspects of robotics, I also build interactive visualizations of things I'm interested in.

- 🍞 Built the California Smart Snacks Calculator for USDA!
- 💼 Interned as Data Science Student Researcher @ Pasadena City College
- ⚙️ Currently in Triton Robotics' computer vision/autonomy subdivision, worked on robot simulation, LiDAR, and SLAM algorithms. Website: (https://tritonrobotics.org/)
  - [View the Triton Robotics Robot (Sentry)](./site_images/sentry.jpg)

> Regardless of what change you do, no matter how small, someone will complain. - Jens Bergensten

**Quick Navigation:**

- [Currently Learning](#currently-learning)
- [My (Definitive) Minecraft Cat Breeds Ranking](#my-definitive-minecraft-cat-breeds-ranking)
- [Project Spotlight: Interactive PID Visualization](#project-spotlight-interactive-pid-visualization)

### Currently learning:

- [x] 🔩 Motion Planning for Robots
- [ ] 🖥️ Visual SLAM, 3D Reconstruction, and Sensor Fusion
- [ ] ☕ Kotlin & Minecraft Plugin Development

### My (Definitive) Minecraft Cat Breeds Ranking:

1. Brown Tabby
2. Black
3. Siamese
4. Calico
5. Ragdoll
6. Tuxedo
7. White
8. British Shorthair
9. Orange Tabby
10. Persian

![Minecraft Cats](site_images\mc_cat.jpg)

### Project Spotlight: Interactive PID Visualization

Visualizes various closed-loop control feedback systems by simulating a vehicle navigating a set path. Allows user to interactively adjust control parameters including PID gains.

![PID Site](site_images\wall.png)

Project Repo: (https://github.com/rxlc/wall-following-controllers)

Demo: (https://wall-following-controllers.vercel.app/)

Here is a simple example of how a PD controller might calculate error:

```javascript
function calculatePID(error, previousError) {
  let proportional = Kp * error;
  let derivative = Kd * (error - previousError);
  return proportional + derivative;
}
```
