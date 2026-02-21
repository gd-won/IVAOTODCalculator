# IVAO TOD Calculator

This is a simple web-based Top of Descent (TOD) calculator made for IVAO ATC use.

The tool fetches live pilot data from the IVAO tracker and calculates an estimated TOD distance based on the aircraft’s current altitude and a selected target flight level. It is intended to give controllers a quick reference when monitoring descent planning or sequencing arrival traffic.

Users can choose between different calculation methods:

- **3:1 Rule**  
  Distance (NM) = (Altitude difference / 1000) × 3  

- **Ground speed–based calculation**  
  Distance (NM) = Altitude difference (ft) ÷ (Ground Speed ÷ 2)

The tool is designed for simulation purposes only.

This project was developed with the assistance of GPT-based AI tools for code generation and refinement.

Built with plain HTML and JavaScript, and deployable via GitHub Pages.