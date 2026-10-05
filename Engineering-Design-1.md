Team 09: Automated Photogrammetry System Requirements Wiki
Project Overview

• System Type: High-Precision 3D Reconstruction Hardware/Software Suite

• Development Phase: System Requirements Specification (SRS)

• Target Environment: Controlled Laboratory / Desktop Operation

Problem Definition
• Version 1:PROBLEM DEFINATION version-1: To design a photogrammetry system that capture's images and converts them into accurate 3D model while ensuring the generated models and data remain secure and confidential through passwords protection, access control and secure storage

• Version 2:PROBLEM DEFINATION version-2: To design a photogrammetry system that generates 3D model with approximately 95% accuracy and allows the generated 3D models to be edited using suitable 3D/CAD software

• Version 3:PROBLEM DEFINATION version-3: To design a photogrammetry system that converts photographs into a 3D model within a few minutes while maintaining a minimum camera to object distance of 50cm and avoiding transparent objects for proper results

🎯 Objectives

• ID 1: What is the main activity of this Model?
	• Answer: To capture photographs of the image and convert them into a 3-D model.

• ID 2: Does it fit on Table?
	• Answer: Yes, if the table is large and stable enough for the setup.

• ID 3: How will I get to know if my model is completed?
	• Answer: After the 3D image is processed completely, a sound effect will be played.

• ID 4: What level of security will I get if I am working on a confidential model?
	• Answer: The model and data can be protected using passwords, access control, and secure storage.

• ID 5: At a time how many objects can be photographed?
	• Answer: Generally, one object at a time for better accuracy.


⚙️ Functions

• ID 6: What should be done if there are shadows and reflections?
	• Answer: Using a proper angle of lights to reduce reflection and changing the camera angle if needed.

• ID 7: How long it will take to get final 3-D designed model?
	• Answer: Based on computer performance, typically a few minutes or several hours.

• ID 8: What level of accuracy can we get in generation of 3-D model?
	• Answer: Usually 95% accuracy and 5% error due to surrounding and electrical components.

• ID 9: Can we edit the model after generation of 3-D model?
	• Answer: Yes, the generated 3D model can be edited using suitable 3D/CAD software.

• ID 10: What is the estimated cost of the model? And what is its maintenance cost?
	• Answer: The cost will be announced after the model is ready.

• ID 11: What type of background you are using behind the object?
	• Answer: A plain white sheet background cloth and different colored backgrounds corresponding to object color to avoid reflection.

• ID 12: Which colored lights are used?
	• Answer: Generally, white LED lights are used.


⚠️ Constraints

• ID 13: Whether Camera has fixed position or Object?
	• Answer: Camera has a fixed position and the object is rotating on the rotatable base.

• ID 14: What is the minimum distance required between the camera and the object?
	• Answer: 50 cm from the camera, and we will be giving a position mark to keep the object.

• ID 15: Can the model withstand water, fire, spill resistant?
	• Answer: NO, it should be protected from water, fire, and spills using a suitable enclosure.

• ID 16: Can the model generate the 3d model corresponding to image capturing?
	• Answer: NO, it needs a few minutes to process the photographs into a 3-D model.

• ID 17: Is this model scanner can translucent Objects?
	• Answer: Generally yes if used good lighting and place, but transparent objects must be avoided for proper results.

• ID 18: How many camera needed to complete one 3-D model?
	• Answer: Generally one is sufficient; multiple cameras can be set up for faster and better coverage.

• ID 19: Where should be the objects to be kept before starting Process?
	• Answer: A stable, flat rotatable base is provided to keep the object.

• ID 20: Whether it is chargeable or works on power supply?
	• Answer: Only the camera is chargeable; other components need a power supply through an adapter of suitable voltage.


🔍 Detailed Architecture Analysis

Core Objectives
• Primary Functionality: To convert continuous 2D spatial frames directly into discrete 3D spatial points.
• Workspace Requirements: Demands a rigid, level, vibration-isolated surface topology to avoid calibration drift.
• Operational Feedback: Includes a mandatory audio execution flag indicating processing pipeline termination.
• Security Protocol: Implements a strict cryptographic baseline utilizing role-based access control (RBAC) and password encryption hashes for local data volumes.


System Functions
• Optical Optimization: Leverages a variable-angle luminance array paired with customizable backdrop colors to minimize high-frequency glare on highly specular materials.
• CAD Pipeline Integration: Produces standard polygon wireframes or point-cloud matrices that remain fully backward-compatible with external industrial CAD modification suites.
• Computational Cost Breakdown: Renders assets scale-independently with processing time behaving as a dynamic variable of the local GPU configuration.


Design Constraints
• Kinematic Limits: Features a fixed-axis camera layout paired with a synchronized, rotating central object platform.
• Spatial Enclosures: Enforces an absolute physical tracking distance of 50 cm indicated via clear physical registration datums.
• Hazard Safeguards: Requires external protective enclosures as the primary frame holds no native IP ratings against industrial moisture, spills, or thermal flash incidents.
• Power Distribution Topology: Uses split-rail paths where standard optical elements use local internal cells, while structural mechanics draw continuous grid power via AC/DC transformer blocks.