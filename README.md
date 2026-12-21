# Hi, I'm Arsheen Khadeeja 👋

**M.Tech in Data Science**| **B.Tech in Electrical & Electronics Engineering**  
Building **Edge AI**, **Deep Learning**, **Embedded / IoT Systems**, and **Data Analytics** solutions.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-arsheen--khadeeja-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arsheen-khadeeja)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-Arsheen--Khadeeja-00CCBB?style=flat&logo=researchgate&logoColor=white)](https://www.researchgate.net/profile/Arsheen-Khadeeja)
[![Email](https://img.shields.io/badge/Email-arsheenkhadeeja.work%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:arsheenkhadeeja.work@gmail.com)

---

## Featured Projects

### 1. [Adaptive Early-Exit INT8 CNN for Real-Time Industrial Fault Detection](https://github.com/arsheenkhadeeja/adaptive-int8-dnn-edge-fault-detection)
*M.Tech Project*
- Designed a 3-stage CNN with two confidence-based early exits for 10-class bearing fault classification (CWRU dataset): **99.13% test accuracy**, with **69.42%** of inputs exiting early to save compute.
- Applied **INT8 quantization** via TensorFlow Lite, shrinking model size by **68.17%** (`402.06 KB` → `127.98 KB`).
- Deployed and benchmarked on **Raspberry Pi 4**: **1.208 ms** mean latency (~39% lower than Float32 at `1.993 ms` and ~24% lower than full INT8 at `1.586 ms`).
- **Stack:** Python, TensorFlow/Keras, TensorFlow Lite, Raspberry Pi 4

### 2. [DataPulse – Intelligent Data Quality & Anomaly Monitoring Platform](https://github.com/arsheenkhadeeja/DataPulse)
*Nightshift Hackathon Project*
- Built an agent-based data-engineering pipeline that ingests transaction data, detects quality issues and anomalies, investigates root causes, repairs or quarantines records, and validates the output through a **7-stage orchestrated workflow**.
- Processed **10,200 records**: flagged **507 missing customer IDs**, **200 duplicate transaction IDs** and schema drift, and detected outliers with **Z-score (292)** and **IQR (656)** methods plus **PSI** distribution-drift monitoring.
- Developed specialised **Data Quality, Repair and Validation agents** that repaired **9,500 records** and quarantined **700** for review, passing **8/8 automated validation checks** including record conservation.
- Delivered a **Streamlit dashboard** with execution history and machine-readable JSON reports. The full pipeline runs in **~7.7 s**.
-  **Stack:** Python, SQL, DuckDB, Pandas, NumPy, PyArrow, Streamlit, Multi-Agent Workflows

### 3. [Power Quality Disturbance Detection and Classification Using Deep Learning](https://github.com/arsheenkhadeeja/PQD-Detection-DeepLearning)
*Research Paper*
- Built an end-to-end Python signal-processing pipeline generating **1,500 synthetic signals** across 5 disturbance classes with Gaussian noise (`~10 dB SNR`), transformed into **STFT spectrograms** for CNN classification.
- Achieved **95%–98% accuracy**, outperforming published Decision Tree, SVM, and ELM benchmarks (~88%–93%).
- Demonstrated live microphone-based inference at **< 50 ms latency** on a CPU-only laptop.
- **Stack:** Python, TensorFlow, scikit-learn, STFT, Signal Processing

### 4. [IoT-Based Reptile Risk Management System for Farmers](https://github.com/arsheenkhadeeja/iot-reptile-risk-management)
*Published Research — [IJSRED, Vol. 8, Issue 2 (Mar–Apr 2025)](https://www.researchgate.net/profile/Arsheen-Khadeeja)*
- Engineered an off-grid multi-sensor detection system (**PIR, camera, thermal, acoustic**) on **Raspberry Pi 4** running a **TensorFlow Lite** snake-detection model with buzzer/LED alerts and mobile notifications via **ESP8266 Wi-Fi**.
- Developed **C++ firmware** for an **Arduino Nano** body-temperature module (`MLX90614` infrared sensor) flagging unsafe readings to the Pi over **GPIO**.
- Integrated solar panel charging with battery backup for field operation.
- **Stack:** Python, C++, OpenCV, TensorFlow Lite, Raspberry Pi 4, Arduino Nano, ESP8266

### 5. [Sales and Profit Analysis of Superstore Data Using Power BI](https://github.com/arsheenkhadeeja/superstore-sales-profit-powerbi)
*Case Study, Mtech*
- Analyzed a 21-column retail orders dataset (`2.30M` Total Sales, `286.40K` Total Profit, `12.47%` Profit Margin) using **Power Query** and **Excel**.
- Built an interactive **Power BI** dashboard with KPI cards, slicers, regional maps, yearly line trends, column charts, treemaps, and donut charts.
- Surfaced key findings: Technology leads sales (`0.84M`) & profit (`0.15M`); East & West regions outperform South; Chairs and Tables show high sales but low profit due to heavy discounting; Consumer leads segment revenue.
- **Stack:** Power BI, Power Query, DAX, Microsoft Excel

---

## Technical Skills

- **Languages & Data:** Python, SQL, Pandas, NumPy, PyArrow, DuckDB
- **ML, Deep Learning & Edge AI:** TensorFlow, Keras, TensorFlow Lite, INT8 Quantization, Early-Exit Networks, CNN, scikit-learn, OpenCV, STFT Feature Extraction, Model Evaluation & Optimization
- **Data Quality & Feature Engineering:** Data Validation, Anomaly Detection (Z-score, IQR, PSI Drift), Multi-Agent Workflows, Synthetic Data Generation
- **Analytics & Visualization:** Power BI (DAX, Power Query, Dashboards, KPIs), Streamlit, Microsoft Excel
- **Cloud & Deployment:** TensorFlow Lite, Raspberry Pi 4 Edge Deployment, AWS

---

## Publication
- **Reptile Risk Management for Farmers**
  *IJSRED, Vol. 8, Issue 2, Mar–Apr 2025, pp. 1025–1031*
  Built a multi-sensor Raspberry Pi 4 alert system with an on-device TensorFlow Lite snake-detection model.
  [Paper](https://doi.org/10.5281/zenodo.15226419)

-  **Two Stage AC-DC Converter for Speed Control of a DC Motor**
  *IJARESM, Vol. 12, Issue 10, October 2024*
  Designed a two-stage AC-DC converter (diode bridge rectifier + DC-DC buck converter) with PWM-based feedback control to regulate DC motor speed.
  [Paper](https://www.ijaresm.com/two-stage-ac-dc-converter-for-speed-control-of-a-dc-motor)

