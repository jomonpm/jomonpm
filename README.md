# Jomon

**M.Eng. Artificial Intelligence for Smart Sensors and Actuators** — Deggendorf Institute of Technology (THD), Germany 🇩🇪

I work on the software side of perception systems: getting sensor data, vision models and robotics middleware to behave like one system instead of three. Most of what's here is coursework, thesis work, and things I built because reading about a technique wasn't enough to actually understand it.

```
sensors  ──►  perception  ──►  fusion  ──►  decision
             CV / DL models   multi-sensor   ROS 2
```

### What I'm working on

- **Multi-sensor fusion** — associating detections from unsynchronised sensors into single tracked objects
- **Local LLMs** — running models on my own hardware (Ollama, LangChain) instead of behind someone's API
- **Computer vision** — segmentation, scene detection, and reading the real world off camera frames
- **ROS 2 + Docker** — reproducible robot workspaces that survive being handed to someone else

### Selected projects

| Project | What it does |
| --- | --- |
| **[text_summarization_LLM](https://github.com/jomonpm/text_summarization_LLM)** | Local summarization with Mistral via Ollama. Implements `stuff`, `map_reduce` (with recursive collapse) and `refine` as hand-written LCEL chains, plus a `--compare` mode that benchmarks all three on the same chunks. |
| **[sentics_clustering](https://github.com/jomonpm/sentics_clustering)** | Multi-sensor object fusion over unframed detection streams — no two sensors ever share a timestamp, so the fusion has to associate across time as well as space. Standard library only, with unit tests. |
| **[AI-based-ad-implant-in-videos](https://github.com/jomonpm/AI-based-ad-implant-in-videos)** | Splits video into scenes, classifies each as static or zooming, and finds surfaces where an advertisement can be placed convincingly. OpenCV. |
| **[Unet_aws_training](https://github.com/jomonpm/Unet_aws_training)** | U-Net semantic segmentation written from scratch in Keras and trained on AWS — Dice loss for imbalanced masks, pure-TensorFlow Dice/IoU metrics, and a serialisable custom resize layer so the model actually reloads at inference time. |
| **[Analogue-display-recognition-system](https://github.com/jomonpm/Analogue-display-recognition-system)** | Reads analogue gauges from a camera feed using the TensorFlow Object Detection API — turning dials that were never meant to be digital into numbers. |
| **[ros-2023-thd](https://github.com/jomonpm/ros-2023-thd)** | Dockerised ROS workspace used for the robotics course at THD. |

### Tools I reach for

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![ROS](https://img.shields.io/badge/ROS-22314E?style=flat&logo=ros&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

<!--
  ── FILL THESE IN ─────────────────────────────────────────────────────────
  Uncomment the block below once you've replaced the placeholders. I left it
  hidden rather than publish contact details you hadn't asked me to publish.

### Get in touch

- LinkedIn: https://linkedin.com/in/YOUR-HANDLE
- Email: your.address@example.com
- Currently looking for: <working student / thesis / graduate roles in perception & robotics, from MONTH YEAR>

  ──────────────────────────────────────────────────────────────────────────
-->
