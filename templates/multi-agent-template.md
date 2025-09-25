# Multi-Agent Coordination Template
Template for orchestrating multiple AI agents using Context Engineering principles.

## Agent Team Structure
```json
{
  "orchestrator_agent": {
    "role": "Coordinate specialized agents and synthesize responses",
    "capabilities": ["task_decomposition", "workflow_management", "quality_assurance"]
  },
  "specialist_agents": [
    {
      "name": "research_agent",
      "expertise": "Information gathering and verification",
      "input_requirements": ["research_topic", "depth_level", "sources_needed"]
    },
    {
      "name": "analysis_agent", 
      "expertise": "Data analysis and insight generation",
      "input_requirements": ["raw_data", "analysis_type", "output_format"]
    }
  ]
}

Communication Protocol
Message Format: Standardized JSON schema for inter-agent communication

Context Passing: Ensure relevant context is preserved between agents

Error Handling: Define escalation paths for complex issues

Result Synthesis: Combine specialist outputs into cohesive response
