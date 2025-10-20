# LangGraph AI Agent with Tools and Memory# LangGraph Chatbot



An intelligent AI agent built with LangGraph that can use tools and maintain conversation memory. The agent uses Google's Gemini AI model and can fetch real-time stock prices through custom tools.A simple chatbot implementation using LangGraph and Google's Gemini AI model.



## Features## Features



- 🤖 **AI Chatbot** powered by Google Gemini 2.0 Flash- Interactive chatbot powered by Google Gemini 2.0 Flash

- 🛠️ **Tool Integration** - Custom tools for fetching stock prices- State management using LangGraph's StateGraph

- 🧠 **Conversation Memory** - Maintains context across conversations using MemorySaver- Conversation history tracking

- 📊 **State Management** - Built on LangGraph's StateGraph for robust workflow management- Command-line interface for real-time chat

- 🔄 **Conditional Routing** - Intelligent tool calling based on user queries

## Prerequisites

## Project Structure

- Python 3.8+

```- Google Gemini API key

langgraph/

├── AIAgent_with_tool_and_memory.ipynb  # Main notebook with AI agent implementation## Installation

├── .env                                 # Environment variables (API keys)

├── requirements.txt                     # Python dependencies1. Install required packages:

├── README.md                            # Project documentation```bash

└── myenv/                              # Virtual environment (not tracked in git)pip install langchain langchain-google-genai langgraph python-dotenv

``````



## Prerequisites2. Create a `.env` file in the project root:

```

- Python 3.8 or higherGEMINI_API_KEY=your_api_key_here

- Google Gemini API key```

- Git (for version control)

## Usage

## Installation

Run the Jupyter notebook `Langgraphkenkteb.ipynb` and execute the cells to:

1. **Clone the repository**

   ```bash1. Initialize the Gemini model

   git clone <your-repo-url>2. Set up the LangGraph state machine

   cd langgraph3. Start an interactive chat session

   ```

Type your messages and the bot will respond. Type `exit` or `quit` to end the conversation.

2. **Create a virtual environment**

   ```bash## Project Structure

   python -m venv myenv

   ```- `Langgraphkenkteb.ipynb` - Main notebook with chatbot implementation

- `myenv/` - Python virtual environment

3. **Activate the virtual environment**- `.env` - Environment variables (API keys)

   - Windows (PowerShell):

     ```powershell## License

     .\myenv\Scripts\Activate.ps1

     ```MIT

   - Windows (Command Prompt):
     ```cmd
     myenv\Scripts\activate.bat
     ```
   - macOS/Linux:
     ```bash
     source myenv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Set up environment variables**
   
   Create a `.env` file in the project root:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

## Usage

### Running the Notebook

1. Start Jupyter Notebook or open in VS Code
2. Open `AIAgent_with_tool_and_memory.ipynb`
3. Run all cells sequentially

### Key Components

#### 1. Stock Price Tool
The agent includes a `get_stock_price` tool that fetches stock prices for:
- MSFT (Microsoft)
- AAPL (Apple)
- GOOGL (Google)
- AMZN (Amazon)

#### 2. Conversation with Memory
The agent maintains conversation history using `MemorySaver`, allowing it to:
- Remember previous queries in the same thread
- Provide context-aware responses
- Track conversation state across multiple interactions

#### 3. Example Queries
```python
# Simple stock price query
"What's the current stock price of AAPL?"

# Complex calculation with multiple tools
"What is the total cost of buying 20 AMZN stocks and 15 MSFT stocks?"

# Follow-up questions leveraging memory
"Using the current price, calculate the total cost."
```

## Architecture

The AI agent uses LangGraph's StateGraph with the following flow:

```
START → Chatbot → [Conditional] → Tools → Chatbot → END
                       ↓
                   [No Tools]
                       ↓
                      END
```

- **Chatbot Node**: Processes user input and decides if tools are needed
- **Tools Node**: Executes the required tools (e.g., fetch stock prices)
- **Conditional Edge**: Routes to tools if needed, or directly to END
- **Memory**: Persists conversation state using MemorySaver

## Configuration

### Thread Management
Use thread IDs to maintain separate conversation contexts:
```python
config = {'configurable': {'thread_id': '1'}}
result = graph.invoke(state, config=config)
```

### Model Settings
Adjust the Gemini model temperature in the notebook:
```python
llm = ChatGoogleGenerativeAI(
    model="gemini-2.0-flash",
    temperature=0.3  # Lower = more deterministic
)
```

## Development

### Adding New Tools

To add custom tools:

```python
@tool
def your_custom_tool(param: str) -> Any:
    """Tool description for the LLM."""
    # Your implementation
    return result

tools = [get_stock_price, your_custom_tool]
```

### Extending Functionality

- Add more tools to the `tools` list
- Modify the `State` TypedDict to include additional state fields
- Customize the graph structure in the `builder` section

## Troubleshooting

### Common Issues

1. **ModuleNotFoundError**: Make sure all dependencies are installed
   ```bash
   pip install -r requirements.txt
   ```

2. **API Key Error**: Verify your `.env` file contains a valid `GEMINI_API_KEY`

3. **Tool Not Called**: Check the tool's docstring - the LLM uses it to decide when to call the tool

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - feel free to use this project for learning and development.

## Acknowledgments

- Built with [LangGraph](https://github.com/langchain-ai/langgraph)
- Powered by [Google Gemini AI](https://ai.google.dev/)
- Uses [LangChain](https://github.com/langchain-ai/langchain) framework

## Contact

For questions or feedback, please open an issue in the repository.

---

**Note**: This is a demonstration project. In production, implement proper error handling, security measures, and use real stock price APIs.
