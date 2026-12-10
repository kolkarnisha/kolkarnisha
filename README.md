<p align="center">
  <img src="assets/banner.png" alt="AI AutoCAD Building Generator Banner" width="100%">
</p>

<h1 align="center">
🏢 AI-Powered AutoCAD 2D/3D Building Generator
</h1>

<p align="center">
Generate Floor Plans • DXF Files • 3D Models • Elevations • BIM Outputs using Python & FastAPI
</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)

![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green?style=for-the-badge&logo=fastapi)

![AutoCAD](https://img.shields.io/badge/AutoCAD-DXF-red?style=for-the-badge)

![Open3D](https://img.shields.io/badge/Open3D-3D_Modeling-orange?style=for-the-badge)

![MySQL](https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql)

</p>

---

# 🚀 Project Overview

This project is a complete Architectural Design Automation Platform that converts floor plans and building specifications into:

✅ AutoCAD DXF Drawings

✅ 2D Floor Plans

✅ Elevation Drawings

✅ Section Drawings

✅ 3D Building Models

✅ BIM Ready Outputs

✅ Downloadable ZIP Packages

---

# 🏗️ Architecture Diagram

<p align="center">
<img src="assets/architecture.png" width="90%">
</p>

```text
Frontend
   ↓
FastAPI
   ↓
CAD Engine
   ↓
DXF Generator
   ↓
3D Generator
   ↓
Rendering Engine
   ↓
ZIP Export
```

---

# 📸 Dashboard Preview

<p align="center">
<img src="assets/dashboard.png" width="90%">
</p>

---

# 📐 Floor Plan Generation

<p align="center">
<img src="assets/floorplan.png" width="90%">
</p>

### Generated Elements

✅ Walls

✅ Doors

✅ Windows

✅ Staircase

✅ Lift

✅ Room Labels

✅ Dimensions

---

# 🔷 DXF Output Preview

<p align="center">
<img src="assets/dxf_preview.png" width="90%">
</p>

### Export Format

```text
building.dxf
```

---

# 🏢 3D Building Preview

<p align="center">
<img src="assets/building3d.png" width="90%">
</p>

Generated Using

- PyVista
- Open3D
- VTK
- Trimesh

Exports

```text
building.obj
building.stl
building.glb
```

---

# 🌇 Building Elevation Preview

<p align="center">
<img src="assets/elevation.png" width="90%">
</p>

Generated Elevations

✅ Front

✅ Rear

✅ Left

✅ Right

---

# 🏗 Project Workflow

<p align="center">
<img src="assets/workflow.png" width="90%">
</p>

```text
Upload Floor Plan
      ↓
Image Processing
      ↓
Room Detection
      ↓
CAD Generation
      ↓
DXF Creation
      ↓
3D Modeling
      ↓
Rendering
      ↓
ZIP Export
```

---

# 🎥 Project Demo

<p align="center">
<img src="assets/demo.gif" width="90%">
</p>

---

# ✨ Major Features

| Feature | Description |
|----------|-------------|
| CAD Generation | Generate complete architectural layouts |
| DXF Export | AutoCAD compatible drawings |
| 3D Modeling | Generate OBJ/STL/GLB |
| Image Processing | Detect walls and rooms |
| Real-Time Updates | WebSocket progress |
| Download Center | Export ZIP packages |
| BIM Ready | IFC Integration Support |

---

# 🛠 Technology Stack

## Backend

<p align="center">

Python • FastAPI • SQLAlchemy • MySQL

</p>

## CAD Engineering

<p align="center">

PyAutoCAD • EZDXF • IFCOpenShell

</p>

## 3D Modeling

<p align="center">

PyVista • Open3D • Trimesh • VTK

</p>

## Computer Vision

<p align="center">

OpenCV • NumPy • SciPy

</p>

---

# 📊 Building Specifications

<p align="center">
<img src="assets/building_specs.png" width="80%">
</p>

| Parameter | Value |
|------------|---------|
| Length | 30m |
| Width | 18m |
| Floors | 6 |
| Height | 18.3m |
| Lift | 2m x 2m |
| Staircase | 3m x 5m |

---

# 📁 Folder Structure

```bash
project_root/

├── app/
│
├── routes/
│
├── cad/
│
├── model3d/
│
├── services/
│
├── rendering/
│
├── websocket/
│
├── static/
│
├── templates/
│
└── main.py
```

---

# ⚙️ Installation

```bash
git clone https://github.com/darshan/autocad-building-generator.git

cd autocad-building-generator

pip install -r requirements.txt

uvicorn app.main:app --reload
```

---

# 🌍 Access Application

```bash
http://localhost:8000
```

---

# 📦 Outputs Generated

<p align="center">
<img src="assets/output_files.png" width="90%">
</p>

```text
building.dxf

building.obj

building.stl

building.glb

floorplan.png

elevation.png

section.png

metadata.json

project_report.pdf

download_project.zip
```

---

# 🛣 Future Enhancements

✅ AI Room Detection

✅ BIM Generation

✅ IFC Export

✅ Structural Analysis

✅ Cloud Deployment

✅ AutoCAD Plugin

✅ Interactive 3D Viewer

---

# 👨‍💻 Developer

## Darshan

Python Developer | AutoCAD Automation Enthusiast | 3D Building Modelling Learner

Focused on creating real-world engineering automation systems using Python, CAD Technologies, BIM Workflows, Computer Vision and Full Stack Development.

---

# ⭐ Support

If you found this project useful, consider giving it a star ⭐ on GitHub.

<p align="center">
<img src="assets/footer_building.png" width="100%">
</p>
