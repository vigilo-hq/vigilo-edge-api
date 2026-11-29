<div align="center">

# Vigilo Edge API

### Autonomous On-Premises Crowd Vision and Spatial Intelligence Engine

[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00599C?style=flat-square)](https://github.com/ultralytics/ultralytics)
[![CUDA](https://img.shields.io/badge/CUDA-Hardware%20Accelerated-76B900?style=flat-square&logo=nvidia&logoColor=white)](https://developer.nvidia.com/cuda-zone)

<br/>

<p align="center">
<b>vigilo-edge-api</b> is the autonomous on-premises intelligence node deployed in transit stations and urban control rooms. It ingests multi-camera feeds concurrently, performs real-time pedestrian detection and optical flow analysis, generates 2D floor thermal heatmaps, and evaluates bottleneck surge probabilities entirely on local hardware before securely relaying frames to the cloud.
</p>

<br/>

### Key Capabilities

Multi-Camera Ingestion from RTSP, IP, and local hardware video sources.<br/>
Edge AI Vision powered by YOLOv8 pedestrian tracking and spatial clustering.<br/>
Ground Thermal Heatmaps projecting perspective-scaled Gaussian density kernels.<br/>
Reverse WebSocket Tunneling (/ws/edge) to Cloud Geo Server with zero open inbound ports.<br/>
On-Demand Video Relay with automatic idle standby power management.

<br/>

### Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Start edge server
python main.py --host 0.0.0.0 --port 8000
```

<br/>

Part of the **[Vigilo](https://github.com/vigilo-hq)** ecosystem.

</div>
