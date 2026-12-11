# Denis Koterov

I build robots and the software that helps them see, move, and talk to each other. Usually in Rust or Python.

- Currently working at [ORBES.space](https://orbes.space/)
- CS + physics @ University of Maryland, College Park · May 2030
- Robotics research @ [UMD RAAS Lab](https://raaslab.org/)
- Mentor @ [FRC 449](https://robot.mbhs.edu/) · Alum @ [PWRUP (FRC 4765)](https://github.com/PinewoodRobotics)

## Research

<blockquote>
  <p><strong>arXiv ↗</strong>&emsp;<a href="https://arxiv.org/abs/2612.10458v1"><strong>Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?</strong></a></p>
</blockquote>

## Projects

### Custom hexacopter

I designed the airframe in Onshape, wrote the flight and localization software, and built a Gazebo sim for testing mapping runs before flying indoors.

<a href="https://hexacopter-showcase-xbkv.vercel.app/"><picture><source type="image/webp" srcset="assets/hexacopter-project.webp"><img src="assets/hexacopter-project.gif" width="560" height="315" alt="Three shots dissolve into one another: indoor hexacopter flight, the rotating Onshape airframe, and a separate simulated LiDAR run building a 3D map in my Rust port of Google Cartographer."></picture></a>

[Full flight demo](https://hexacopter-showcase-xbkv.vercel.app/) · [3D Cartographer simulation](https://github.com/godbrigero/cartographer-rust#demo)

### [Cartographer in Rust](https://github.com/godbrigero/cartographer-rust)

I ported Google Cartographer to pure Rust for 2D and 3D LiDAR SLAM. It reads existing Cartographer maps and configs and includes Rust versions of all 338 upstream C++ test cases.

<a href="https://github.com/godbrigero/cartographer-rust#demo"><picture><source type="image/webp" srcset="assets/cartographer-map.webp"><img src="https://raw.githubusercontent.com/godbrigero/cartographer-rust/master/docs/media/map_2d.gif" width="560" height="315" alt="A simulated robot builds a 2D occupancy map of an office as it moves."></picture></a>

[2D and 3D demos](https://github.com/godbrigero/cartographer-rust#demo) · [crates.io](https://crates.io/crates/cartographer-slam)

### [TagNet](https://github.com/godbrigero/TagNet)

A tiny neural net that suggests where to look for AprilTags. In my prototype, the detector could skip empty frames or search just the suggested crops.

Prototype output on a Gazebo frame.

<a href="https://github.com/godbrigero/TagNet#readme"><img src="assets/tagnet-heatmap-detections.png" width="780" height="202" alt="The same Gazebo frame in two views: a predicted heatmap highlights likely AprilTag centers, and the hybrid detector outlines five decoded tags in green."></a>

<details>
<summary>Prototype latency benchmark</summary>

<a href="https://github.com/godbrigero/TagNet#readme"><img src="assets/tagnet-latency.png" width="780" height="287" alt="TagNet prototype latency fell from 20.78 to 4.53 milliseconds with a tag in frame and from 17.19 to 1.66 milliseconds on an empty frame."></a>

</details>

### More projects

- [B.L.I.T.Z](https://github.com/PinewoodRobotics/B.L.I.T.Z) deploys and supervises software across Raspberry Pi coprocessors on our [2026 FRC robot](https://github.com/PinewoodRobotics/2026Rebuilt).
- [YAM Dual Arm Controller](https://github.com/godbrigero/YamDualArmController) is a hackathon project for driving two robot arms with SO-101 leaders and recording demonstrations for LeRobot.
- [Autobahn](https://github.com/godbrigero/autobahn) is a Rust pub/sub broker with automatic peer discovery and a [client SDK with RPC support](https://github.com/godbrigero/autobahn_client).
- [editstack](https://github.com/godbrigero/editstack) helps me edit neural network weights by hand and compare the results on fixed test suites.
- [UMD Course Planner](https://course-dependency-graph.vercel.app/) is an interactive map of course prerequisites. [Source](https://github.com/godbrigero/CourseDependencyGraph)
