# Modular-MLOps-Pipeline
This project showcases a complete MLOps pipeline with data collection, preprocessing, model development, and evaluation, built using a modular and robust structure for better readability, reusability, and reliability.


# 🚀 Project Overview
This project showcases a machine learning pipeline built with a focus on MLOps best practices. The primary goal is to create a robust and scalable pipeline that can be easily maintained and improved over time. It  walks through the process of converting the initial code into a modular format and adding exception handling to each function.


 #  ✨ Features
Modular Code Architecture
The project emphasizes a modular code architecture, breaking down the entire machine learning pipeline into distinct, independent functions and modules. This approach offers significant advantages:

Readability: Each function has a single, well-defined purpose, making the codebase easier to understand and follow. For instance, load_params , load_data , split_data, and save_data  are clearly separated functions within the data collection module.

Reusability: Functions can be reused across different parts of the project or in other projects without modification, promoting efficient development.

Maintainability: Changes or updates to one part of the pipeline are isolated, reducing the risk of unintended side effects in other parts of the code. This is particularly evident when the video shows converting each module (data collection, preprocessing, model building, and evaluation) step-by-step.

Scalability: The modular design allows for easier expansion and integration of new features or pipeline stages.

Type Hinting: The code extensively uses type hinting (e.g., file_path: str, returns -> pd.DataFrame) to provide better clarity on expected input and output types for each function. This aids in code comprehension and helps catch potential type-related errors early in development.

Robust Exception Handling
To ensure the reliability and stability of the pipeline, robust exception handling is implemented throughout the codebase. This involves wrapping critical operations within try and except blocks:

Graceful Error Recovery: When unexpected errors occur during execution (e.g., file not found, invalid data format), the program can catch these exceptions and handle them gracefully, preventing the entire pipeline from crashing.

Specific and General Exception Handling: The project demonstrates both specific exception handling (e.g., ValueError for data splitting) and general exception handling (Exception as e) to cover a wide range of potential issues.

Informative Error Messages: Custom error messages are raised with details about the specific function and cause of the error (e.g., "Error loading parameters from file path"), making it easier to diagnose and debug problems. This ensures a more professional and user-friendly experience when the pipeline encounters issues.

#  🔧 Getting Started
Prerequisites
Python 3.x

DVC

Required Python packages (e.g., pandas, scikit-learn, PyYAML, pickle)



Installation
Clone the repository:
git clone https://github.com/RsSubhamMohanty/Modular-MLOps-Pipeline.git
Install the required packages:
pip install -r requirements.txt
Initialize DVC:
dvc init
Usage
To run the pipeline, use the following command:
dvc repro
This will execute all the stages of the pipeline in the correct order.

To visualize the pipeline, use the following command:

dvc dag
#  🤝 Contributing
Contributions are welcome! Please feel free to submit a pull request or open an issue if you find a bug or have a suggestion for improvement.
