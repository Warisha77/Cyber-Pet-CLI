# Ubuntu Desktop Companion: Cyber-Pet-CLI Widget

An interactive, responsive terminal companion that transforms raw hardware state abstractions into context-aware ASCII art frames. Employs low-level kernel parsing via `/proc/stat` to scale system state metrics in real-time.

## How It Works
The engine constantly audits your processor's execution cycles and adapts its mood:
* **Sleeping State (`<30%` load):** Machine is idle; processor cooling cycles are optimized.
* **Happy State (`30% - 75%` load):** Balanced processing workloads.
* **Stressed State (`>75%` load):** Critical system utilization detected.

## Installation & Launch
```bash
git clone [https://github.com/Warisha77/Cyber-Pet-CLI.git](https://github.com/Warisha77/Cyber-Pet-CLI.git)
cd Cyber-Pet-CLI
./bin/cyberpet
 
## Global Installation (optional)

By default, you have to navigate to the project directory to run the script. To run your companion from **anywhere** in your Ubuntu terminal without changing directories, create a symbolic link (symlink) to your system's local binaries:

```bash
sudo ln -s ~/Projects/Cyber-Pet-CLI/bin/cyberpet /usr/local/bin/cyberpet
