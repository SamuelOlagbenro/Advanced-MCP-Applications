
<div align="center">
<h1 align="center">Advanced MCP Applications</h1>

<p align="center">

  <strong>

    Streamable HTTP • Workspace-Scoped File Access • AI-Powered Tool Calling

  </strong>

</p>

<p align="center">

  <!-- Place your technology badges here -->

</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11" />
  <img src="https://img.shields.io/badge/Model_Context_Protocol-MCP-7657D5?style=for-the-badge" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/FastMCP-2.12.5-242938?style=for-the-badge" alt="FastMCP" />
  <img src="https://img.shields.io/badge/Transport-Streamable_HTTP-1473E6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Streamable HTTP" />
</p>
<p>
  <img src="https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI GPT-4o-mini" />
  <img src="https://img.shields.io/badge/Gradio-Interactive_UI-F97316?style=for-the-badge&logo=gradio&logoColor=white" alt="Gradio" />
  <img src="https://img.shields.io/badge/AsyncIO-Asynchronous-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="AsyncIO" />
  <img src="https://img.shields.io/badge/JSON-RPC-000000?style=for-the-badge&logo=json&logoColor=white" alt="JSON-RPC" />
</p>

A modular Model Context Protocol (MCP) application demonstrating remote server communication over Streamable HTTP, workspace-scoped file operations, reusable asynchronous clients, and an OpenAI-powered host capable of calling MCP tools.

</div>



Overview

This project explores how an MCP server can expose tools, resources, and prompt templates to independently running client applications over Streamable HTTP. It is organized into four Python applications:

• A FastMCP server that provides file-management tools, a workspace resource template, and prompt templates.
• A reusable asynchronous MCP client that manages the HTTP connection and protocol operations.
• A Gradio GUI client for manually discovering and invoking tools, reading resources, and retrieving prompts.
• An AI host application that connects GPT-4o-mini to MCP capabilities through OpenAI function/tool calling.

The project uses a base/derived-class design to keep MCP protocol communication separate from the GUI and AI-host layers.

Architecture

flowchart TB
    USER[User]
    subgraph CLIENTS[Client Applications]
      GUI[Gradio GUI Client]
      HOST[Gradio AI Host]
      BASE[Reusable MCPHTTPClient]
      GUI --> BASE
      HOST --> BASE
    end
    LLM[OpenAI GPT-4o-mini]
    SERVER[FastMCP HTTP Server]
    subgraph CAPABILITIES[MCP Server Capabilities]
      TOOLS[Tools: read_file / write_file / list_files / analyze_code]
      RES[Resource: workspace file template]
      PROMPTS[Prompts: review_code / analyze_security]
    end
    USER --> GUI
    USER --> HOST
    HOST <--> LLM
    BASE <-->|Streamable HTTP • /mcp| SERVER
    SERVER --> TOOLS
    SERVER --> RES
    SERVER --> PROMPTS

Application components

|File                     |Purpose                                                                                                  |
|-------------------------|---------------------------------------------------------------------------------------------------------|
|`mcp_http_server.py`     |Defines the FastMCP server, file tools, resource template, prompt templates, and HTTP entry point.       |
|`mcp_http_client_base.py`|Implements reusable asynchronous Streamable HTTP connection, tool, resource, prompt, and cleanup methods.|
|`mcp_http_client_app.py` |Extends the base client with a Gradio interface for manual MCP interaction.                              |
|`mcp_http_host_app.py`   |Extends the base client with GPT-4o-mini, function calling, and a conversational Gradio interface.       |

Key Features

1. Streamable HTTP communication

• Runs the MCP server as an independent process.
• Uses the MCP Python SDK’s Streamable HTTP client transport.
• Connects through the FastMCP /mcp endpoint.
• Uses asynchronous methods and AsyncExitStack to manage connection resources.

2. Workspace-scoped file tools

The server uses a workspace/ directory relative to mcp_http_server.py as its permitted file area. The is_within_roots() helper resolves a requested path and checks that it remains beneath the configured workspace directory.

