# Project 1 – Niagara From Zero

## 🖼️ Preview

![Niagara From Zero](Media/1.gif)

## 🧱 Features

**Niagara Emitter Built From Scratch**

- Completely empty Niagara Emitter created with no templates  
- Sprite Renderer manually added to understand render responsibility  
- Clear separation between emitter logic and visual output  

**Emitter Lifecycle Control**

- Emitter State configured to **Self** lifecycle mode  
- Infinite looping enabled to keep the emitter running continuously  
- Core understanding of emitter-level execution and timing  

**Particle Spawn Initialization**

- Initialize Particle module added to define particle data at birth  
- Custom color applied to verify data flow  
- Uniform sprite sizing used to maintain proportional visuals  
- Large sprite size set intentionally for clarity during learning  

**Particle Update Over Time**

- Scale Color module added in Particle Update  
- RGB scaling used to demonstrate color intensity changes  
- Alpha driven by **Float from Curve** to fade particles over lifetime  
- Demonstrates continuous per-frame particle data modification  

**Niagara System Integration**

- Niagara System created from the custom emitter  
- System placed directly into the level  
- Confirms correct interaction between system and emitter layers  

## 🚀 Result

A fully functional Niagara effect built from a completely empty starting point.  
This project establishes a clear mental model for how emitters, systems, renderers, and modules interact, forming a strong foundation for working with templates, marketplace assets, and more advanced Niagara effects.

--- 

# Project 2 – Projectile Kill Cam

## 🖼️ Preview

![Projectile Kill Cam](Media/2.gif)

## 🧱 Features

**Camera Switching Logic**

- Set View Target with Blend used to switch from player camera to projectile  
- Get Player Controller (Index 0) connected as Target  
- Spawned projectile reference used as New View Target  
- Blend Time set to 0.3 for responsive transition  
- Blend Function set to VTBlend Ease In Out  
- Blend Exp set to 2.0 for balanced easing  
- Lock Outgoing disabled for smooth camera motion  

**Projectile Camera Setup**

- Spring Arm added as child of Sphere component  
- Camera attached to Spring Arm  
- Target Arm Length set to 150  
- Socket Offset Z set to 45  
- Camera positioned slightly behind and above projectile for cinematic tracking  

**Execution Flow**

- SpawnActor BP_FirstPersonProjectile  
- Set View Target with Blend  
- Play Sound at Location  
- Clean Blueprint chain to maintain predictable camera transitions  

**Return on Impact**

- Projectile impact triggers view transition back to First Person character  
- Smooth blend restores original player camera  
- System supports rapid fire but can be expanded to prevent overlapping transitions  

## 🚀 Result

A clean projectile kill cam system that dynamically follows the fired projectile mid-flight and blends back to the player on impact, creating a cinematic and responsive shooting experience fully built in Blueprints. 

# Chaos Vehicle Steering Wheel Animation

## 🖼️ Preview

![Steering Wheel Animation](Media/3.gif)

## 🧱 Features

**Asset Setup**

- Vehicle Variety Pack Vol. 2 imported from Fab
- SUV Chaos vehicle selected for modification
- Clean development level created for isolated testing
- Chaos Vehicles plugin verified and active

**Enhanced Input Configuration**

- SUV Blueprint refactored to use Enhanced Input system
- Steering axis mapped through MoveRight input action
- Steering value promoted to `SteeringInputRaw`
- Steering input routed to both vehicle physics and animation logic

**Interior Camera Setup**

- Spring Arm repositioned for driver seat perspective  
  - Location X: 0  
  - Location Y: -30  
  - Location Z: 130  
  - Target Arm Length: 5  
- First-person view configured for clear steering wheel visibility

**Animation Blueprint Integration**

- Vehicle reference cached using `Try Get Pawn Owner`
- Cast stored as `SUV_Ref`
- Validated Get used during animation updates
- `SteeringInputRaw` read each frame and stored locally in Anim Blueprint

**Steering Wheel Bone Animation**

- `Transform (Modify) Bone` node added in Anim Graph
- Steering wheel bone selected for rotation
- Rotation Mode set to **Add to Existing**
- Rotation Space set to **Bone Space**
- Steering input multiplied to control rotation intensity
- Rotation applied on Yaw axis
- Node executed after Wheel Controller for proper pose order

---

## 🚀 Result

The steering wheel rotates smoothly and responsively based on Chaos Vehicle steering input, creating a clean and production-ready interior animation system driven entirely by gameplay input.