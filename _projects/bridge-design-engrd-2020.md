---
layout: project
title: Bridge Design
description: Truss Design Project for ENGRD 2020
featured: true   # change to true to always show this project on your home page
image: /assets/images/cover.png
imagealt: FBD of the bridge no background
---

# **Project Information** 
This design project was completed in response to a prompt provided by ENGRD 2020. The goal is to build a lightweight pedestrian bridge across a narrow gorge in the Ithaca community. The bridge must support pedestrians safely while minimizing the amount of material used in construction, as well as satisfying the following conditions: 

1. The minimum factor of safety is 2.0
2. The maximum allowable vertical deflection is 25mm.
3. The bridge must support a uniformly distributed pedestrian load equivalent to a 30kN vertical load.
4. The loading must be transferred symmetrically to the two longitudinal trusses.
5. The self-weight of the truss members must be considered in the final design verification.
6. The design must be rigid, symmetrical about the centerline of the bridge, and constructed from straight members connected by idealized pin joints.

The given parameters are as follows:
- Bridge span is 12m
- Bridge width is 2.0m
- Truss height is between 2.0 to 3.0m
- Support conditions are pin and roller
- Structural configuration is a planar, pin-jointed truss


# **Initial Proposal** 
Following some research, an initial truss design was proposed and a lightweight material chosen. The necessary information was gathered and a plan constructed to determine the minimum area necessary to meet the design requirements. Minimizing area was a priority as this minimizes weight which contributes to minimizing the amount of material used in construction, as instructed. 

![Design choices and analysis plan]({{ "/assets/images/initial_proposal.png" | relative_url }})

The initial bridge design is composed of two simple, identical trusses, one on each side of the bridge span. The plan for determining the minimum area relied on calculating the minimum area necessary to uphold the factor of safety condition as well as the minimum area necessary to uphold the deflection condition. Next, the areas were compared and the larger of the two were used to determine the inner and outer radii of the cross section. 

Most calculations were completed under the assumption that the load is evenly split between the two identical trusses. Therefore, the 30kN load was reduced to a 15kN load for the following calculations. 

# **Full FBD** 
This diagram shows the full free-body diagram of the truss under a 15kN load. A design choice was made to consider the entire 3.0m height for the truss. A decision was made to use 11 truss members as a balance between stability and weight. Additional truss members can make a bridge more stable, but it also adds weight, and the goal is to minimize material used. 

![Full free-body diagram of one truss]({{ "/assets/images/full_fbd.png" | relative_url }})

To analyze the internal forces of each truss member using the method of joints, the uniformly distributed load must be converted to equivalent loads at the joints. 

![Distributed load split into equivalent joint loads]({{ "/assets/images/distributed_load.png" | relative_url }})

First the total load carried by the truss was computed, then divided evenly among the three horizontal members. Then, the joints on each side of the member carries half the weight, with each joint carrying the sum of its members’ contributions. 

## **Step 1: Internal Loads due to Applied Load (15kN)**
The first analysis of the truss was computed using only the applied load and ignored the self-weight of the members. 

![Exploded FBD for the applied load]({{ "/assets/images/exploded_fbd_applied_load.png" | relative_url }})

The exploded FBD was used with the method of joints to calculate the internal force in each member. 

![Method of joints calculations for the applied load]({{ "/assets/images/calculations_applied_load.png" | relative_url }})

As the design is symmetric, the internal forces of the members on the left side are the same as their corresponding members on the right side. 

## **Step 2: Internal Loads due to Self-Weight**
The self-weight of the truss members was then calculated. This computation is important because the weight depends on the cross-sectional area of the beam. 

![Self-weight of horizontal and diagonal members]({{ "/assets/images/intro_self_weight.png" | relative_url }})

Since the weight depends on the volume of the beam, the length of each beam must also be calculated. The length of the horizontal and diagonal members are different. The density of the chosen material, Ti-6Al-4V, is 4730 kg/m^3 according to the appendix of the textbook.

Similar to how the 15kN load was distributed previously, the self weight of the members is divided among the joints the member is connected to. The forces are straight downwards on both the horizontal and diagonal members due to gravity. 

An FBD can then be constructed using the self weights, in terms of A, the cross-sectional area of the member. For simplicity, it is assumed that all members have the same cross-sectional area.

![Exploded FBD for self-weight]({{ "/assets/images/exploded_fbd_self_weight.png" | relative_url }})

