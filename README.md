## Prototype Development for Image Generation Using the Stable Diffusion Model and Gradio Framework

### AIM:
To design and deploy a prototype application for image generation utilizing the Stable Diffusion model, integrated with the Gradio UI framework for interactive user engagement and evaluation.

### PROBLEM STATEMENT:
Manual image creation requires drawing and designing skills and takes time. This project develops an AI-based application that generates images from text prompts using Pollinations AI (FLUX) and Gradio.

### DESIGN STEPS:

#### STEP 1:
Import the required libraries (Gradio, Requests, PIL, and BytesIO) and configure the Pollinations AI API key for authentication.

#### STEP 2:
Create a generate_image() function to send the user's text prompt to the Pollinations AI API using the FLUX model. Receive the generated image and convert it into a PIL image.

#### STEP 3:
Create a Gradio interface with a text input and image output component. Connect the generation function and launch the application using demo.launch().

### PROGRAM:
```python
# Name : Tamilarasan R
# Register No : 212225040459

import gradio as gr
import requests
from PIL import Image
from io import BytesIO

API_KEY = "***************"

def generate_image(prompt):

    url = "https://gen.pollinations.ai/image/" + requests.utils.quote(prompt)

    response = requests.get(
        url,
        params={"model": "flux"},
        headers={"Authorization": f"Bearer {API_KEY}"},
        timeout=120
    )

    response.raise_for_status()

    image = Image.open(BytesIO(response.content))
    return image

demo = gr.Interface(
    fn=generate_image,
    inputs=gr.Textbox(label="Enter your prompt"),
    outputs=gr.Image(label="Generated Image"),
    title="AI Image Generator",
    description="Generate images using Pollinations AI"
)

demo.launch()
```
### OUTPUT:
<img width="911" height="618" alt="exp7-gen" src="https://github.com/user-attachments/assets/7c264ce9-d4ca-4b2a-9909-07197c1aeda1" />

### RESULT:
Thus, an interactive AI image generation application using Pollinations AI (FLUX) and Gradio was successfully developed and implemented.
