# Building an AI-Powered MQTT IDS: From GNS3 Simulation to Machine Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/canoztas/CMP625-ComputerNetworks-MQTTIDS/blob/main/CiCIOT.ipynb)

A comprehensive research project exploring the limitations of flow-based Intrusion Detection Systems (IDS) for MQTT networks. This project demonstrates that traditional network-layer features are insufficient for detecting application-layer integrity attacks, particularly the novel "retained message poisoning" attack.

## 📋 Table of Contents

- [The Problem](#the-problem-mqtt-is-everywhere-and-its-vulnerable)
- [Project Overview](#project-overview)
- [Network Topology](#network-topology)
- [Attack Scenarios](#attack-scenarios)
- [Key Findings](#key-findings)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Results](#results)
- [Future Work](#future-work)
- [References](#references)

## The Problem: MQTT is Everywhere, and It's Vulnerable

MQTT (Message Queuing Telemetry Transport) is the backbone of modern IoT. Your smart home devices, industrial sensors, and countless IoT applications rely on MQTT for lightweight, efficient communication. However, **MQTT is insecure by default**.

Most MQTT deployments:
- Send credentials in plaintext
- Allow anonymous connections
- Have zero encryption
- Are prime targets for attackers

Traditional IDS solutions rely on flow-based features—packet counts, duration, byte statistics. But what happens when the attack isn't about volume? What if the malice is hidden in the payload itself?

## Project Overview

This project builds a realistic attack environment using **GNS3**—a network emulator that runs real operating systems and actual software, not just simulations. We capture real attack traffic, extract flow-based features, and train machine learning models to detect various attack patterns.

### Research Question

Can flow-based IDS features effectively detect application-layer integrity attacks in MQTT networks?

### Answer

**No.** Flow-based features excel at detecting network-layer attacks (DoS, brute force) but are blind to application-layer semantic attacks like retained message poisoning.

## Network Topology

The GNS3 network simulation includes:

- **MQTT Broker** (Mosquitto on Alpine Linux)
- **Two benign clients** publishing sensor data
- **One attacker node** for launching attacks
- **Switch and router** for realistic network behavior

The beauty of GNS3 is that it runs real Alpine Linux VMs with actual Mosquitto broker software. This means the attacks exploit real vulnerabilities, not abstracted models.

## Attack Scenarios

We captured four distinct traffic patterns:

1. **Benign Traffic**: Normal sensor data publishing every 7-10 seconds
2. **DoS Attack**: TCP SYN flood targeting port 1883
3. **Brute Force**: Dictionary attack on MQTT authentication
4. **Poison Attack**: A novel "retained message poisoning" attack

### The Retained Message Poisoning Attack

The poison attack is particularly interesting. MQTT has a `RETAIN` flag that tells the broker to store the last message for a topic. When a new client subscribes, they immediately get this retained message. An attacker can exploit this by publishing a malicious payload with `retain=True`, and the broker itself becomes the persistent attack vector.

**Example Poison Payload:**
```python
poison_payload = {
    "device_id": "ATTACKER-SPOOF",
    "temperature_c": -100.0,  # Anomaly
    "pressure_hpa": 0
}

client.publish(target_topic, json.dumps(poison_payload), retain=True)
```

## Key Findings

### Model Performance

We trained two models: **XGBoost** (tree-based ensemble) and **LSTM** (sequential neural network).

#### XGBoost Results
- **Accuracy**: 86.20%
- **Weighted F1-Score**: 86.06%
- ✅ Excellent at detecting DoS and Brute Force attacks
- ❌ Confused 6,712 benign samples as Poison
- ❌ Misclassified 3,564 Poison samples as Benign

#### LSTM Results
- **Accuracy**: 85.31%
- **Weighted F1-Score**: 85.15%
- ✅ Similar performance to XGBoost
- ❌ Confused 9,101 benign samples as Poison

### Critical Discovery

Two completely different architectures (tree-based vs. sequential) failed in the identical way. This isn't a model problem—it's a **feature problem**.

**Flow-based features are insufficient for application-layer attacks** because:

- They can't see payload content (temperature values, device IDs)
- They can't detect semantic anomalies (negative temperatures, zero pressure)
- They can't understand message context (retained flags, topic structure)

Both benign and poison attacks look identical from a flow perspective: same packet size, same duration, same protocol.

## Installation

### Prerequisites

- Python 3.8+
- GNS3 (for network simulation)
- Wireshark/tshark (for packet capture)
- Jupyter Notebook

### Setup

1. **Clone the repository:**
```bash
git clone https://github.com/canoztas/CMP625-ComputerNetworks-MQTTIDS.git
cd CMP625-ComputerNetworks-MQTTIDS
```

2. **Install Python dependencies:**
```bash
pip install -r requirements.txt
```

3. **Install tshark (for feature extraction):**
```bash
# Ubuntu/Debian
sudo apt-get install -y tshark

# macOS
brew install wireshark

# Windows
# Download from https://www.wireshark.org/download.html
```

## Usage

### 1. GNS3 Network Setup

1. **Node Selection**: Use Alpine Linux (v3.18) template via QEMU
2. **Topology**: Connect Server, Clients, and Attacker through a Switch to a Router
3. **NAT Configuration**: Add NAT1 cloud node for internet access (package installation)

### 2. Traffic Capture

Use Wireshark or `tshark` to capture traffic on the broker interface:

```bash
tshark -i eth0 -w mqtt_benign.pcapng
```

### 3. Feature Extraction

Extract flow-based features from packet captures using the `ciciot_pcap2csv` tool:

```bash
python ciciot_pcap2csv/ciciot_pcap2csv.py mqtt_benign.pcapng --out mqtt_benign.csv --label Benign --window 1
python ciciot_pcap2csv/ciciot_pcap2csv.py attack_dos.pcapng --out dos.csv --label DoS --window 1
python ciciot_pcap2csv/ciciot_pcap2csv.py attack_bruteforce.pcapng --out bruteforce.csv --label BruteForce --window 1
python ciciot_pcap2csv/ciciot_pcap2csv.py attack_poison.pcapng --out poison.csv --label Poison --window 1
```

### 4. Model Training

Open the Jupyter notebook and follow the cells:

```bash
jupyter notebook CiCIOT.ipynb
```

The notebook includes:
- Data preprocessing and balancing (SMOTE, RandomUnderSampler)
- Feature engineering (47 statistical features per flow)
- Model training (XGBoost and LSTM)
- Evaluation metrics and confusion matrices

### 5. Benign Traffic Generation

**Client 1 Example:**
```python
import paho.mqtt.client as mqtt
import json
import random
import time

client = mqtt.Client()
client.connect("192.168.1.10", 1883, 60)

while True:
    payload = {
        "device_id": "ZONE1-MULTI-001",
        "temperature_c": round(random.uniform(25, 30), 2),
        "humidity_percent": round(random.uniform(40, 50), 2)
    }
    client.publish("building/zone1/sensors", json.dumps(payload))
    time.sleep(10)
```

## Project Structure

```
CMP625-ComputerNetworks-MQTTIDS/
│
├── CiCIOT.ipynb              # Main analysis notebook
├── ciciot_pcap2csv/          # Feature extraction tool
│   ├── ciciot_pcap2csv.py    # Main extraction script
│   └── requirements.txt      # Python dependencies
├── gns3/                     # GNS3 project files (if available)
│   └── topology.gns3
├── scripts/                  # Attack and traffic generation scripts
│   ├── benign_client.py      # Benign traffic generator
│   ├── dos_attack.py         # DoS attack script
│   ├── bruteforce_attack.py  # Brute force attack script
│   └── poison_attack.py      # Retained message poisoning
├── data/                     # Dataset (if included)
│   ├── mqtt_benign.pcapng
│   ├── attack_dos.pcapng
│   ├── attack_bruteforce.pcapng
│   └── attack_poison.pcapng
└── README.md                 # This file
```

## Results

### Dataset Statistics

- **Initial Dataset**: Heavily imbalanced (DoS dominated)
- **After Balancing**: 400,000 samples (100,000 per class)
- **Train/Test Split**: 80/20
- **Features**: 47 flow-based statistical features

### Model Comparison

| Model | Accuracy | Weighted F1-Score | DoS Detection | Brute Force Detection | Poison Detection |
|-------|----------|-------------------|---------------|----------------------|------------------|
| XGBoost | 86.20% | 86.06% | ✅ Excellent | ✅ Excellent | ❌ Poor |
| LSTM | 85.31% | 85.15% | ✅ Excellent | ✅ Excellent | ❌ Poor |

### Why Flow-Based IDS Fails

Flow-based features operate at the wrong layer of abstraction. They see:
- ✅ Packet counts (both benign and poison look the same)
- ✅ Duration (both are short-lived connections)
- ✅ Byte statistics (similar payload sizes)
- ✅ Protocol flags (both use standard MQTT packets)

What they **can't** see:
- ❌ Payload content (temperature values, device IDs)
- ❌ Semantic anomalies (negative temperatures, zero pressure)
- ❌ Message context (retained flags, topic structure)

## Future Work

1. **Deep Packet Inspection (DPI)**: Implement payload content analysis
2. **Behavioral Analysis**: Track message patterns over time
3. **Protocol State Tracking**: Monitor MQTT session state and retained messages
4. **Hybrid Approach**: Combine flow-based and content-based detection
5. **Real-time Detection**: Deploy as a live IDS system
6. **Additional Attack Vectors**: Explore more MQTT-specific attacks

## What This Means for IoT Security

This research reveals a fundamental limitation in current IDS approaches. Flow-based detection works great for network-layer attacks, but it's **blind to application-layer integrity attacks**.

To properly defend MQTT networks, we need:

1. **Deep Packet Inspection (DPI)**: Actually inspect payload content
2. **Stateful Behavioral Analysis**: Track message patterns and anomalies
3. **Protocol-Aware Detection**: Understand MQTT semantics, not just TCP/IP

**The takeaway?** Don't rely solely on flow-based detection for IoT security. You need protocol-aware, content-inspecting systems to catch the subtle attacks that flow analysis misses.

## References

- **Blog Post**: [Building an AI-Powered MQTT IDS: From GNS3 Simulation to Machine Learning](https://canoztas.github.io/posts/mqtt-ids-gns3/)
- **GNS3**: [Network Emulator](https://www.gns3.com/)
- **Mosquitto**: [MQTT Broker](https://mosquitto.org/)
- **MQTT Protocol**: [OASIS MQTT Specification](https://mqtt.org/)

## License

This project is part of academic research. Please cite appropriately if you use this work.

## Contributing

Security research is only as strong as its reproducibility. Feel free to:
- Reproduce the experiments
- Extend the attack scenarios
- Improve the detection methods
- Critique and provide feedback

## Author

**Can Öztaş**

- Blog: [canoztas.github.io](https://canoztas.github.io)
- GitHub: [@canoztas](https://github.com/canoztas)

---

**Repository**: [CMP625-ComputerNetworks-MQTTIDS](https://github.com/canoztas/CMP625-ComputerNetworks-MQTTIDS)

**Notebook**: [CiCIOT.ipynb](CiCIOT.ipynb)

