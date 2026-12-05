# GrabGaze

<p>
  <img src="assets/grabgaze.jpg" alt="Dobot Magician arm next to the camera glasses and an AprilTag-marked wrench" height="300" />
</p>

A Dobot Magician arm that hands a worker the part they're looking at. The worker wears 3D-printed glasses with a camera; when they hold their gaze on a tagged part, an overhead camera locates that part and the worker's hand, and the arm picks the part up and places it in their hand.

Built in 24 hours at the Toyota Innovation Challenge (May 2026). Won **Best Hackathon Presentation** out of 50 teams. In the live demo the arm delivered 3 tools in sequence.

## How it works

1. **Gaze.** A Raspberry Pi camera on the glasses streams video to the main computer. `apriltag_gaze_node` detects `tag36h11` AprilTags and locks onto a tag that stays near the center of the frame for `stare_time` (1.5 s), then publishes its ID once.
2. **Workspace.** An overhead Orbbec camera sees the table. `apriltag_workspace_node` finds every tag, converts its pixel center to robot XY (mm) through a calibrated homography, and reports the tag's angle so the gripper can align with the part. `arm_detection_node` runs MediaPipe hand landmarks and takes the palm center (midpoint of wrist and middle-finger knuckle) as the drop point.
3. **Validate.** `task_coordinator_node` checks that the gazed tag and a hand are both visible and both inside the arm's reach (135–320 mm from the base). If either check fails, it stays idle and logs why.
4. **Execute.** Open gripper → move above the part → descend and grip → lift → move above the hand → slow to 20 % speed → descend → release → home. A watchdog resets to idle if a service call hangs.

```
glasses camera ──► gaze_camera_node ──► apriltag_gaze_node ──────► /gaze/gazed_tag_id ─┐
                                                                                       │
overhead camera ─► workspace_camera_node ┬► apriltag_workspace_node ─► /workspace/tag_detections ─┤
                                         └► arm_detection_node ─────► /workspace/arm_position ──┤
                                                                                       ▼
                                                                         task_coordinator_node
                                                                                       │
                                                                          dobot_arm_node (pydobot, serial)
```

## Repository layout

| Path | Contents |
|---|---|
| `ros2_ws/src/camera_pipeline` | Camera publishers, gaze and workspace tag detection, hand detection, live preview, status window, recorders |
| `ros2_ws/src/task_coordinator` | Validation and the pick-and-place state machine |
| `ros2_ws/src/dobot_arm` | ROS 2 services for the arm: `move_to_xyz`, `move_joints`, `gripper_control`, `set_speed`, `home`, `rotate_end_effector` |
| `ros2_ws/src/pick_interfaces` | Custom messages (`TagDetection`, `TagDetectionArray`, `RobotPose`) and services |
| `ros2_ws/launch/system.launch.py` | Launches the full system |
| `ros2_ws/scripts/` | Calibration scripts, homography and camera parameters, MediaPipe model, run/preview/test scripts |
| `glasses_detection/` | Standalone prototype of the gaze-lock logic |
| `pi_scripts/` | Camera streaming script for the Pi |
| `CAD/` | SolidWorks model of the camera glasses |
| `provided_code/` | Starter code supplied by the organizers |

Each ROS 2 package has its own README with topics, services and parameters.

## Running

Requires ROS 2 Jazzy on Linux, plus `pydobot`, `pyserial`, `opencv-python`, `pupil-apriltags`, `pyapriltags` and `mediapipe`. The user needs to be in the `dialout` group to open the arm's serial port.

```bash
# Build and launch everything
bash ros2_ws/scripts/run.sh --build

# Cameras, detection and preview window only (no arm)
bash ros2_ws/scripts/preview.sh

# Arm smoke test: home, gripper open/close, one move
bash ros2_ws/scripts/test_arm.sh
```

Serial port, camera sources and the path to the calibration files are set in `system.launch.py`; adjust them for your machine and network.

### Calibration

`ros2_ws/scripts/getTransformationMatrix_linux.py` moves the arm through a grid of known points. At each point the base swings out of view, you place a marker where the tip was, and the script records its pixel position. It then fits the pixel → robot XY homography and saves `HomographyMatrix.npy`. Rerun it whenever the camera or arm moves. `calibrateCamera.py` computes camera intrinsics and only needs rerunning when the camera changes.

## Team

Andrii Bessarab, Jason Liang, Adam Turaj