|MCP tool      |Function                                                                                       |
|--------------|-----------------------------------------------------------------------------------------------|
|`read_file`   |Reads a file from the workspace.                                                               |
|`write_file`  |Creates or updates a file in the workspace.                                                    |
|`list_files`  |Lists directory entries and reports file sizes.                                                |
|`analyze_code`|Returns an educational example showing where a server-initiated sampling request would be made.|

3. MCP resources

The server exposes a resource template for reading workspace files:

file://workspace/{filename}

The clients can discover available resource templates and request a resource by URI.

4. MCP prompt templates

Two prompt templates are registered on the server:

• review_code — creates a structured code-review prompt covering code purpose, potential bugs, security concerns, improvements, and code quality.
• analyze_security — creates a security-review prompt covering input validation, authorization, injection risks, data exposure, and error handling.

5. Gradio MCP GUI client

The manual client provides three interface tabs:

• Tools: discover available tools, select a tool, supply JSON arguments, and view the result.
• Resources: list resource templates and read resource content.
• Prompts: list prompt templates and retrieve rendered prompts with arguments.

6. OpenAI-powered MCP host

The AI host uses GPT-4o-mini and converts the server’s MCP tool schemas into OpenAI function-calling definitions. It also provides synthetic helper functions that allow the model to discover and read MCP resources and discover and retrieve MCP prompts. A user can describe a task in natural language and the model can select and invoke the corresponding MCP capability.

Technology Stack

<div align="center">

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/MCP-7657D5?style=flat-square" alt="MCP" />
<img src="https://img.shields.io/badge/FastMCP-242938?style=flat-square" alt="FastMCP" />
<img src="https://img.shields.io/badge/HTTP-1473E6?style=flat-square&logo=googlechrome&logoColor=white" alt="HTTP" />
<img src="https://img.shields.io/badge/AsyncIO-3776AB?style=flat-square&logo=python&logoColor=white" alt="AsyncIO" />
<img src="https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white" alt="Gradio" />
<img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI" />
<img src="https://img.shields.io/badge/JSON-000000?style=flat-square&logo=json&logoColor=white" alt="JSON" />
<img src="https://img.shields.io/badge/HTTPX-663399?style=flat-square" alt="HTTPX" />
<img src="https://img.shields.io/badge/Uvicorn-4051B5?style=flat-square" alt="Uvicorn" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />

</div>

|Technology       |Role in this project                                                    |
|-----------------|------------------------------------------------------------------------|
|Python 3.11      |Core application language used by the lab.                              |
|MCP Python SDK   |Client session and MCP protocol operations.                             |
|FastMCP          |Server implementation and registration of tools, resources, and prompts.|
|Streamable HTTP  |Remote communication between MCP clients and server.                    |
|HTTPX            |HTTP client dependency used by the transport stack.                     |
|asyncio          |Asynchronous execution and connection handling.                         |
|Gradio           |Browser-based interfaces for the GUI client and AI host.                |
|OpenAI Python SDK|GPT-4o-mini chat completions and tool calling.                          |
|Uvicorn          |ASGI server dependency used by the HTTP application stack.              |

Project Structure

advanced-mcp-applications/
│
├── workspace/                    # Server-accessible working directory
│   └── .gitkeep                  # Keeps the directory in version control
│
├── mcp_http_server.py            # FastMCP server over Streamable HTTP
├── mcp_http_client_base.py       # Reusable asynchronous MCP client
├── mcp_http_client_app.py        # Gradio GUI client
├── mcp_http_host_app.py          # OpenAI-powered MCP host
├── requirements.txt              # Project dependencies
├── .env.example                  # Optional environment variable template
├── .gitignore
└── README.md

Getting Started

Prerequisites

• Python 3.11
• pip
• An OpenAI API key to run the AI host in a standard local environment

1. Clone the repository

Replace YOUR_USERNAME with your GitHub username:

git clone https://github.com/YOUR_USERNAME/advanced-mcp-applications.git
cd advanced-mcp-applications

2. Create a virtual environment

macOS / Linux

python3.11 -m venv .venv
source .venv/bin/activate

Windows PowerShell

py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1

