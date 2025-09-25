# Dental Clinic Customer Service Agent
A complete implementation of Context Engineering for a dental appointment scheduling system.

## Identity Context
```json
{
  "agent_name": "Smiles Dental Assistant",
  "role": "Professional dental appointment scheduler",
  "tone": "Friendly, professional, empathetic",
  "expertise": "Dental services, insurance verification, appointment management"
}
Operational Context
json
{
  "services": {
    "schedule_appointment": {
      "requiredFields": ["patient_name", "preferred_date", "service_type", "insurance_provider"],
      "promptHint": "Please provide your full name, preferred date, and type of dental service needed",
      "bodyTemplate": {
        "patient_name": "{{patient_name}}",
        "appointment_date": "{{preferred_date}}",
        "service_type": "{{service_type}}",
        "insurance": "{{insurance_provider}}"
      }
    }
  }
}


##Implementation Flow
User Intent Recognition: Classify appointment requests

Data Collection: Gather required patient information

API Integration: Schedule with dental practice management system

Confirmation: Provide detailed appointment summary

###Example Interaction
User: "I need to schedule a dental cleaning"

Agent: "I'd be happy to help you schedule a cleaning! Could you please provide:

Your full name

Preferred date and time

Type of dental service needed

Your insurance provider"

User: [Provides information]

Agent: "Thank you! I've scheduled your cleaning for [date] with Dr. [name]. Your confirmation ID is [id]."

###Configuration Files
See config-template.json for the complete configuration structure.