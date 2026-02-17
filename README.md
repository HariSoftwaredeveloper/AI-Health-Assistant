# 🩺 AI Health Assistant - Multi-Agent Medical Case Analyzer

A sophisticated multi-agent AI system that simulates specialist medical consultations for comprehensive case analysis. This tool uses parallel processing to run multiple medical AI agents simultaneously, providing multidisciplinary insights on patient cases.

## 🚀 Features

- **Multi-Agent Architecture**: Simultaneous consultation with Cardiologist, Psychologist, and Pulmonologist AI agents
- **Parallel Processing**: Efficient concurrent execution using ThreadPoolExecutor
- **Comprehensive Analysis**: Each specialist provides domain-specific assessments and recommendations
- **Intelligent Synthesis**: Chief Medical Officer agent synthesizes all findings into a cohesive consensus
- **Interactive Web Interface**: Built with Streamlit for user-friendly interaction
- **Azure OpenAI Integration**: Leverages Microsoft Azure's powerful GPT models

## 🏗️ Architecture

```
AI Health Assistant/
├── main.py              # Streamlit web application
├── src/
│   ├── agents.py        # Multi-agent system implementation
│   └── config.py        # Azure OpenAI configuration
├── requirements.txt     # Python dependencies
├── .env                # Environment variables (not included)
└── README.md           # This file
```

## 🤖 AI Agents

### 1. Cardiologist Agent ❤️
- **Focus**: Detects cardiac issues such as arrhythmias or structural abnormalities
- **Output**: Assessment with specific cardiac recommendations (tests, monitoring)

### 2. Psychologist Agent 🧠
- **Focus**: Identifies psychological conditions (panic disorder, anxiety, stress-related issues)
- **Output**: Assessment with psychological recommendations (therapy, stress management)

### 3. Pulmonologist Agent 🫁
- **Focus**: Assesses respiratory causes for symptoms (asthma, breathing disorders)
- **Output**: Assessment with pulmonary recommendations (lung function tests, exercises)

### 4. Chief Medical Officer Agent 📋
- **Focus**: Synthesizes findings from all specialists
- **Output**: Comprehensive consensus with three possible health issues and final conclusion

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8 or higher
- Azure OpenAI service access
- Git

### Step 1: Clone the Repository
```bash
git clone https://github.com/yourusername/ai-health-assistant.git
cd ai-health-assistant
```

### Step 2: Create Virtual Environment
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables
Create a `.env` file in the root directory with your Azure OpenAI credentials:

```env
AZURE_OPENAI_API_KEY=your_azure_openai_api_key
AZURE_OPENAI_ENDPOINT=https://your-resource-name.openai.azure.com/
AZURE_OPENAI_API_VERSION=2023-12-01-preview
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4o
```

## 🚀 Running the Application

### Method 1: Direct Execution
```bash
streamlit run main.py
```

### Method 2: Using Python
```bash
python main.py
```

The application will open in your default web browser at `http://localhost:8501`

## 📖 Usage

1. **Enter Patient Report**: Input detailed medical case information including symptoms, history, and any test results
2. **Run Analysis**: Click "🔍 Run Multi-Agent Analysis" to start the parallel agent processing
3. **View Results**: 
   - See individual specialist consultations in separate columns
   - Review the final multidisciplinary consensus at the bottom
4. **Interpret Findings**: Use the comprehensive analysis for educational or research purposes

## 🔧 Technical Details

### Parallel Processing
The system uses `concurrent.futures.ThreadPoolExecutor` to run all three specialist agents simultaneously, significantly reducing analysis time compared to sequential processing.

### Azure OpenAI Integration
- Uses Azure OpenAI's GPT-4 model for medical reasoning
- Temperature set to 0.7 for balanced creativity and reliability
- Structured prompts ensure consistent, domain-specific responses

### Error Handling
- Graceful error handling for API failures
- User-friendly error messages in the web interface
- Fallback responses for service interruptions

## ⚠️ Important Disclaimer

**This tool is for research and educational purposes only. Not for clinical use.**

- Do not use for actual medical diagnosis or treatment decisions
- Always consult qualified healthcare professionals for medical concerns
- The AI agents are simulations and not substitutes for human medical expertise
- Results should be used as educational tools to understand multidisciplinary medical approaches

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Areas for Enhancement
- Adding more specialist agents (Neurologist, Endocrinologist, etc.)
- Integration with electronic health records (EHR) systems
- Enhanced visualization of medical data
- Multi-language support
- Mobile application development

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Microsoft Azure for providing the OpenAI service
- Streamlit team for the excellent web application framework
- The medical community for inspiration in creating educational tools

## 📞 Support

If you encounter any issues or have questions, please:
1. Check the [Issues](https://github.com/yourusername/ai-health-assistant/issues) page
2. Create a new issue with detailed information
3. Include error messages and system specifications

---

**Built with ❤️ for medical education and research**
