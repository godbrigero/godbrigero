# Denis Koterov

I build robotics software for perception, autonomy, and distributed systems.

**University of Maryland, College Park · May 2030**  
I led software for [FRC Team 4765 PWRUP](https://github.com/PinewoodRobotics).

## [Cartographer in Rust](https://github.com/godbrigero/cartographer-rust)

I ported Google Cartographer to pure Rust for 2D and 3D LiDAR SLAM. It supports scan matching and loop closure, reads existing Cartographer maps and configurations, and includes Rust versions of all 338 upstream C++ test cases.

<a href="https://github.com/godbrigero/cartographer-rust#demo"><img src="https://raw.githubusercontent.com/godbrigero/cartographer-rust/master/docs/media/map_2d.gif" width="560" alt="A simulated robot builds a 2D occupancy map of an office as it moves"></a>

[Watch the 2D and 3D demos](https://github.com/godbrigero/cartographer-rust#demo) · [Install from crates.io](https://crates.io/crates/cartographer-slam)

## Selected projects

- **[Onshape Native](https://github.com/godbrigero/onshape-native)** — A local MCP server and browser extension that let tools like Codex and Claude inspect and edit Onshape sketches, features, and assemblies.
- **[B.L.I.T.Z](https://github.com/PinewoodRobotics/B.L.I.T.Z)** — Deployment and process supervision for a fleet of Raspberry Pi robot coprocessors. See the [2026 PWRUP competition robot](https://github.com/PinewoodRobotics/2026Rebuilt) for the FRC stack in use.
- **[TagNet](https://github.com/godbrigero/TagNet)** — A small neural network that predicts where AprilTags are likely to appear, so a traditional detector can search those regions.
- **[YAM Dual Arm Controller](https://github.com/godbrigero/YamDualArmController)** — A hackathon team project that uses SO-101 leader arms to control two YAM robot arms and turns recorded demonstrations into LeRobot datasets for policy training. [Docs](https://godbrigero.github.io/YamDualArmController/)
- **[Autobahn](https://github.com/godbrigero/autobahn)** — A distributed Rust pub/sub broker with peer discovery over mDNS and a [client SDK](https://github.com/godbrigero/autobahn_client) with RPC support.
- **[editstack](https://github.com/godbrigero/editstack)** — A toolkit for editing neural network weights directly and evaluating each variant against fixed test suites.

I also built an [interactive UMD course prerequisite planner](https://course-dependency-graph.vercel.app/) ([source](https://github.com/godbrigero/CourseDependencyGraph)).
