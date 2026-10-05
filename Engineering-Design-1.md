<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Team 09 - Photogrammetry System Requirements Wiki</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji";
            font-size: 16px;
            line-height: 1.6;
            color: #24292e;
            background-color: #ffffff;
            padding: 30px;
            max-width: 900px;
            margin: 0 auto;
        }
        h1 {
            font-size: 2em;
            padding-bottom: 0.3em;
            border-bottom: 1px solid #eaecef;
            color: #0366d6;
        }
        h2 {
            font-size: 1.5em;
            padding-bottom: 0.3em;
            border-bottom: 1px solid #eaecef;
            margin-top: 24px;
        }
        h3 {
            font-size: 1.25em;
            margin-top: 20px;
        }
        .meta-box {
            background-color: #f6f8fa;
            border: 1px solid #e1e4e8;
            border-radius: 6px;
            padding: 16px;
            margin-bottom: 24px;
        }
        .problem-definition {
            background-color: #fffbdd;
            border: 1px solid #fff5b1;
            padding: 15px;
            border-radius: 6px;
            margin-bottom: 20px;
            font-style: italic;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            margin-bottom: 20px;
        }
        th, td {
            padding: 12px;
            border: 1px solid #dfe2e5;
            text-align: left;
            vertical-align: top;
        }
        th {
            background-color: #f6f8fa;
            font-weight: 600;
        }
        tr:nth-child(even) {
            background-color: #f8f9fa;
        }
        .badge {
            display: inline-block;
            padding: 4px 8px;
            font-size: 12px;
            font-weight: 600;
            border-radius: 3px;
            color: white;
            text-align: center;
        }
        .badge-objective { background-color: #0366d6; }
        .badge-function { background-color: #d9bf2b; color: #24292e; }
        .badge-constraint { background-color: #cb2431; }
        
        .qa-section {
            margin-bottom: 30px;
            padding: 15px;
            border-left: 4px solid #0366d6;
            background-color: #fafbfc;
        }
        .qa-section.function { border-left-color: #e2c010; }
        .qa-section.constraint { border-left-color: #cb2431; }
        
        .question-text {
            font-weight: bold;
            font-size: 1.1em;
            color: #1b1f23;
            margin-bottom: 8px;
        }
        .answer-text {
            color: #444d56;
        }
    </style>
</head>
<body>

    <h1>Team Number - 09: System Specifications & Architecture Wiki</h1>

    <div class="meta-box">
        <strong>Project Designation:</strong> ED1-PD &rarr; ED2-CD &rarr; ED3-CS &rarr; ED4-PA | BOM <br>
        <strong>Document Version:</strong> 1.1
    </div>

    <h2>Problem Definition</h2>
    <div class="problem-definition">
        "To design a photogrammetry system that captures images and converts them into accurate 3D models while ensuring the generated models and data remain secure and confidential through passwords protection, access control, and secure storage."
    </div>

    <h2>Requirements Matrix & Analysis</h2>
    <p>The following detailed breakdown categorizes each engineering design criteria into <strong>Objectives</strong>, <strong>Functions</strong>, and <strong>Constraints</strong> to ensure compliance with the primary project goals.</p>

    <table>
        <thead>
            <tr>
                <th style="width: 8%;">ID</th>
                <th style="width: 42%;">Engineering / System Question</th>
                <th style="width: 35%;">Design Answer & Target Specification</th>
                <th style="width: 15%;">Category</th>
            </tr>
        </thead>
        <tbody>
            <!-- Objectives -->
            <tr>
                <td>1</td>
                <td>What is the main activity of this Model?</td>
                <td>To capture photographs of the image and convert them into 3-D model.</td>
                <td><span class="badge badge-objective">Objective</span></td>
            </tr>
            <tr>
                <td>2</td>
                <td>Does it fit on Table?</td>
                <td>Yes, if the table is large and stable enough for the setup.</td>
                <td><span class="badge badge-objective">Objective</span></td>
            </tr>
            <tr>
                <td>3</td>
                <td>How will I get to know if my model is completed?</td>
                <td>After the 3d image is processed completely a .sound effect will be played.</td>
                <td><span class="badge badge-objective">Objective</span></td>
            </tr>
            <tr>
                <td>4</td>
                <td>What level of security will I get if I am working on confidential model?</td>
                <td>The model and data can be protected using passwords, access control and secure storage.</td>
                <td><span class="badge badge-objective">Objective</span></td>
            </tr>
            <tr>
                <td>5</td>
                <td>At a time how many objects can be photographed?</td>
                <td>Generally, one object at a time for better accuracy.</td>
                <td><span class="badge badge-objective">Objective</span></td>
            </tr>
            <!-- Functions -->
            <tr>
                <td>6</td>
                <td>What should be done if there are shadows and reflection?</td>
                <td>Using proper angle of lights to reduce reflection and change camera angle if needed.</td>
                <td><span class="badge badge-function">Function</span></td>
            </tr>
            <tr>
                <td>7</td>
                <td>How long it will take to get final 3-D designed model?</td>
                <td>Based on computer performance typically few minutes or several hours.</td>
                <td><span class="badge badge-function">Function</span></td>
            </tr>
            <tr>
                <td>8</td>
                <td>What level of accuracy can we get in generation of 3-D model?</td>
                <td>Usually 95% accuracy and 5% error due to surrounding and electrical components.</td>
                <td><span class="badge badge-function">Function</span></td>
            </tr>
            <tr>
                <td>9</td>
                <td>Can we edit the model after generation of 3-D model?</td>
                <td>Yes, the generated 3D model can be edited using suitable 3D/CAD software.</td>
                <td><span class="badge badge-function">Function</span></td>
            </tr>
            <tr>
                <td>10</td>
                <td>What is the estimated cost of the model? And what is its maintenance cost?</td>
                <td>The cost will be announced after the model is ready.</td>
                <td><span class="badge badge-function">Function</span></td>
            </tr>
            <tr>
                <td>11</td>
                <td>What type of the background you are using ,behind the object?</td>
                <td>A plain White sheet background cloth And different colored background corresponding to object colour to avoid reflection.</td>
                <td><span class="badge badge-function">Function</span></td>
            </tr>
            <tr>
                <td>12</td>
                <td>Which coloured lights are used?</td>
                <td>Generally, white LED lights are used.</td>
                <td><span class="badge badge-function">Function</span></td>
            </tr>
            <!-- Constraints -->
            <tr>
                <td>13</td>
                <td>Whether Camera has fixed position or Object?</td>
                <td>Camera has fixed position and object is rotating on the rotatable base.</td>
                <td><span class="badge badge-constraint">Constraint</span></td>
            </tr>
            <tr>
                <td>14</td>
                <td>What is the minimum distance required between the camera and the object?</td>
                <td>50cm from the camera and we will be giving position mark to keep the object.</td>
                <td><span class="badge badge-constraint">Constraint</span></td>
            </tr>
            <tr>
                <td>15</td>
                <td>Can the model withstand from water fire, spill resistant?</td>
                <td>NO it should be protected from water fire and spill using suitable enclosure.</td>
                <td><span class="badge badge-constraint">Constraint</span></td>
            </tr>
            <tr>
                <td>16</td>
                <td>Can the model generate the 3d model corresponding to image capturing?</td>
                <td>NO, it needs few minutes to process the photographs to 3-D model.</td>
                <td><span class="badge badge-constraint">Constraint</span></td>
            </tr>
            <tr>
                <td>17</td>
                <td>Is this model scanner can translucent Objects?</td>
                <td>Generally yes if used good lighting and place, but transparent objects must be avoided for proper results.</td>
                <td><span class="badge badge-constraint">Constraint</span></td>
            </tr>
            <tr>
                <td>18</td>
                <td>How many camera needed to complete one 3-D model?</td>
                <td>Generally one is sufficient multiple camera can be setuped for faster and better coverage.</td>
                <td><span class="badge badge-constraint">Constraint</span></td>