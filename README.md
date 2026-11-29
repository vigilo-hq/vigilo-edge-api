# Vigilo On-Premise Multi-Camera Edge Server (`vigilo-edge-api`)

Autonomous On-Premise Edge Brain deployed inside transit station control centers, smart facilities, and urban municipal monitoring rooms. It ingests live video streams from multiple CCTV cameras concurrently, executes real-time pedestrian detection and optical flow tracking on every feed, projects 2D floor-level thermal density heatmaps, isolates dense cluster hulls and gatherings, evaluates bottleneck crowd surge probabilities, and securely coordinates on-demand cloud relay over reverse WebSocket tunnels.

Part of the **Vigilo** intelligent crowd flow and public safety platform. Pairs with [`vigilo-geo-server`](https://github.com/vigilo-hq/vigilo-geo-server), [`vigilo-user-interface`](https://github.com/vigilo-hq/vigilo-user-interface), [`vigilo-user-app`](https://github.com/vigilo-hq/vigilo-user-app), and [`vigilo-admin-interface`](https://github.com/vigilo-hq/vigilo-admin-interface).

---

## Key Capabilities

- **Concurrent Multi-Camera Ingestion**: Concurrently ingests multiple RTSP streams, IP cameras, hardware webcams, and local video feeds without frame blocking or thread starvation.
- **Shared High-Performance AI Engine**: Thread-safe singleton `CrowdDetector` running YOLO26m (`model/best.pt`) and a 21-feature Conflux Random Forest (`model/crowd_random_forest_v1.pkl`), eliminating duplicate model memory footprints in RAM/VRAM.
- **2D Floor-Level Ground Thermal Density Heatmap**: Computes pedestrian floor contact points and projects perspective-scaled Gaussian accumulator kernels (`COLORMAP_TURBO`, under 1.5ms latency).
- **Perspective-Adaptive Spatial Clustering**: Fast BFS graph clustering segregating pedestrians into:
  - *High-Density Zones* (6 or more people): Crimson convex hull polygons with perimeter alerts.
  - *Abnormal Gatherings* (3 to 5 people): Royal blue / amber bounding zones.
  - *Isolated Individuals*: Cyber corner brackets with confidence tags.
- **Local Control-Room Admin Panel**: Zero-dependency, responsive dark-glass dashboard served directly from the edge server at `http://localhost:8000/`:
  - Multi-camera matrix grid (1x1, 2x2, 3x3, responsive).
  - Register new CCTV cameras with physical location coordinates (Floor, X, Y, Latitude/Longitude).
  - Real-time surge warning ticker and emergency chokepoint alerts.
  - Granular control over feeds: Active/Standby power toggle, Public Screen Approval toggle, Heatmap toggle, Cluster hulls toggle.
  - Camera reachability socket ping tester.
- **Persistent Storage**: Camera registry state persists to `camera_registry.json`.
- **Reverse WebSocket Outbound Cloud Relay**: Connects outbound to `vigilo-geo-server` via `/ws/edge` with zero inbound port openings or firewall changes. Transmits telemetry at 1Hz and streams MJPEG video frames on demand.
- **100% Local-First / Air-Gapped Resilient**: Runs entirely inside the local station LAN; all core vision, tracking, and local dashboard functionality persists even during internet outages.

---

## API Reference

### Local Control Room UI
- `GET /` or `GET /admin`: Interactive local admin control panel.

### Station Overview and Telemetry
- `GET /api/overview`: Station-wide aggregated telemetry (total pedestrians across all cameras, active surge warnings, online/standby counts, peak chokepoint zone, public visibility count).
- `GET /health`: Server health check, uptime, and connected camera statistics.
- `GET /api/diagnostics`: Deep diagnostic telemetry for hardware inspection and cloud synchronization state.

### Multi-Camera Management
- `GET /api/cameras`: Lists all registered cameras with real-time status and coordinates.
- `POST /api/cameras`: Registers a new camera (`name`, `source`, `zone`, `coordinates`, `active`, `approved_for_public`, `show_heatmap`, `show_clusters`).
- `GET /api/cameras/{camera_id}`: Single camera telemetry and configuration.
- `PUT /api/cameras/{camera_id}` or `PATCH`: Updates camera configuration (name, source, coordinates, active state).
- `DELETE /api/cameras/{camera_id}`: Deregisters and stops camera pipeline.

### Per-Camera Stream and Controls
- `GET /api/cameras/{camera_id}/stream`: High-throughput Multipart MJPEG live stream with real-time HUD overlays.
- `GET /api/cameras/{camera_id}/stats`: Live JSON telemetry for the specified camera.
- `POST /api/cameras/{camera_id}/toggle`: Toggles power-saving standby mode on/off.
- `POST /api/cameras/{camera_id}/public`: Toggles or sets public visibility approval (`approved_for_public`).
- `POST /api/cameras/{camera_id}/options`: Toggles ground heatmap and spatial cluster overlays.
- `POST /api/cameras/test` or `POST /camera/test`: TCP socket reachability test for target IP/port.

### Backward-Compatible Endpoints
- `GET /video_feed`: Streams primary active camera (or `?camera_id=xxx`).
- `GET /stats`: Primary camera telemetry with embedded `station_overview`.
- `GET /camera/info`, `GET /camera/sources`, `POST /camera/suspend`, `POST /camera/resume`, `POST /camera/toggle`, `POST /camera/options`.

---

## Running the Edge Server Locally

```bash
# 1. Navigate to edge server directory
cd vigilo-edge-api

# 2. Activate Python virtual environment
source ../model/venv/bin/activate
# or: source .venv/bin/activate

# 3. Start the Edge Server
bash start.sh
# or directly:
python main.py --host 0.0.0.0 --port 8000
```

Once running:
- Open `http://localhost:8000` in any browser on the local station network to access the **Control Room Admin Panel**.

---

## System Requirements and Hardware Specifications

The Vigilo Edge Server runs **YOLO26m** (21.8M parameters / 75.0 GFLOPs per frame), a 21-feature **Conflux Random Forest** crowd density classifier, real-time 2D floor thermal heatmaps, perspective-adaptive spatial cluster hulls, and reverse-WebSocket cloud video streaming.

### Hardware Specifications Matrix

| Component | Minimum Specification (1 Camera @ 12-15 FPS) | Recommended Specification (1-4 Cameras @ 25-30 FPS) | Production / High-Load Rig (4+ Cameras) |
| :--- | :--- | :--- | :--- |
| **GPU** | None (CPU fallback) | **NVIDIA GPU with 4GB+ VRAM**<br>(GTX 1650, RTX 3050/3060, RTX 4060) | **NVIDIA Jetson Orin Nano (8GB) / Orin NX (16GB)** or **RTX 4070+ (8GB+ VRAM)** |
| **CPU** | Quad-Core CPU (Intel i5 10th Gen+, AMD Ryzen 3/5) | **6 Cores / 12 Threads** (Intel Core i5-11400 / i5-12400, AMD Ryzen 5 5600+) | **8+ Cores / 16 Threads** (Intel Core i7-12700K+, AMD Ryzen 7 5800X+) |
| **RAM** | **8 GB DDR4** | **16 GB DDR4 / DDR5** | **16 GB - 32 GB DDR5** |
| **Storage** | 10 GB SSD | 20 GB NVMe SSD | 50 GB+ High-Endurance NVMe SSD |
| **Network** | 10 Mbps Outbound Upload | 25-50 Mbps Outbound Upload (Gigabit LAN / Wi-Fi 6) | 100 Mbps+ Dedicated Low-Latency Station Fiber / Ethernet |
| **Operating System** | Linux (Ubuntu 22.04 / 24.04, Arch, Debian) or macOS / Windows 10/11 with WSL2 | Linux (Ubuntu 22.04 LTS recommended) | Linux (Ubuntu 22.04 / 24.04 Server with CUDA 12.x) |

---

### Simultaneous Camera Streams and Capacity Sizing Guide

The number of concurrent streams the edge server can process simultaneously depends on whether the system runs on pure CPU, dedicated NVIDIA GPU, or specialized Jetson edge modules:

| Hardware Tier | Example Hardware | Simultaneous Ingestion (Full AI @ 15-20 FPS) | Simultaneous Ingestion (Full AI @ 25-30 FPS) | Stride 2 Optimized (Alternate Frame AI) | Concurrent Client Viewers (Local Direct MJPEG) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Entry / CPU-Only** | Intel Core i5-11400 / AMD Ryzen 5 5600 (No GPU) | **1-2 Cameras** | **1 Camera** | **2-3 Cameras** | **5-10 Viewers** |
| **Tier 2: Entry GPU / Edge Box** | NVIDIA GTX 1650 / RTX 3050 (4GB-6GB) or Jetson Orin Nano (8GB) | **3-4 Cameras** | **2-3 Cameras** | **4-6 Cameras** | **15-25 Viewers** |
| **Tier 3: Mid-Range GPU (Standard Station)** | NVIDIA RTX 3060 / RTX 4060 (8GB-12GB) or Jetson Orin NX (16GB) | **6-8 Cameras** | **4-6 Cameras** | **8-12 Cameras** | **30-50 Viewers** |
| **Tier 4: High-End Production Rig** | NVIDIA RTX 4070 / RTX 4080 (12GB-16GB) or Jetson AGX Orin (32GB) | **12-16 Cameras** | **8-12 Cameras** | **16-24 Cameras** | **50-100+ Viewers** |
| **Tier 5: Multi-GPU Enterprise Server** | 2x RTX 4090 / NVIDIA RTX A5000 / A6000 (24GB+ VRAM) | **24-32+ Cameras** | **16-24 Cameras** | **32-48+ Cameras** | **100+ Viewers** (or offloaded to Geo Server) |

#### Sizing and Resource Calculation Rules:
1. **GPU VRAM Sizing**:
   - Base footprint (YOLO26m + Random Forest model in PyTorch/CUDA): **~1.2 GB VRAM**.
   - Per-camera video buffer and decoding context: **~350 MB - 500 MB VRAM** at 720p.
   - Formula: `Estimated VRAM (GB) = 1.2 + (Number of Simultaneous Cameras * 0.45)`.
   - *Example: 8 simultaneous cameras on an 8GB RTX 4060 will consume `1.2 + (8 * 0.45) = 4.8 GB VRAM`, safely within the 8GB limit.*

2. **Network Bandwidth per Camera Stream**:
   - 720p @ 15 FPS: **~1.2 - 2.0 Mbps** upload per active stream.
   - 720p @ 25-30 FPS: **~2.5 - 3.8 Mbps** upload per active stream.
   - 1080p @ 25 FPS: **~4.5 - 7.0 Mbps** upload per active stream.

3. **Cloud Fan-Out Offload via Vigilo Geo Server**:
   - When the edge server is connected to the central **Vigilo Cloud Geo Server** (`vigilo-geo-server`), the edge server only uploads **a single stream per active camera** over the reverse WebSocket tunnel (`/ws/edge`).
   - The Cloud Geo Server handles the fan-out to hundreds of passenger web and mobile clients simultaneously, completely shielding the local edge server from client bandwidth bottlenecks.

---

### Performance Tuning and Optimization Guidelines

1. **GPU Acceleration (CUDA / TensorRT)**:
   - On NVIDIA hardware with CUDA installed, PyTorch runs YOLO inference in **8-15 ms** (~60-100 FPS capacity), freeing the CPU entirely for video ingestion and streaming.
2. **Camera Stride Tuning (`stride: 2` or `stride: 3`)**:
   - In `camera_registry.json`, setting `"stride": 2` executes YOLO inference on every alternate frame and interpolates, reducing compute load by **50%** while maintaining smooth visual tracking.
3. **Stream Resolution**:
   - Ingest CCTV feeds at **720p (1280x720)** rather than 1080p or 4K. 720p provides the ideal balance between detection accuracy and inference throughput.
4. **Intel OpenVINO / ONNX Acceleration (for CPU/iGPU)**:
   - For Intel CPUs or integrated Iris Xe graphics, exporting the model via `yolo export format=openvino` accelerates inference by **2x to 3x** on the integrated GPU.
