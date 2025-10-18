# AI-Content-Generation-Summarization
# AI Content Generation &amp; Summarization Tool  This project is a Jupyter Notebook that provides a simple interactive UI for performing two key AI tasks: 1.  **Text Summarization:** Condenses a long piece of text into a concise summary. 2.  **Text Generation:** Generates a block of text based on a starting prompt.
The tool uses pre-trained models from the Hugging Face `transformers` library and creates an easy-to-use interface with `ipywidgets`.

## Features

* **Interactive UI:** No complex scripts to run. All interactions happen through text boxes and buttons directly within the Jupyter Notebook.
* **Summarization:** Uses the `t5-small` model to create summaries.
* **Content Generation:** Uses the `gpt2` model to generate creative and coherent text from a prompt.

## Technologies Used

* Python
* Jupyter Notebook
* Hugging Face `transformers`
* PyTorch
* `ipywidgets`

### Models

* **Summarization:** `t5-small`
* **Text Generation:** `gpt2`

## Installation

To get this project running on your local machine, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    cd your-repository-name
    ```

2.  **Create a virtual environment (Recommended):**
    ```bash
    # For Windows
    python -m venv venv
    venv\Scripts\activate

    # For macOS/Linux
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install the required libraries:**
    This project requires `transformers`, `torch`, and `ipywidgets`. You can install them using pip:
    ```bash
    pip install transformers ipywidgets torch
    ```
    *(These installation commands are also included at the top of the notebook)*.

## How to Use

1.  **Start Jupyter Notebook:**
    Run the following command in your terminal from the project directory:
    ```bash
    jupyter notebook
    ```

2.  **Open the Notebook:**
    Click on the `AI_Content_Generation_&_Summarization.ipynb` file in the Jupyter interface.

3.  **Run All Cells:**
    In the notebook menu, click **Cell > Run All**.

4.  **Interact with the UI:**
    Scroll to the bottom of the notebook to find the two interactive tools.

    * **For Summarization:**
        1.  Paste your text into the "AI Content Summarizer" text area.
        2.  Click the "Summarize" button.
        3.  The summary will appear in the output box below it.

    * **For Content Generation:**
        1.  Type your starting prompt (e.g., "Once upon a time, in a land far away...") into the "AI Content Generator" text box.
        2.  Click the "Generate Content" button.
        3.  The generated text will appear in the output box below it.
