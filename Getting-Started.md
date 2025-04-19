# ⚙️ Installation

1. first of all you need a package installer the [Brew](https://brew.sh)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
2. Clone the repository and its dependencies
   ```bash
   git clone https://github.com/Novarior/Ekzeckt.git
   brew install https://github.com/nlohmann/json
   brew install https://github.com/SFML/SFML
   cd Ekzeckt
   ```

3. Configure the project using CMake:
   ```bash
   mkdir build && cd build
   cmake .. -DCMAKE_BUILD_TYPE=Release
   ```

4. Build the project:
   ```bash
   cmake --build .
   ```

5. Run the executable (adjust the path if needed):
   ```bash
   ./Ekzeckt
   ```
   ---
# 🚀 First Run
1. After building the project, go to the `build` directory, you will see the built application there
2. When you first run the application, it will ask for access to the "Documents" directive, as well as access to read the keyboard
3. Enjoy the game!
---

If you encounter any problems, please refer to the [Troubleshooting](Troubleshooting) section.
For more information about the game mechanics, check the [Documentation](Documentation) section.

---
[← Back to Home](Home)
- 🔄 Last updated: [April 2025]