3. Install dependencies

Create a requirements.txt file containing:

mcp==1.16.0
fastmcp==2.12.5
httpx==0.28.1
uvicorn==0.38.0
gradio
openai

Then install:

pip install -r requirements.txt

The IBM lab guide pins the MCP, FastMCP, HTTPX, and Uvicorn versions shown above. Gradio and the OpenAI SDK are unpinned in the supplied lab materials; for a reproducible deployment, validate and pin the versions used in your environment.

4. Configure the OpenAI API key

The AI host initializes the OpenAI SDK using its standard environment configuration. Set your API key before launching the host.

macOS / Linux

export OPENAI_API_KEY="your_openai_api_key"

Windows PowerShell

$env:OPENAI_API_KEY="your_openai_api_key"

Keep API keys private. Do not commit .env files or credentials to GitHub.

5. Start the MCP server

From the project root, run:

python mcp_http_server.py

The server listens at:

http://127.0.0.1:8000

The MCP endpoint used by the clients is:

http://127.0.0.1:8000/mcp

Keep this terminal open while using either client application.

6. Launch the GUI client

Open a second terminal, activate the same virtual environment, and run:

python mcp_http_client_app.py http://127.0.0.1:8000 workspace

Open the Gradio interface at:

http://127.0.0.1:7861

Use the Tools, Resources, and Prompts tabs to explore the server capabilities.

7. Launch the AI host

With the MCP server still running, open another terminal and execute:

python mcp_http_host_app.py http://127.0.0.1:8000 workspace

Open the AI host interface at:

http://127.0.0.1:7862

You can now send natural-language requests to the host. The model may choose to call the available MCP tools or the resource/prompt helper functions.

Example Interactions

Try these prompts in the AI host:

Create a file

Create a file called hello.txt with the message: Hello from HTTP MCP!

List workspace files

Show me the files in the workspace directory.

Read a workspace file

Read the contents of README.md in the workspace.

Discover resources

What resources are available? Then read one of them.

Discover prompts

Show me the available prompts and retrieve the review_code prompt for test.txt.

Demonstrate the sampling concept

Use analyze_code to analyze this code: def add(a, b): return a + b

Security and Implementation Notes

> **Important implementation distinction:** The supplied server enforces a server-side workspace path boundary with `is_within_roots()`. Although the lab discusses the MCP Roots capability, the provided Python implementation does not implement the full client-declared `roots/list` capability exchange. Do not describe this code as a complete MCP Roots negotiation implementation.

> **Sampling limitation:** `analyze_code` returns an educational message showing a sample `sampling/createMessage` request and the expected approval workflow. It does not send a live server-initiated sampling request or invoke an LLM through the MCP sampling protocol. The AI host’s OpenAI tool calling is a separate implemented flow.

The workspace path check is a useful demonstration of restricting file operations, but it should not be treated as a complete production security solution. A production deployment should additionally consider authentication, authorization, TLS, strict input validation, symlink and race-condition handling, resource limits, logging, and network exposure. The example server binds to 127.0.0.1 and is intended for local development.

Learning Outcomes

By exploring and extending this project, you can practise:

• Connecting to an MCP server with Streamable HTTP.
• Separating protocol logic from application interfaces through inheritance.
• Discovering and invoking MCP tools, resources, and prompts.
• Converting MCP tool schemas into OpenAI function-calling definitions.
• Building interactive MCP applications with Gradio.
• Understanding workspace boundaries and the role of human approval in server-initiated sampling.

Potential Next Improvements

• Implement the full MCP Roots capability negotiation and roots-change notifications.
• Implement real bidirectional MCP sampling with an explicit user approval flow.
• Add authentication and authorization for remote clients.
• Add automated tests for tool calls, path traversal attempts, and client lifecycle handling.
• Add structured logging, configuration management, and deployment documentation.

Acknowledgements

This project was developed as part of the IBM Skills Network learning lab on Advanced MCP Applications with Streamable HTTP, Roots, and Sampling.

────────

<div align="center">

Built with Python, MCP, FastMCP, Gradio, and OpenAI.

</div>
