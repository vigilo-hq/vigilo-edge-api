<div align="center">

# Vigilo On-Premise Multi-Camera Edge Server (`vigilo-edge-api`)

Autonomous On-Premise Edge Brain deployed inside transit station control centers, smart facilities, and urban municipal monitoring rooms. It ingests live video streams from multiple CCTV cameras concurrently, executes real-time pedestrian detection and optical flow tracking on every feed, projects 2D floor-level thermal density heatmaps, isolates dense cluster hulls and gatherings, evaluates bottleneck crowd surge probabilities, and securely coordinates on-demand cloud relay over reverse WebSocket tunnels.

Part of the **Vigilo** intelligent crowd flow and public safety platform. Pairs with [`vigilo-geo-server`](https://github.com/vigilo-hq/vigilo-geo-server), [`vigilo-user-interface`](https://github.com/vigilo-hq/vigilo-user-interface), [`vigilo-user-app`](https://github.com/vigilo-hq/vigilo-user-app), and [`vigilo-admin-interface`](https://github.com/vigilo-hq/vigilo-admin-interface).

---

## Key Capabilities

Concurrent Multi-Camera Ingestion from RTSP, IP, and local hardware video sources.<br/>
Shared Singleton AI Engine running YOLO26m and 21-feature Conflux Random Forest.<br/>
2D Floor-Level Ground Thermal Density Heatmap with perspective-scaled Gaussian accumulator kernels.<br/>
Perspective-Adaptive Spatial Clustering segregating high-density hulls (6+ people) and gatherings (3-5 people).<br/>
Local Control-Room Admin Panel with multi-camera matrix grid (1x1, 2x2, 3x3) and reachability ping tester.<br/>
Reverse WebSocket Outbound Cloud Relay (/ws/edge) with zero inbound port openings.<br/>
100% Local-First / Air-Gapped Resilient: Runs entirely inside the station LAN during network outages.

---

## API Reference

### Local Control Room UI
`GET /` or `GET /admin`: Interactive local admin control panel.

### Station Overview and Telemetry
`GET /api/overview`: Station-wide aggregated telemetry and active surge warnings.<br/>
`GET /health`: Server health check, uptime, and connected camera statistics.<br/>
`GET /api/diagnostics`: Deep diagnostic telemetry for hardware inspection and cloud synchronization state.

### Multi-Camera Management
`GET /api/cameras`: Lists all registered cameras with real-time status and coordinates.<br/>
`POST /api/cameras`: Registers a new camera with physical coordinates.<br/>
`GET /api/cameras/{camera_id}`: Single camera telemetry and configuration.<br/>
`PUT /api/cameras/{camera_id}`: Updates camera configuration.<br/>
`DELETE /api/cameras/{camera_id}`: Deregisters and stops camera pipeline.

### Per-Camera Stream and Controls
`GET /api/cameras/{camera_id}/stream`: High-throughput Multipart MJPEG live stream with HUD overlays.<br/>
`GET /api/cameras/{camera_id}/stats`: Live JSON telemetry for the specified camera.<br/>
`POST /api/cameras/{camera_id}/toggle`: Toggles power-saving standby mode on/off.<br/>
`POST /api/cameras/{camera_id}/public`: Toggles or sets public visibility approval.<br/>
`POST /api/cameras/{camera_id}/options`: Toggles ground heatmap and spatial cluster overlays.<br/>
`POST /api/cameras/test`: TCP socket reachability test for target IP/port.

---

## Running the Edge Server Locally

</div>

<div align="left">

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

</div>

<div align="center">

Once running, open `http://localhost:8000` in any browser on the local station network to access the **Control Room Admin Panel**.

---

## System Requirements and Hardware Specifications

The Vigilo Edge Server runs **YOLO26m** (21.8M parameters / 75.0 GFLOPs per frame), a 21-feature **Conflux Random Forest** crowd density classifier, real-time 2D floor thermal heatmaps, perspective-adaptive spatial cluster hulls, and reverse-WebSocket cloud video streaming.

### Hardware Specifications Matrix

| Component | Minimum Specification (1 Camera @ 12-15 FPS) | Recommended Specification (1-4 Cameras @ 25-30 FPS) | Production / High-Load Rig (4+ Cameras) |
| :---: | :---: | :---: | :---: |
| **GPU** | None (CPU fallback) | **NVIDIA GPU with 4GB+ VRAM**<br>(GTX 1650, RTX 3050/3060, RTX 4060) | **NVIDIA Jetson Orin Nano (8GB) / Orin NX (16GB)** or **RTX 4070+ (8GB+ VRAM)** |
| **CPU** | Quad-Core CPU (Intel i5 10th Gen+, AMD Ryzen 3/5) | **6 Cores / 12 Threads** (Intel Core i5-11400 / i5-12400, AMD Ryzen 5 5600+) | **8+ Cores / 16 Threads** (Intel Core i7-12700K+, AMD Ryzen 7 5800X+) |
| **RAM** | **8 GB DDR4** | **16 GB DDR4 / DDR5** | **16 GB - 32 GB DDR5** |
| **Storage** | 10 GB SSD | 20 GB NVMe SSD | 50 GB+ High-Endurance NVMe SSD |
| **Network** | 10 Mbps Outbound Upload | 25-50 Mbps Outbound Upload (Gigabit LAN / Wi-Fi 6) | 100 Mbps+ Dedicated Low-Latency Station Fiber / Ethernet |
| **Operating System** | Linux (Ubuntu 22.04 / 24.04, Arch, Debian) or macOS / Windows 10/11 with WSL2 | Linux (Ubuntu 22.04 LTS recommended) | Linux (Ubuntu 22.04 / 24.04 Server with CUDA 12.x) |

---

### Simultaneous Camera Streams and Capacity Sizing Guide

| Hardware Tier | Example Hardware | Simultaneous Ingestion (Full AI @ 15-20 FPS) | Simultaneous Ingestion (Full AI @ 25-30 FPS) | Stride 2 Optimized (Alternate Frame AI) | Concurrent Client Viewers (Local Direct MJPEG) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Tier 1: Entry / CPU-Only** | Intel Core i5-11400 / AMD Ryzen 5 5600 (No GPU) | **1-2 Cameras** | **1 Camera** | **2-3 Cameras** | **5-10 Viewers** |
| **Tier 2: Entry GPU / Edge Box** | NVIDIA GTX 1650 / RTX 3050 (4GB-6GB) or Jetson Orin Nano (8GB) | **3-4 Cameras** | **2-3 Cameras** | **4-6 Cameras** | **15-25 Viewers** |
| **Tier 3: Mid-Range GPU (Standard Station)** | NVIDIA RTX 3060 / RTX 4060 (8GB-12GB) or Jetson Orin NX (16GB) | **6-8 Cameras** | **4-6 Cameras** | **8-12 Cameras** | **30-50 Viewers** |
| **Tier 4: High-End Production Rig** | NVIDIA RTX 4070 / RTX 4080 (12GB-16GB) or Jetson AGX Orin (32GB) | **12-16 Cameras** | **8-12 Cameras** | **16-24 Cameras** | **50-100+ Viewers** |
| **Tier 5: Multi-GPU Enterprise Server** | 2x RTX 4090 / NVIDIA RTX A5000 / A6000 (24GB+ VRAM) | **24-32+ Cameras** | **16-24 Cameras** | **32-48+ Cameras** | **100+ Viewers** (or offloaded to Geo Server) |

<br/>

**GPU VRAM Sizing Rule**<br/>
Base footprint: ~1.2 GB VRAM. Per-camera buffer at 720p: ~350 MB - 500 MB VRAM.<br/>
`Estimated VRAM (GB) = 1.2 + (Number of Simultaneous Cameras * 0.45)`

**Network Bandwidth per Camera Stream**<br/>
720p @ 15 FPS: ~1.2 - 2.0 Mbps upload per active stream.<br/>
720p @ 25-30 FPS: ~2.5 - 3.8 Mbps upload per active stream.<br/>
1080p @ 25 FPS: ~4.5 - 7.0 Mbps upload per active stream.

**Cloud Fan-Out Offload via Vigilo Geo Server**<br/>
When connected to the central Cloud Geo Server, the edge server uploads only a single stream per active camera over the reverse WebSocket tunnel (/ws/edge). The Geo Server handles fan-out to hundreds of passenger web and mobile clients simultaneously, shielding the local edge server from client bandwidth bottlenecks.

---

### Performance Tuning and Optimization Guidelines

**GPU Acceleration (CUDA / TensorRT)**<br/>
On NVIDIA hardware with CUDA installed, PyTorch runs YOLO inference in 8-15 ms (~60-100 FPS capacity), freeing the CPU entirely for video ingestion and streaming.

**Camera Stride Tuning (`stride: 2` or `stride: 3`)**<br/>
In `camera_registry.json`, setting `"stride": 2` executes YOLO inference on every alternate frame and interpolates, reducing compute load by 50% while maintaining smooth visual tracking.

**Stream Resolution**<br/>
Ingest CCTV feeds at 720p (1280x720) rather than 1080p or 4K. 720p provides the ideal balance between detection accuracy and inference throughput.

**Intel OpenVINO / ONNX Acceleration**<br/>
For Intel CPUs or integrated Iris Xe graphics, exporting the model via `yolo export format=openvino` accelerates inference by 2x to 3x on the integrated GPU.

---

Part of the **[Vigilo](https://github.com/vigilo-hq)** ecosystem.

</div>
