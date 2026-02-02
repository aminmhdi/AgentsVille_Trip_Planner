# AgentsVille Trip Planner

## Overview

The AgentsVille Trip Planner is an AI-powered travel planning system designed to create personalized, high-quality itineraries for trips to the fictional city of AgentsVille. This project demonstrates advanced Large Language Model (LLM) reasoning techniques, including Role-Based Prompting, Chain-of-Thought Reasoning, ReAct Prompting, and Feedback Loops. It simulates external API calls for weather and activity data, processes user preferences, and iteratively refines travel plans using AI agents.

The project is implemented as a Jupyter Notebook (`project_starter.ipynb`) that guides users through building and evaluating AI travel agents. It uses Pydantic for data validation, OpenAI's API for LLM interactions, and various tools for itinerary refinement.

## Features

- **Vacation Details Definition**: Structured input using Pydantic models for travelers, destinations, dates, and budgets.
- **Weather and Activity Simulation**: Mock API calls to retrieve weather forecasts and available activities for the trip dates.
- **ItineraryAgent**: An AI agent that generates initial day-by-day itineraries based on user preferences, weather compatibility, and budget constraints.
- **Evaluation System**: Comprehensive evaluation functions to assess itinerary quality, including date matching, cost accuracy, activity validity, interest alignment, weather compatibility, and budget adherence.
- **Tool-Based Refinement**: Implements a ReAct-based ItineraryRevisionAgent that uses tools (calculator, activity fetcher, evaluator, final answer) to iteratively improve the itinerary based on feedback.
- **Feedback Incorporation**: Ensures at least one activity per day and incorporates traveler feedback for personalized adjustments.
- **Narrative Summary**: Generates a fun, engaging trip narrative as a final output.

## Installation

### Prerequisites

- Python 3.8 or higher
- Jupyter Notebook or JupyterLab
- An OpenAI API key (for Vocareum or OpenAI endpoints)

### Setup

1. Clone or download the repository to your local machine.

2. Install the required Python packages:

   ```bash
   pip install -q json-repair==0.47.1 numexpr==2.11.0 openai==1.74.0 pandas==2.3.0 pydantic==2.11.7 python-dotenv==1.1.0
   ```

3. Set up your OpenAI API key:
   - For Vocareum: Update the `api_key` in the notebook with your Vocareum API key.
   - For OpenAI: Set the `OPENAI_API_KEY` environment variable or update the client initialization.

4. Open the `project_starter.ipynb` notebook in Jupyter and run the cells sequentially.

## Usage

1. **Define Vacation Details**: Fill in the `VACATION_INFO_DICT` with traveler information, destination, dates, and budget.

2. **Review Data**: Run cells to fetch and display weather and activity data for the trip dates.

3. **Generate Initial Itinerary**: Use the `ItineraryAgent` to create a baseline travel plan.

4. **Evaluate Itinerary**: Run evaluation functions to check for issues like cost overruns, invalid activities, or weather incompatibilities.

5. **Refine with Revision Agent**: Employ the `ItineraryRevisionAgent` in a ReAct loop to iteratively improve the plan using tools and feedback.

6. **Final Narrative**: Generate a fun trip summary.

The notebook is self-contained and includes all necessary code, prompts, and evaluations.

## Project Structure

- `project_starter.ipynb`: Main Jupyter Notebook containing the project implementation, step-by-step guide, and all code.
- `project_lib.py`: Utility module with helper functions, classes (e.g., `ChatAgent`, `Interest` enum), and mock API functions.
- `README.md`: This file, providing project documentation.

## Dependencies

- `json-repair==0.47.1`: For repairing malformed JSON responses.
- `numexpr==2.11.0`: For safe mathematical expression evaluation.
- `openai==1.74.0`: For interacting with OpenAI's API.
- `pandas==2.3.0`: For data manipulation and display.
- `pydantic==2.11.7`: For data validation and modeling.
- `python-dotenv==1.1.0`: For environment variable management (optional).

## Contributing

Contributions are welcome! Please fork the repository, make your changes, and submit a pull request. Ensure that any new features include appropriate tests and documentation.

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Acknowledgments

- Built as part of an AI course project demonstrating LLM reasoning techniques.
- Uses mock data for weather and activities to simulate real-world APIs.
- Inspired by advanced AI agent architectures for practical applications.
