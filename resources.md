---
layout: default
title: "MetaOrigami Resources — Miura-ori CAD, Crease Patterns and Kresling Origami"
description: "Download Miura-ori 7×4 parametric Fusion 360 CAD, STL and OBJ geometry, DXF crease patterns; explore Kresling cylindrical origami, fold geometry and fabrication prototypes."
permalink: /resources/
---

# MetaOrigami: origami metamaterial research resources

**MetaOrigami** studies the geometric design, tessellation and digital prototyping of **origami-inspired mechanical meta-structures**. The project focuses on the **Miura-ori** pattern and explores **Kresling** cylindrical origami as a complementary geometry.

The research workflow connects local cell geometry, fold patterns, parametric CAD, tessellated structures and physical fabrication. This catalogue identifies the actual files available in the [MetaOrigami GitHub repository](https://github.com/americocunhajr/MetaOrigami).

[Project homepage](https://metaorigami.org/) · [Full research description](https://github.com/americocunhajr/MetaOrigami/blob/main/README.md) · [MIT license](https://github.com/americocunhajr/MetaOrigami/blob/main/LICENSE)

## Miura-ori: geometric design and tessellation

The **Miura-ori** geometry is based on repeating parallelogram-like facets with alternating mountain and valley folds. Its facet dimensions, fold and acute angles, and relative cell orientations control the shape of the larger tessellation.

### Geometric studies of folding angles

The [geometric study directory](https://github.com/americocunhajr/MetaOrigami/tree/main/EstudoCelulas) contains material documenting different opening angles and neighboring-facet configurations:

- [Miura-ori angular study — PDF](https://github.com/americocunhajr/MetaOrigami/blob/main/EstudoCelulas/Miuri-Ori_plan_angulos%20diferentes.pdf)
- [Miura-ori angular study — JPG](https://github.com/americocunhajr/MetaOrigami/blob/main/EstudoCelulas/Miuri-Ori_plan_angulos%20diferentes.jpg)
- [Miura-ori angular study — Adobe Illustrator source](https://github.com/americocunhajr/MetaOrigami/blob/main/EstudoCelulas/Miuri-Ori_plan_angulos_diferentes.ai)

### Parametric 7 × 4 Miura-ori CAD model

A **7 × 4 Miura-ori tessellation** was modeled in Autodesk Fusion 360. The following design files are available:

| Format | Content | Source |
|---|---|---|
| Fusion 360 (`.f3d`) | Editable CAD model | [MiuriOri_7x4.f3d](https://github.com/americocunhajr/MetaOrigami/blob/main/FusionGeometries/Modelo_3D/MiuriOri/MiuriOri_7x4.f3d) |
| STL (`.stl`) | Triangulated 3D geometry | [MiuriOri_7x4_3D_v6.stl](https://github.com/americocunhajr/MetaOrigami/blob/main/FusionGeometries/Modelo_3D/MiuriOri/MiuriOri_7x4_3D_v6.stl) |
| OBJ (`.obj`) | 3D geometry interchange | [MiuriOri_7x4.obj](https://github.com/americocunhajr/MetaOrigami/blob/main/FusionGeometries/Modelo_3D/MiuriOri/MiuriOri_7x4.obj) |

### Planar Miura-ori crease pattern

The associated 7 × 4 crease-pattern design is provided in vector and document formats:

- [MiuraOri_7x4.dxf — DXF crease pattern](https://github.com/americocunhajr/MetaOrigami/blob/main/FusionGeometries/Modelo_dxf_dwg/CreasePattern/MiuraOri/MiuraOri_7x4.dxf)
- [MiuraOri_7x4.pdf — printable crease pattern](https://github.com/americocunhajr/MetaOrigami/blob/main/FusionGeometries/Modelo_dxf_dwg/CreasePattern/MiuraOri/MiuraOri_7x4.pdf)

## Kresling cylindrical origami

**Kresling** origami consists of triangular facets arranged around a cylindrical or polygonal cross section. Its geometry couples axial contraction or expansion with relative rotation between neighboring rings. Closed designs require interdependent geometric parameters, including polygon radius, height and triangulation angles.

The current Kresling work is **exploratory**, not a validated parametric design library. The repository provides the following working designs:

- [Kresling_6gon_A_and_B_TwoInchEdgeLength.dxf](https://github.com/americocunhajr/MetaOrigami/blob/main/Kresling_6gon_A_and_B_TwoInchEdgeLength.dxf)
- [KreslingArrayCreasePattern.dxf](https://github.com/americocunhajr/MetaOrigami/blob/main/KreslingArrayCreasePattern.dxf)
- [KreslingArrayCreasePattern1.dxf](https://github.com/americocunhajr/MetaOrigami/blob/main/KreslingArrayCreasePattern1.dxf)
- [KreslingArrayCreasePattern1.studio3](https://github.com/americocunhajr/MetaOrigami/blob/main/KreslingArrayCreasePattern1.studio3)

## Digital fabrication and physical prototypes

The research explored fabrication of Miura-ori structures through **laser cutting and scoring of paper**, **laser processing of polypropylene**, and **FDM 3D printing** of individual cells and larger structures.

The prototypes were used to investigate geometric feasibility, fold realization, finite material thickness, interference, assembly and manufacturing tolerances. They are described as **geometric and fabricability prototypes**; the project does not claim measured effective constitutive properties or validated metamaterial performance.

## Miura-ori alphabet

The project describes a **Miura-inspired modular alphabet** in which the same geometric vocabulary is assembled into recognizable macroscopic shapes. The README mentions a `Miura-Ori-Alphabet.f3d` design file; however, that file was not present in the inspected public repository at the time this catalogue was prepared. No download link is provided until the source is deposited.

## Frequently asked questions

### What are Miura-ori and Kresling origami?

**Miura-ori** is a repeating folded-sheet pattern made from parallelogram-like facets. **Kresling** is a cylindrical triangulated origami architecture whose deformation couples axial motion and twist.

### Are the CAD and crease-pattern files downloadable?

Yes. The repository includes Miura-ori CAD geometry in Fusion 360, STL and OBJ formats, a planar DXF/PDF crease pattern, and Kresling DXF working files.

### Is MetaOrigami a finite-element simulation or numerical software package?

The repository primarily contains **geometry, CAD assets, crease patterns and fabrication studies**. It is not presented here as a validated finite-element solver or a material-characterization dataset.

### Who developed MetaOrigami?

The project credits **Ana Beatriz Alencar Dias** (UFRJ) and **Americo Cunha Jr** (LNCC and UERJ).

### How should this project be cited?

**A. B. A. Dias and A. Cunha Jr** (2026), *MetaOrigami: Origami-Inspired Meta-Structures, Parametric CAD and Digital Fabrication*, GitHub repository. See the [BibTeX citation](https://metaorigami.org/#citation) and [citation metadata](https://github.com/americocunhajr/MetaOrigami/blob/main/CITATION.cff).
