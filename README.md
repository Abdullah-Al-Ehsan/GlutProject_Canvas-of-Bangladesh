<div align="center">

# 🇧🇩 Canvas of Bangladesh

**A journey across Bangladesh, drawn entirely with C++ and OpenGL (GLUT)**

![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-GLUT-5586A4?logo=opengl&logoColor=white)
![IDE](https://img.shields.io/badge/IDE-Code%3A%3ABlocks-41AD48)

</div>

## 📖 About

Canvas of Bangladesh is a 2D computer graphics project. It starts at a map of Bangladesh and takes you through animated scenes of the city, the forest and the sea port. Every shape is drawn with OpenGL primitives, with no image files or 3D models.

## 🖼️ Scenes

### 1. Map of Bangladesh

### 2. Start: Helipad and Skyline
A helicopter, buildings, roads, trees and a bright sky.


### 3. Dhaka City
Metro rail, buses, a truck, an airplane and drifting clouds.


### 4. The Sundarbans
A tiger, deer, a snake, birds and boats among the mangroves.


### 5. Sea Port
A cargo ship, a crane and stacked containers.


## 🎮 Controls

Click the active window, then press the key (lowercase) to move to the next scene.

| Key | From | Opens |
|:---:|------|-------|
| `d` | Map | Helipad and Skyline |
| `f` | Helipad and Skyline | Dhaka City |
| `g` | Dhaka City | The Sundarbans |
| `h` | The Sundarbans | Sea Port |

## 🚀 Getting Started

```bash
git clone https://github.com/Abdullah-Al-Ehsan/GlutProject_Canvas-of-Bangladesh.git
cd GlutProject_Canvas-of-Bangladesh
```

### Windows (Code::Blocks)

1. Install [Code::Blocks](https://www.codeblocks.org/) with MinGW.
2. Install [FreeGLUT](https://freeglut.sourceforge.net/) for your MinGW compiler.
3. Open `Main_Proj.cbp`. If your Code::Blocks is installed somewhere else, update the paths under **Build options**.
4. Press **F9** to build and run.

### Linux (Ubuntu / Debian)

```bash
sudo apt install g++ freeglut3-dev
g++ main.cpp -o canvas -lglut -lGL -lGLU
./canvas
```

## 📂 Project Structure

```
GlutProject_Canvas-of-Bangladesh/
├── main.cpp          # All scenes, animation and keyboard handling
├── Main_Proj.cbp     # Code::Blocks project file
├── screenshots/      # Images used in this README
└── README.md
```

## 👤 Author

**Your Name** · [@Abdullah-Al-Ehsan](https://github.com/Abdullah-Al-Ehsan)
