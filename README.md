# 🤖 AgentWeaver

> **Build Intelligent Workflows with Visual AI Agents**

A powerful, drag-and-drop workflow builder that lets you create intelligent conversational agents with visual programming. Design complex workflows, manage multiple agents, and build sophisticated automation systems with an intuitive interface.

## 📸 Screenshots

### Agent Management Dashboard
![Agent Management Dashboard](./AgentPage.png)

### Visual Workflow Builder
![Workflow Builder Interface](./workflow.png)

![Workflow Builder](https://img.shields.io/badge/Status-Active-brightgreen)
![React](https://img.shields.io/badge/React-19.1.0-blue)
![Vite](https://img.shields.io/badge/Vite-7.0.4-purple)

## ✨ Features

### 🎯 **Visual Workflow Builder**
- **Drag & Drop Interface**: Intuitive node-based workflow creation
- **Real-time Preview**: See your workflow in action as you build
- **Undo/Redo**: Full history management for complex workflows
- **Node Library**: Rich collection of pre-built components

### 🤖 **AI Agent Management**
- **Multi-Agent Support**: Create and manage multiple AI agents
- **Agent Categories**: Organize agents by function (Finance, Support, Sales)
- **Status Tracking**: Monitor active, inactive, and archived agents
- **Quick Creation**: Instant agent setup with custom configurations

### 🧩 **Node Types**

#### **Talk Nodes** 🗣️
- **Message Node**: Send text responses and notifications
- **List Node**: Display structured information and options

#### **Listen Nodes** 👂
- **Capture Node**: Collect user input and data
- **Choice Node**: Handle user selections and branching logic

#### **Action Nodes** ⚡
- **Action Node**: Execute custom functions and integrations
- **Automation**: Connect to external APIs and services

### 🎨 **Modern UI/UX**
- **Responsive Design**: Works seamlessly on all devices
- **Dark/Light Themes**: Customizable appearance
- **Smooth Animations**: Fluid interactions and transitions
- **Accessibility**: Built with accessibility best practices

## 🚀 Quick Start

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/AbhayGaur61/AgentWeaver.git
cd agent-weaver

# Install dependencies
npm install

# Start development server
npm run dev
```

### Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
```

## 🏗️ Architecture

### Tech Stack
- **Frontend**: React 19.1.0 with TypeScript
- **State Management**: Zustand for lightweight state management
- **Styling**: Styled Components for component-based styling
- **Routing**: React Router DOM for navigation
- **Workflow Engine**: React Flow (@xyflow/react) for visual programming
- **Icons**: React Icons for beautiful iconography
- **Build Tool**: Vite for fast development and building

### Project Structure
```
src/
├── components/
│   ├── common/          # Reusable UI components
│   ├── layout/          # Layout components
│   └── workflow/        # Workflow-specific components
│       └── panels/      # Settings panels
├── pages/               # Main application pages
├── store/               # Zustand state stores
├── styles/              # Global styles and themes
└── assets/              # Static assets
```

## 🎯 Usage Guide

### Creating Your First Agent

1. **Navigate to My Agents**: Click on the "My Agents" page
2. **Create New Agent**: Click the "+ Create New Agent" button
3. **Configure Agent**: Enter a name and description
4. **Start Building**: Click on your agent to open the workflow builder

### Building Workflows

1. **Drag Nodes**: From the left panel, drag nodes onto the canvas
2. **Connect Nodes**: Click and drag from node handles to create connections
3. **Configure Settings**: Use the right panel to customize node properties
4. **Test & Deploy**: Preview your workflow and deploy when ready

### Node Configuration

Each node type has specific configuration options:

- **Message Nodes**: Set text content, formatting, and delivery options
- **Capture Nodes**: Define input types, validation rules, and response handling
- **Action Nodes**: Configure API endpoints, parameters, and error handling

## 🔧 Development

### Adding New Node Types

1. Create a new component in `src/components/workflow/`
2. Add the node type to the `nodeTypes` object in `WorkflowBuilder.jsx`
3. Create a settings panel in `src/components/workflow/panels/`
4. Update the `NodeLibrary.jsx` to include your new node

### Customizing Themes

The application uses a centralized theme system:

```javascript
// src/styles/theme.js
export const theme = {
  colors: {
    primary: '#3B82F6',
    secondary: '#6B7280',
    // ... more colors
  },
  // ... other theme properties
};
```

### State Management

The app uses Zustand for state management with two main stores:

- **Agent Store**: Manages agent data and operations
- **Workflow Store**: Handles workflow state with undo/redo functionality

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit your changes**: `git commit -m 'Add amazing feature'`
4. **Push to the branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### Development Guidelines

- Follow the existing code style and conventions
- Add tests for new features
- Update documentation for any API changes
- Ensure all linting checks pass


## 🙏 Acknowledgments

- [React Flow](https://reactflow.dev/) for the amazing workflow engine
- [React Icons](https://react-icons.github.io/react-icons/) for beautiful icons
- [Styled Components](https://styled-components.com/) for component-based styling
- [Zustand](https://github.com/pmndrs/zustand) for lightweight state management

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/AbhayGaur61/AgentWeaver/issues)
- **Discussions**: [GitHub Discussions](https://github.com/AbhayGaur61/AgentWeaver/discussions)
- **Email**: support@agentweaver.com

---

<div align="center">

**Built with ❤️ using React, TypeScript, and modern web technologies**

[![GitHub stars](https://img.shields.io/github/stars/AbhayGaur61/AgentWeaver?style=social)](https://github.com/AbhayGaur61/AgentWeaver)
[![GitHub forks](https://img.shields.io/github/forks/AbhayGaur61/AgentWeaver?style=social)](https://github.com/AbhayGaur61/AgentWeaver)
[![GitHub issues](https://img.shields.io/github/issues/AbhayGaur61/AgentWeaver)](https://github.com/AbhayGaur61/AgentWeaver/issues)

</div>
