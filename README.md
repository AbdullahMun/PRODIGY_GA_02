# PRODIGY_GA_02

## Task-02: Image Generation with Pre-trained Models

This task is part of the Generative AI Internship at Prodigy InfoTech.

### Objective

Utilize a pre-trained generative model such as Stable Diffusion to create images from text prompts.

### Technologies Used

- Python
- Google Colab
- PyTorch
- Hugging Face Diffusers
- Hugging Face Transformers
- Hugging Face Accelerate
- Stable Diffusion

### Task Description

In this task, a pre-trained Stable Diffusion model is used to generate images based on natural-language text prompts. Different prompts are provided to the model to demonstrate text-to-image generation.

The practical also demonstrates the use of negative prompts to guide the model away from unwanted visual characteristics.

### Implementation Steps

1. Install the required libraries.
2. Import the required libraries.
3. Load the pre-trained Stable Diffusion model.
4. Create text prompts.
5. Generate images from the prompts.
6. Save the generated images.
7. Generate images using different prompts.
8. Compare the generated outputs.
9. Use a negative prompt to control unwanted characteristics.
10. Save the generated results.


### Example Prompts

- A peaceful mountain landscape with a lake, snowy peaks, and soft morning light.
- A futuristic city at night with neon lights, flying cars, and skyscrapers.
- A cute golden retriever sitting in a beautiful flower garden.

### Results

The model successfully generated images from the provided text prompts. Different prompts produced different visual outputs corresponding to their descriptions.

### Repository Structure

Task 2/
│
├── PRODIGY_GA_Task02.ipynb
├── Task02_Report.docx
├── README.md
├── requirements.txt
│
└── outputs/
    ├── generated_image_01.png
    ├── generated_image_2.png
    ├── generated_image_3.png
    └── generated_image_4.png
    └── generated_image_negative_prompt