The exploded FBD was used with the method of joints to calculate the internal force in each member. 

![Method of joints calculations for self-weight]({{ "/assets/images/calculations_self_weight.png" | relative_url }})

As the design is symmetric, the internal forces of the members on the left side are the same as their corresponding members on the right side. 

Then, the total internal force of each truss member can be computed as a function of the area by summing the force due to the applied load and the self weight. 

![Total member forces as a function of area]({{ "/assets/images/calculations_total_weight.png" | relative_url }})

## **Step 3: Minimum Area by Stress**
Using the given factor of safety of 2 and the value for yield stress provided in the textbook of 830 MPa, the maximum allowable stress can be computed. Then for each beam, the minimum area can be determined using the constitutive equation. 

![Minimum area from the stress requirement]({{ "/assets/images/area_stress.png" | relative_url }})

Using this method, the largest area computed was 1.61 x 10^-5 m^2, which is the minimum area due to stress considerations.

## **Step 4: Minimum Area by Deflection**
The analysis of the minimum area by deflection uses the unit-load method for truss deflection. This method finds truss joint deflections by comparing internal member forces against a virtual unit load applied at the target joint. It multiplies the force from the real loads and members loads by the member length and divides it by the modulus of elasticity and cross-sectional area, then sums the results for each member. In this case, since an assumption is made to consider all of the truss members with the same cross-sectional area, the equation can be simplified. 

![Unit-load method setup]({{ "/assets/images/intro_area_deflection.png" | relative_url }})

Since the proposed bridge is supported at the ends, the maximum deflection occurs in the middle of the bridge. Therefore, the unit load was applied at joint E, which is in the middle of the bridge.

![Exploded FBD for the unit load at joint E]({{ "/assets/images/exploded_fbd_unit_load.png" | relative_url }})

The exploded FBD was used with the method of joints to calculate the internal force in each member. 

![Method of joints calculations for the unit load]({{ "/assets/images/calculations_unit_load.png" | relative_url }})

As the design is symmetric, the internal forces of the members on the left side are the same as their corresponding members on the right side. 

Then, the minimum area to keep the deflection below the required value of 25mm can be computed using the formula for the unit load method. 

![Minimum area from the deflection requirement]({{ "/assets/images/calculations_area_deflection.png" | relative_url }})

The minimum area computed was 4.306 x 10^-5 m^2. This value is larger than the minimum area computed when considering the maximum allowable stress. This number is then taken to be the minimum area. 

## **Step 5: Choosing Cross-Sectional Radii** 
After doing some research on typical titanium beam proportions, it was determined that a thickness of 2mm is appropriate for a length of 4m. 

![Choosing inner and outer radii]({{ "/assets/images/radii.png" | relative_url }})

Calculations showed that the inner radius of the cross-section is 2.5mm, and the outer radius is 4.5mm. 

## **Step 6: Verification**
The final step was to verify that the proposed dimensions fit the given conditions. The minimum factor of safety and deflection constraint were both verified. 

![Verification of stress, deflection, and total mass]({{ "/assets/images/verification.png" | relative_url }})

Additionally, the total mass of the structure was computed. A value of 17.3kg was obtained, which is quite light and fairly reasonable for a small bridge.

# **Comparison of Design Iterations**
In the proposed bridge design, a cross-section with a hollow tube geometry was presented. However, another design consisted of a solid tube instead, with the same cross-sectional area. This design was ultimately discarded as the hollow tube structure was superior under both bending and buckling conditions, while carrying the same weight. 

Since the cross-sectional area was the same, both the solid rod and hollow tube provide identical values for axial stress, deflection, mass, and factor of safety. The difference in geometry becomes apparent when computing I, the second moment of area. This value is used in computations for bending and buckling. In both cases, a larger I provides better stability. A hollow tube can support more compression before buckling. This geometry also makes the beam more resistant to bending. 

# **Final Summary**
Material Chosen: Titanium 6Al-4V
- Titanium was chosen because it is very light while still being strong, so it provides a high factor of safety against yield, as the area ended up being determined by deflection. In reality, titanium is resistant to corrosion and weather, which is good for an outdoor bridge in Ithaca. 

Cross-Section Geometry: Hollow Tube
Inner Radius = 2.5mm
Outer Radius = 4.5mm
Bridge Height = 3.0m
Truss Design
![Final truss design]({{ "/assets/images/final_truss_design.png" | relative_url }}){: .inline-image-r style="width: 300px"}

