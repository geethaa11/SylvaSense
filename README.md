# 🌳 SylvaSense
### Evidence-Backed Forest Intelligence & Monitoring

**SylvaSense** is a geospatial intelligence platform designed for large-scale forest analysis, tree enumeration, biomass estimation, and forest-change monitoring using multi-sensor satellite data.

The platform integrates optical, radar, and elevation-based observations to derive meaningful forest insights while emphasizing traceability, spatial evidence, and responsible interpretation of remotely sensed data.

> **Core principle: Evidence Before Alert.**

---

## 🌍 Overview

Monitoring forest ecosystems at scale presents several challenges, including dense vegetation, cloud interference, variations in terrain, and limitations in relying on a single satellite data source.

SylvaSense addresses these challenges through a multi-sensor approach that combines satellite observations and geospatial analysis to support more comprehensive forest assessment.

Rather than treating individual satellite observations as definitive ground truth, the platform focuses on combining available evidence, communicating uncertainty, and distinguishing between detected tree crowns and actual tree stems.

## 🎯 Key Objectives

- **Tree Enumeration:** Identify and estimate individual tree crowns from remotely sensed imagery.
- **Biomass Estimation:** Support forest biomass assessment using relevant geospatial and vegetation indicators.
- **Forest Change Monitoring:** Identify potential changes in forest cover and vegetation conditions over time.
- **Multi-Sensor Integration:** Combine complementary observations from optical, radar, and elevation datasets.
- **Evidence-Based Reporting:** Present spatial results with supporting observations and uncertainty considerations.

## 🛰️ Data Sources

SylvaSense uses multiple Earth observation datasets to improve the depth and reliability of forest analysis.

| Data Source | Application |
|---|---|
| Sentinel-2 | Optical imagery and vegetation analysis |
| Landsat | Multispectral observations and temporal monitoring |
| Sentinel-1 SAR | Radar-based observations and cloud-independent information |
| LiDAR | Structural and elevation-related forest information |

The integration of these sources helps address the limitations of relying exclusively on optical imagery.

## ⚙️ Core Capabilities

### 1. Tree Crown Detection & Enumeration
- Identify individual tree crowns from satellite imagery.
- Generate spatial representations of detected crowns.
- Support forest-level tree enumeration.
- Distinguish crown detections from verified stem counts.

### 2. Biomass Estimation
- Use remotely sensed vegetation and structural indicators.
- Support spatial biomass assessment.
- Communicate estimates with appropriate uncertainty rather than presenting them as exact measurements.

### 3. Forest Change Analysis
- Examine forest conditions across different observation periods.
- Identify potential changes in vegetation and forest cover.
- Support evidence-based monitoring and assessment.

### 4. Multi-Sensor Geospatial Analysis
- Integrate optical, radar, and elevation-based observations.
- Use complementary sensor information to improve analytical coverage.
- Provide a more comprehensive perspective on forest conditions.

### 5. Spatial Visualization
- Display geographic areas of interest.
- Visualize analysis outputs through an interactive mapping interface.
- Support spatial exploration of forest observations and results.

## 🧠 Methodological Approach

SylvaSense follows an evidence-oriented analytical workflow.

```text
Satellite Data Acquisition
          |
          v
  Multi-Sensor Integration
          |
          v
  Geospatial Preprocessing
          |
          v
   Forest Feature Analysis
          |
          v
 Tree Enumeration & Biomass
       Assessment
          |
          v
   Forest Change Analysis
          |
          v
 Evidence-Based Visualization
          |
          v
     Forest Insights
```

The approach emphasizes:

- **Sensor Complementarity:** Different satellite sources contribute different types of information.
- **Spatial Consistency:** Analysis outputs retain their geographic context.
- **Uncertainty Awareness:** Estimates are interpreted within the limitations of their input data.
- **Responsible Detection:** Detected crowns are not automatically treated as individual verified stems.
- **Evidence Before Alert:** Potential forest changes should be supported by observations rather than unsupported predictions.

## 🏗️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| Build Tool | Vite |
| Mapping & Visualization | Leaflet, React Leaflet |
| Interactive Spatial Tools | Leaflet Draw, Leaflet Geoman |
| Backend | Python, FastAPI |
| Geospatial Processing | Remote-sensing and geospatial data workflows |
| Deployment | Vercel, Render |
| Version Control | Git, GitHub |

## 📁 Project Structure

```text
SylvaSense/
│
├── backend/
│   ├── main.py
│   └── ...
│
├── public/
│   └── ...
│
├── src/
│   ├── components/
│   ├── ...
│   └── ...
│
├── index.html
├── package.json
├── render.yaml
├── vite.config.js
└── README.md
```

The backend and frontend are maintained as separate application components within the repository.

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- Python 3.10 or later
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/geethaa11/SylvaSense.git
cd SylvaSense
```

### 2. Set Up the Frontend

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

### 3. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment:

```bash
py -m venv venv
```

On Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install the backend dependencies using the repository's requirements file:

```bash
pip install -r requirements.txt
```

Start the FastAPI server from the project root:

```bash
py -m uvicorn backend.main:app --port 8001
```

The backend API should be accessible at:

```text
http://localhost:8001
```

### 4. Production Build

From the frontend project root:

```bash
npm run build
```

## 🔬 Important Considerations

SylvaSense is designed around responsible interpretation of remote-sensing outputs.

- Satellite-derived crown detections should not be interpreted as verified individual stem counts.
- Biomass values are estimates and depend on the quality and suitability of input data and estimation methods.
- Optical imagery may be affected by cloud cover and atmospheric conditions.
- Radar and LiDAR observations provide complementary information but have their own limitations.
- Potential forest-change alerts require supporting evidence and appropriate validation.

## 🌐 Live Demo

Explore the deployed application:

**[SylvaSense – Live Platform](https://sylva-sense-gilt.vercel.app/)**

## 📌 Project Status

SylvaSense is an ongoing geospatial and environmental monitoring project. Its development focuses on integrating multi-sensor Earth observation data with spatial analysis and evidence-backed forest intelligence.

---

<p align="center">
  <b>🌱 SylvaSense</b>
  <br/>
  <i>Turning Earth observation data into evidence-backed forest intelligence.</i>
</p>
