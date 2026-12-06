# Hand Detection with ROS & PCL

3D hand detection and tracking in RGB-D point clouds using **ROS (Noetic/Melodic, catkin)** and the **Point Cloud Library (PCL)**.

The goal of the project is to evaluate and select a 3D object detector based on **local features**. Given a reference model of an object (a hand, `mano.pcd`) and a live scene captured by a depth camera, the node locates the object in the scene and estimates its 6-DoF pose.

🎥 **Demo:** [see the result on LinkedIn](https://www.linkedin.com/posts/gonzalo-ferrando-alonso-54b77817a_robaejtica-ros-c-activity-6929749054012723200-CZCA?utm_source=share&utm_medium=member_desktop)

---

## Pipeline

```
/camera/depth/color/points ──► Pre-processing ──► Keypoints ──► Descriptors ──► Matching ──► Pose estimation ──► Refinement
                                (crop, voxel,       (ISS 3D)      (SHOT352)      (correspondence   (RANSAC)           (ICP)
                                 plane removal)                                    estimation)
```

1. **Pre-processing** – crop box / pass-through filtering, voxel-grid downsampling and dominant plane removal with RANSAC segmentation.
2. **Keypoint detection** – Intrinsic Shape Signatures (ISS 3D) on both model and scene.
3. **Description** – SHOT (Signature of Histograms of OrienTations) descriptors computed with OpenMP.
4. **Matching** – correspondence estimation between model and scene descriptors.
5. **Coarse alignment** – RANSAC-based rejection of outlier correspondences to obtain an initial transform.
6. **Fine alignment** – Iterative Closest Point (ICP) refinement and fitness-score check.
7. **Output** – the aligned model, the cropped scene and an RViz marker at the detected hand pose.

Other detectors (Harris 3D, SIFT 3D, FPFH, PFH, Hough 3D grouping) were also explored during the evaluation.

## ROS interface

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribes | `/camera/depth/color/points` | `sensor_msgs/PointCloud2` | Input RGB-D scene |
| Publishes | `/escena` | `sensor_msgs/PointCloud2` | Full scene |
| Publishes | `/escena_recortada` | `sensor_msgs/PointCloud2` | Filtered / cropped scene |
| Publishes | `/mano` | `sensor_msgs/PointCloud2` | Hand model |
| Publishes | `/mano_tracked` | `sensor_msgs/PointCloud2` | Hand model aligned to the scene |
| Publishes | `/mano_marker` | `visualization_msgs/Marker` | Detected hand pose |

## Repository structure

```
paquete_pcl/
├── CMakeLists.txt
├── package.xml
├── launch/
│   ├── programas.launch     # Starts the detection node
│   └── practica2.rviz       # RViz configuration
└── src/
    ├── programa1.cpp        # Detection & tracking node
    └── mano.pcd             # Reference hand model
```

## Requirements

- Ubuntu with ROS 1 (catkin)
- PCL (with `pcl_ros` and `pcl_conversions`)
- OpenCV and `cv_bridge`
- `tf`, `tf2_eigen`, `message_filters`, `image_transport`

## Build

```bash
cd ~/catkin_ws/src
git clone https://github.com/gonfa1999/hand-detection.git
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

## Usage

Run each command in its own terminal:

```bash
# 1. ROS master
roscore

# 2. Detection node
roslaunch paquete_pcl programas.launch

# 3. Visualisation (load launch/practica2.rviz)
rviz

# 4. Recorded RGB-D data (not included in this repository)
rosbag play mano.bag

# 5. Static transform between the map and the camera frame
rosrun tf static_transform_publisher 0 0 0 0 0 0 map camera_depth_optical_frame 50
```

## Author

**Gonzalo Ferrando Alonso** – [GitHub](https://github.com/gonfa1999)
