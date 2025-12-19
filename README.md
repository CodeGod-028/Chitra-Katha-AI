

# 🌸 Chitra-Katha-AI (Miyazaki-inspired AI Art)

**Studio Ghibli के जादू को AI के ज़रिए एक नई पहचान।** Welcome to **Ghibli-Ghar**! This project is a tribute to the legendary Hayao Miyazaki. I've used various **Stable Diffusion XL (SDXL)** pipelines to turn simple prompts into whimsical, Ghibli-style masterpieces.

---

## 📂 Project Structure (प्रोजेक्ट की संरचना)
This repository contains the following experimental notebooks, each using a different approach to generate art:

1.  **`T2I_SDXL_Lora.ipynb`** ⭐ **[BEST METHOD]**: This is the top-performing notebook. It provides the perfect balance of **high accuracy** to the Ghibli style and **fast generation speed**.
2.  **`T2I_SDXL_Lightning_GhibliLora.ipynb`**: High-speed generation using Lightning weights for ultra-fast results.
3.  **`T2I_SDXL.ipynb`**: Standard generation using the base SDXL 1.0 model.
4.  **`SDXL_Lightning_LoRa_only.ipynb`**: Focused on the SDXL-Lightning architecture.
5.  **`T2I_GD.ipynb`**: Implementation using Google DeepMind/Generative AI approaches.
6.  **`ghibli_prompts_50.csv`**: The curated dataset of 50 prompts used for testing.

---

## 🎨 Why `T2I_SDXL_Lora` is the Winner?
After testing all models, the **SDXL + LoRA** method stood out because:
* **Accuracy:** It captures the specific watercolor texture and "Miyazaki lighting" better than any other model.
* **Speed:** It generates high-quality images much faster than the standard base model.
* **Consistency:** Every prompt from the `ghibli_prompts_50.csv` dataset resulted in a beautiful, usable image.

---

## 🖼️ Generation Gallery
| Prompt Sample | Output Image |
| :--- | :--- |
| **"A tiny dragon..."** | ![Sample](outputs/story_image_ghibli_01.png) |
| **"A magical fox..."** | ![Sample](outputs/story_image_ghibli_06.png) |
| **"Robot fishing..."** | ![Sample](outputs/story_image_ghibli_09.png) |

---

## 📊 Dataset Overview
The project is driven by a custom CSV containing 50 prompts. These prompts explore:
* **Whimsical Creatures:** Forest spirits, dust bunnies, and friendly monsters.
* **Dreamy Landscapes:** Floating islands and hidden treehouses.
* **Indian Soul:** Exploring how these prompts feel through a "Desi" lens of imagination.

---
*Made with ❤️ in India. This project is for educational and creative purposes.*
