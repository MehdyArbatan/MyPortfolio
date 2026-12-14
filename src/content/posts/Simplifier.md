---
author: Mehdi Akbarzadeh
pubDatetime: 2026-12-14T15:00:00Z
title: "AI-Assisted 3D Model Simplifier for AutoCAD Plant 3D (Heavy DWG to Light Block)"
postSlug: ai-model-simplifier-plant3d
featured: true
draft: false
tags:
  - Software Solutions
  - AutoCAD Plant 3D
  - C#
  - AI
  - MCP
description: A C# plugin and MCP server for AutoCAD Plant 3D that lets an AI agent replace heavy equipment DWG models with a light block of simple solids, keeping exact nozzle positions, the equipment envelope and the original coordinates.
---

## 1. The Problem
In piping design, we constantly receive 3D models from other departments (mechanical, structural, vendors) to design the piping around them. These models are built for fabrication or detailed visualization, so they carry thousands of details a piping designer never needs: bolts, internal parts, small fittings and complex surfaces. Loaded into AutoCAD Plant 3D, they inflate the drawing size and can make the model heavy and slow.

The normal fix is manual: either delete the unnecessary details one by one, or remodel the equipment with basic geometry. Both are repetitive, time-consuming and easy to get wrong, and the result must still keep what piping needs: **exact nozzle locations, the rough overall geometry and a clear obstruction envelope**.

## 2. The Logic Flow
I built a tool, **Simplifier**, in which an AI agent does the judgment work and plain code does the exact geometry work:
- **Plant 3D Plugin (C# / .NET):** Runs inside AutoCAD Plant 3D, reads the real geometry of the heavy model, captures views of it, and builds and deletes the light block.
- **MCP Server (C# / .NET):** Exposes these functions as tools through the Model Context Protocol, so an AI agent can call them. The plugin and server communicate through a named pipe.
- **AI Agent (Claude):** Looks at the captured views and the geometry data, identifies what each part is (casing, motor, base frame, nozzle, small detail), and decides what to keep, simplify or drop.
- **Nozzle Hints:** I mark each nozzle with a circle on a dedicated layer as a hint only. The exact nozzle position, direction and size always come from the model's own geometry.
- **Fixed Shape Library:** The light block is built only from simple solids (box, cylinder, cone, sphere, extruded polygon and rectangular frustum), with no boolean operations.
- **Adjustable Detail:** A minimum feature size (50 mm in my setup) and a level of detail control what is kept. Hidden internals are removed.
- **Human Review, Then Delivery:** First, the light block is created inside the original drawing at the same coordinates, so I can check it against the original. Only after my approval is a new, purged DWG delivered at the same coordinates. The original file is never modified.

## 3. The Result
On the fan unit shown in the video, the file size dropped from about 22 MB to about 200 KB, with the nozzles preserved and the block sitting exactly over the original model. The tool also reports what it simplified and how accurate it estimates the result to be, which makes the review fast.

The tool has been tested on 10 sample models, and the results were satisfactory on every one. It currently works with DWG files only. On this particular sample, rotating the original model was not noticeably laggy, so the gain here is mainly file size; on a super-heavy model I tested, the light block also removed the rotation lag. Every result is still reviewed by me before use; the tool is deliberately not fully automatic.

Planned next steps are detail rules driven by a 3D modeling specification, a form inside Plant 3D for choosing options, and support for other input formats.

## 4. Video Demonstration
The recording is sped up 8x.

<iframe 
  width="100%" 
  height="400" 
  src="https://www.youtube.com/embed/8ks5m4hwj1U" 
  title="YouTube video player" 
  frameborder="0" 
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
  allowfullscreen>
</iframe>
