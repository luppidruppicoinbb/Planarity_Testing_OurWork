### Key Highlights
*   **Dual-Algorithm Engine**:
    *   ⚡ **Left-Right Planarity Test (O(n))**: Industry-standard algorithm (via NetworkX) for instant results.
    *   🛠️ **Kuratowski Search (O(E·N))**: A custom implementation that finds specific $K_5$ or $K_{3,3}$ subdivisions to "prove" non-planarity.
*   **Interactive Proofs**:
    *   **Planar**: Physics-based force-directed layout that untangles the graph before your eyes.
    *   **Non-Planar**: Smooth animations that isolate the conflict subgraph, snapping it to its canonical form.
*   **Seamless Workflow**: Integrated **Graph Editor** allows you to draw, modify, and re-test graphs instantly.

---

## 📖 Usage Guide

1.  **Upload or Draw**: Drag & drop a file or use the Editor to create a graph.
2.  **Select Algorithm**: Choose between "Left-Right" (Fast) or "Kuratowski Search" (Educational).
3.  **Analyze**: The tool processes the graph.
    *   **If Planar**: Enjoy the physics simulation.
    *   **If Non-Planar**: Click "Play Animation" to see the proof.
4.  **Iterate**: Use the **Reload Analysis** button to re-run tests or jump back to the Editor to fix the graph.

---

## 🤝 Contributing
This project is based on the code from MamboJiang/Planarity-Testing, licensed under the MIT License.
