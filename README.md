# ⚔️ UE5 Traps Asset Pack

A complete, production-ready **trap system asset pack** for Unreal Engine 5.7, featuring fully animated Blueprints, high-quality meshes, particle effects, materials, and sound effects — all wired up and ready to drop into any project.

![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.7-black?style=for-the-badge&logo=unrealengine)
![Blueprint](https://img.shields.io/badge/Blueprint-Ready-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-Personal%20Use-green?style=for-the-badge)

---

## 🎮 Included Traps

| Blueprint | Description |
|-----------|-------------|
| `BP_SawBladeFloorTrap` | Rotating saw blade that emerges from the floor |
| `BP_SpikeFloorTrap` | Retractable spike floor trap with timing control |
| `BP_SpiningLogTrap` | Spinning log obstacle with collision damage |
| `BP_SpiningLogTrapLarge` | Larger variant of the spinning log trap |
| `BP_SpinnigBladeTrap` | Fast-spinning blade hazard |
| `BP_SpinningFireTrap` | Rotating flamethrower with particle FX |
| `BP_SwingingAxeTrap` | Pendulum-style swinging axe trap |
| `BP_ParentTrap` | Base parent class — extend to create custom traps |

---

## 📁 Project Structure

```
Traps/
├── Blueprints/          # All trap Blueprint actors
├── DemoContent/         # Playable demo level & third-person character
│   └── ThirdPersonCharacter/
│       ├── Animations/  # Locomotion animation set
│       ├── Character/   # Mannequin mesh, skeleton, textures
│       └── DemoHUD/     # Health overlay HUD widget
├── FX/
│   ├── Materials/       # Fire & VFX materials + material functions
│   ├── Particles/       # Flamethrower particle systems (Cascade)
│   ├── Textures/        # SubUV fire & explosion textures
│   └── VectorFields/    # Vector field assets for particle simulation
├── Levels/              # TrapsDemoLevel.umap — ready to play
├── Materials/           # PBR materials per trap type
│   ├── Axe/
│   ├── Blade/
│   ├── Hammer/
│   ├── Mace/
│   ├── SawBlade/
│   ├── SpikeLog/
│   └── Spikes/
├── Meshes/              # Static meshes for all trap components
└── Sounds/              # Sound cues per trap type
    ├── Attenuation/
    ├── BladeSpikes/
    ├── Flamethrower/
    ├── SawBlade/
    ├── SpinningBlades/
    └── SwingingBlades/
```

---

## 🚀 Getting Started

### Requirements
- **Unreal Engine 5.7** (or compatible version)
- No C++ required — fully Blueprint-based

### Installation

1. **Copy the `Traps` folder** into your project's `Content/` directory:
   ```
   YourProject/Content/Traps/
   ```
2. **Open your project** in UE5.7 — the assets will appear in the Content Browser under `Traps/`.
3. **Open the demo level** at `Traps/Levels/TrapsDemoLevel` to see all traps in action.
4. **Drag & drop** any `BP_*` Blueprint from `Traps/Blueprints/` into your own level.

---

## 🛠️ Customization

All traps inherit from `BP_ParentTrap`, making it easy to:
- Adjust **damage**, **speed**, and **timing** via exposed Blueprint variables
- Override **activation triggers** (overlap, timer, line trace)
- Swap **meshes and materials** without breaking logic

---

## 🎵 Sound Design

Each trap has a dedicated **Sound Cue** with spatial attenuation configured via `TrapsAttenuation`:

| Trap | Cue |
|------|-----|
| Blade Spikes | `Spikes_Cue` |
| Flamethrower | `FlamethrowerSFX_Cue` |
| Saw Blade | `SawBlade_Cue` |
| Spinning Blades | `SpinningBladeLoop_Cue` |
| Swinging Blades | `SwingBlades_Cue` |

---

## 🔥 FX Highlights

- **Flamethrower**: Cascade particle system with SubUV fire textures, heat distortion, and looping/end variants (`P_Flamethrower_1400`, `P_Flamethrower_1400_End`)
- **Material Functions**: Reusable MF nodes for camera distance fade, emissive modulation, and view-angle fade
- **Vector Fields**: Vortex vector field for swirling particle behavior

---

## 📸 Demo Level

Open `Traps/Levels/TrapsDemoLevel.umap` to explore all traps in a pre-built arena with:
- Third-person playable character
- Health HUD overlay
- All traps placed and activated

---

## 📄 License

This asset pack is intended for **personal and educational use**.
If you use it in a commercial project, please credit the original asset author.

---

*Built with ❤️ for Unreal Engine 5.7*
